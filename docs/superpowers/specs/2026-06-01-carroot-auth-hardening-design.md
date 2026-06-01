# Carroot Auth Hardening — Design Spec

- **Date:** 2026-06-01
- **Status:** Approved design, pre-implementation
- **Scope:** Close the unauthenticated-root-shell vulnerability in the `carroot` broker, with minimal risk to the existing R1Launcher.
- **Source:** Pre-release security audit (2026-06-01), finding #1 (CRITICAL) + #2/#3 (HIGH).

## 1. Problem

`carroot` is the privilege helper the launcher depends on for every root action (motor sysfs writes, wifi/BT/mobile-data toggles, `setprop`, `svc power reboot`, OTA install, screen capture, and the user-facing terminal).

Today it is defined as:

```
service carroot /system/bin/nc -s 127.0.0.1 -L -p 1337 sh
    class main
    user root
    group root
    seclabel u:r:su:s0
```

This is an **unauthenticated root shell** on `127.0.0.1:1337`. Any process on the device that can open a loopback TCP socket — which needs only the auto-granted `INTERNET` permission and no SELinux gate — connects and obtains an interactive `uid=0` shell in the permissive `su` domain. There is no password, token, or peer-credential check on either side. A sideloaded or malicious app gets full root, bypassing the UID/SELinux sandbox. With dm-verity off, that root can persist into `/system`.

The loopback bind (`-s 127.0.0.1`) blocks *off-device* reach but does nothing against the dominant *on-device app* threat.

## 2. Goals / Non-goals

**Goals**
- Only `com.r1.launcher` can drive the root broker.
- Minimal risk to the launcher's current behavior and permissions.
- A correct, secure result after Phase 1 alone, independent of whether Phase 2 is ever done.

**Non-goals (separate follow-ups, not this spec)**
- Bind `R1WebServer` to `127.0.0.1` (audit #2).
- Gate the `capture.*` web RPCs (audit #3).
- Ship a `user` (non-`userdebug`) build (audit #4).

## 3. Approach: Phased

- **Phase 1 (this spec, detailed):** `SO_PEERCRED`-gated UNIX-domain socket. The listener verifies the connecting process is really `com.r1.launcher` and rejects everyone else. This *is* the fix; it touches none of the launcher's permissions.
- **Phase 2 (deferred, outlined):** a dedicated SELinux domain (`carrot_app`) for the launcher with `connectto` restricted to it + a `neverallow` for everyone else. Stronger ("even root-adjacent code can't reach it") and a prerequisite for a `user` build, but carries launcher-breakage risk during bring-up, so it is decoupled.

Rationale: `SO_PEERCRED` cannot be spoofed (the kernel fills the peer credentials), so a different app with a different UID is reliably rejected. That closes the realistic threat. The SELinux domain is hardening with a small marginal benefit and a real risk, so it is sequenced after Phase 1 is proven stable.

## 4. Current state being changed

**Wire protocol (unchanged by this work):** write `<command>\n` to the socket; read stdout back. Three usage shapes exist and must keep working:
- fire-and-forget (`sendToCarroot`)
- streaming stdout line-by-line (`sendToCarrootStreaming`, used by the terminal)
- capture stdout to a string (`sendToCarrootCapture`)

**The 5 call sites (all open `Socket(InetSocketAddress("127.0.0.1",1337))`):**
- `LauncherActivity.kt` — `sendToCarroot` (~:2739), `sendToCarrootStreaming` (~:2768), `sendToCarrootCapture` (~:6131)
- `ui/R1Motor.kt` — `writeOrientation` (~:132)
- `media/MediaCaptureManager.kt` (~:506)

## 5. Phase 1 design (detailed)

### 5.1 `carrootd` — native listener (device tree)

A small (~60–80 line) C helper replacing `nc`. New module under `device/rabbit/r1/carrootd/`.

Behavior:
1. Obtain the listening socket fd from init via the standard `ANDROID_SOCKET_carroot` env var (init's `socket` keyword creates `/dev/socket/carroot` and passes the fd).
2. `accept()` loop. For each connection:
   - `getsockopt(fd, SOL_SOCKET, SO_PEERCRED, ...)` → peer `uid`.
   - Resolve the launcher's UID by `stat("/data/data/com.r1.launcher")` → `st_uid` (cached; refreshed on a miss to handle first-boot timing before the package is scanned).
   - If `peer.uid != launcher.uid`: write a one-line refusal and `close()`. **No shell is spawned.**
   - Else: `fork()`; in the child, `dup2()` the connection fd onto stdin/stdout/stderr and `execl("/system/bin/sh","sh",NULL)`.
3. Runs as `root`. For Phase 1 it keeps `seclabel u:r:su:s0`, because the spawned shell must remain broad enough to run arbitrary root commands (confining the shell is *not* a goal — gating *who can reach it* is). Phase 2 introduces a dedicated domain.

UID-resolution note: `stat()` of the app data dir is preferred over parsing `/data/system/packages.list` (no format coupling). Both require root read access, which the `su` domain has on `userdebug`.

### 5.2 `carroot.rc` rewrite

```
service carroot /system/bin/carrootd
    class main
    user root
    group root
    seclabel u:r:su:s0
    socket carroot stream 0666 root root
```

- The `socket` keyword creates `/dev/socket/carroot` and hands the fd to `carrootd`.
- Mode `0666` is intentional: DAC is left open so the launcher (a different UID, not in group `root`) can `connect()`; **`SO_PEERCRED` is the gate**, and it cannot be bypassed by an open socket file. Any other app may *attempt* to connect but is rejected before a shell exists.

### 5.3 Minimal, additive sepolicy (device tree)

First custom sepolicy dir for this tree: `device/rabbit/r1/sepolicy/`. Phase 1 additions only:
- `file_contexts`: `/dev/socket/carroot u:object_r:carroot_socket:s0`
- `allow untrusted_app carroot_socket:sock_file write;`
- `allow untrusted_app su:unix_stream_socket connectto;`

These are **additive** (they grant, never revoke) so they cannot break an existing launcher permission. They let the launcher (an `untrusted_app`) reach the socket; `SO_PEERCRED` does the identity gating. Wire the dir via the Lineage GSI's system-ext/plat private sepolicy hook (exact var confirmed during implementation — see §8).

> Phase 1 deliberately allows *any* `untrusted_app` to reach the socket at the MAC layer and relies on `SO_PEERCRED`. Phase 2 narrows MAC `connectto` to `carrot_app` only and removes these broad allows.

### 5.4 Launcher: `CarrootClient`

- New `CarrootClient` object owning the connection via `LocalSocket` →
  `LocalSocketAddress("/dev/socket/carroot", LocalSocketAddress.Namespace.FILESYSTEM)`.
- Exposes the same three shapes (fire-and-forget / streaming / capture).
- The public methods `sendToCarroot` / `sendToCarrootStreaming` / `sendToCarrootCapture` keep their signatures; only their bodies switch from `java.net.Socket` to `CarrootClient`. `R1Motor` and `MediaCaptureManager` are pointed at the shared client (collapsing today's duplicated socket logic into one place).
- No protocol change → call-site behavior is identical.

## 6. Testing (Phase 1)

- **Build/flash/boot** the new `system.img`.
- **Functional (must all still work):** camera motor flip, wifi toggle, BT toggle, mobile-data toggle, reboot, OTA install path, the terminal, screen/video capture.
- **Clean SELinux:** `dmesg | grep avc` shows no new denials for the launcher or `carrootd`.
- **Negative test:** from `adb shell` (uid `shell`=2000, ≠ launcher), attempt to connect to `/dev/socket/carroot` and send a command → connection is accepted at the socket layer but closed with **no shell** (peer-uid mismatch). Optionally repeat from a throwaway test APK.

## 7. Rollback

The change is self-contained. To revert: restore `carroot.rc` (nc/TCP), remove the `carrootd` module + `sepolicy/` dir, and revert the launcher `CarrootClient`. **Do not ship a half-change** — a TCP server with a `LocalSocket` client (or vice-versa) is a non-working launcher. Server and client must land together.

## 8. Open implementation questions / spikes

1. Confirm init `socket` keyword passes the fd via `ANDROID_SOCKET_carroot` and `carrootd` reads it correctly.
2. Confirm `LocalSocket` (FILESYSTEM namespace) → `/dev/socket/carroot` connects from the app with the §5.3 allows.
3. Confirm UID resolution via `stat(/data/data/com.r1.launcher)` is valid at the timing carroot first serves a request after a clean boot.
4. Confirm the device-tree sepolicy wiring var honored by the Lineage GSI (`BOARD_VENDOR_SEPOLICY_DIRS` vs `SYSTEM_EXT_PRIVATE_SEPOLICY_DIRS` vs `BOARD_PLAT_PRIVATE_SEPOLICY_DIR`).
5. `carrootd` added to the image via `PRODUCT_PACKAGES` (in `device.mk`/`gsi_r1.mk`).

## 9. Phase 2 (deferred outline)

- `seapp_contexts`: `user=_app seinfo=platform name=com.r1.launcher domain=carrot_app type=app_data_file levelFrom=all` (reuses the existing platform `seinfo`; no `mac_permissions.xml` change).
- `carrot_app.te`: derived from the `untrusted_app` template so it inherits **all** current launcher access, **plus** `allow carrot_app carroot:unix_stream_socket connectto;`.
- `carroot.te`: dedicated `carroot` domain for the listener; restrict `connectto` to `carrot_app`; `neverallow` other app domains.
- Remove the broad Phase-1 `untrusted_app` allows.
- Enables a `user` build (no `su` domain).
- **Risk:** `carrot_app` must replicate full `untrusted_app` access or the launcher hits denials; needs careful AVC-denial debugging across build/flash/test cycles.

## 10. Files touched (Phase 1)

**Device tree (`~/lineage/device/rabbit/r1/`)**
- `rootdir/system/etc/init/carroot.rc` (rewrite)
- `carrootd/carrootd.c` (new)
- `carrootd/Android.bp` (new)
- `sepolicy/{file_contexts, *.te}` (new)
- `device.mk` or `gsi_r1.mk` (`PRODUCT_PACKAGES += carrootd`)
- `BoardConfig.mk` (sepolicy dir wiring)

**Launcher (`~/Desktop/rabbitR1Luncher/`)**
- `app/src/main/java/com/r1/launcher/.../CarrootClient.kt` (new)
- `LauncherActivity.kt` (3 helper bodies)
- `ui/R1Motor.kt`
- `media/MediaCaptureManager.kt`
