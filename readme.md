# zproot

Linux on Android and iOS, without root, Termux, or jailbreak.

zproot is a clean-room Zig reimplementation of PRoot. It uses `ptrace()` to intercept syscalls and translate filesystem paths, creating a virtual root filesystem for a guest Linux distribution without actual root privileges.

## Repositories

| Repository | Description | Status |
|------------|-------------|--------|
| [zproot](https://github.com/zproot/zproot) | ptrace tracer core, written in Zig | active |
| [zproot-android](https://github.com/zproot/zproot-android) | Android APK, Kotlin frontend | active |
| [zproot-compositor](https://github.com/zproot/zproot-compositor) | Wayland compositor for Android | planned |
| [zproot-ios](https://github.com/zproot/zproot-ios) | iOS, Swift frontend | planned |

## Platform support

| Platform | Status | Notes |
|----------|--------|-------|
| Android | active | M1–M8 done, M9 on device, M10 in progress |
| iOS | (experiment), not started | design only; see iOS below |
| Linux (host) | works for development | tracer core builds for host Linux |

## Status

Android: M1 through M8 are complete: ptrace syscall loop, argument reading, path rewriting, `execve` interception, `openat2/statx`, Android seccomp handler, aarch64-linux-android static-pie build, and a working Android APK.

M9 (rootfs prefix, Alpine install) is working on device. M10 (`PT_INTERP` loader for dynamically linked binaries) is in progress.

The APK builds, installs, and runs the tracer on a real device. Alpine downloads and extracts to the app's private storage. Static binaries run. Path rewriting is verified end to end. Dynamically linked binaries — `apk`, `apt`, `pacman`, `gcc`, `cargo` — still fail because the kernel cannot resolve `PT_INTERP` on Android.

iOS: Not started. The [zproot-ios](https://github.com/zproot/zproot-ios) repository is a design document and placeholder — no code has been written, no builds attempted, no tests exist. See the iOS section below.

If you need something usable today, use pr or Termux on Android, or iSH or a-Shell on iOS.

## Goals

- Run Alpine, Debian, Ubuntu, Arch, Fedora, and more on any Android device
- Run the same distributions on iOS devices, without jailbreak
- Full package manager support: `apk`, `apt-get`, `pacman`
- Compile and run C, Rust, and other programs inside the guest
- MIT-licensed, small static binary, no GPL obligations inherited from upstream C
- Sideload and F-Droid friendly on Android; AltStore / SideStore / TrollStore friendly on iOS

## iOS

zproot-ios is an ***experiment that has not been started***. The repository currently contains a README, a planned project layout, and design notes. No Swift code, no Xcode project, no builds.

## Planned shape:

- ***Frontend***: Swift + SwiftUI, replacing the Android Kotlin/Compose app
- ***Tracer***: the same Zig core (`zproot`), built for iOS targets and shipped as `libzproot.dylib` inside `Frameworks/`
- ***Loader***: the same `PT_INTERP` loader, shipped as `libzproot-loader.dylib`
- ***Rootfs location***: `<container>/Library/Application Support/com.zproot/rootfs/`
- ***Install path***: development-signed builds sideloaded via Xcode, AltStore, SideStore, or TrollStore

## Building for other ABIs

***There are four current iOS ABIs, and that is the complete set***. No others are expected. Historical 32-bit ABIs (`armv7, armv7s, i386)` were dropped in iOS 11 and are listed here anyway — this project aims to support every iOS device, including legacy ones.

### This project

| ABI | Platform | Tracer | Loader | Status |
|-----|----------|--------|--------|--------|
| arm64 | device (iphoneos) | no | no | not started |
| arm64e | device (iphoneos, A12+) | no | no | not started |
| armv7 | device (iphoneos, 32-bit) | no | no | not started — possible but hard |
| armv7s | device (iphoneos, 32-bit) | no | no | not started — possible but hard |
| i386 | simulator (32-bit, historical) | no | no | not started |

## iOS caveats

- ***`ptrace` entitlement***: tracing child processes requires `get-task-allow`, which only exists in development-signed builds. Release and App Store builds cannot ptrace. This is the single biggest open problem and the main reason the project is marked experimental.
- ***No `fork()`***: process creation uses `posix_spawn` of signed binaries inside the bundle.
- ***Code signing***: every executable in the bundle must be signed, including the tracer and loader.
- ***App Sandbox***: the app is confined to its container; nothing outside is touched.
- ***No JIT / W^X***: the tracer is a signed binary in the bundle, not JIT-compiled.
- ***Background execution***: iOS suspends backgrounded apps; long-running guests require a background mode or must stay in the foreground.

Full details, build instructions, and the per-ABI matrix live in the zproot-ios README.

## How it works

zproot sits between a Linux program and the kernel. When the guest calls `openat("/etc/passwd")`, zproot rewrites the syscall argument to point at the guest's real rootfs path. The kernel opens the real file. The guest sees `/etc/passwd`.

This is the same mechanism PRoot uses. It is not emulation, not virtualization, and not a container. It is a debugger that lies to one process about what paths it is asking for.

The same mechanism is intended to work on iOS, subject to the entitlement caveat above.

## Why Zig

- Direct syscall control via `std.os.linux` and inline asm
- Built-in cross-compilation for Android and iOS targets with no NDK sysroot
- Compile-time code generation for multi-architecture register handling
- Small static binary
- Clean-room licensing

## Clean-room statement

zproot is a clean-room reimplementation. No source code from proot, termux-proot, or proot-distro was read, copied, or translated during its development. The implementation is based on the Linux man pages, the PRoot academic paper, and public usage documentation.

This is what allows zproot to be released under the MIT license while the upstream C projects remain GPL.

## License

MIT
