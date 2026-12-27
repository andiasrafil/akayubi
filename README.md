# akayubi (赤指)

> **Written in Blood.**

**Crimson Finger** — a unified native UI automation CLI for **iOS Simulator & Android Emulator**, written in the **[Blood programming language](https://github.com/anomalyco/blood)** (`0.0.22`) with **zero `std.Unsafe`**.

- **iOS Simulator (`CoreSimulator` + `SimulatorKit`):** Calls native `IndigoHID` directly via Blood's typed `extern service SimBridge` + slice-safe `[u8]` C FFI — **no `FBSimulatorControl`, no `idb`, no XCTest quiescence wait**.
- **Android Emulator (Raw ADB TCP `:5037`):** Pure Blood `std.os.tcp_connect` with **compile-time linear socket safety** (`defer std.os.close_quiet(move fd)`) — zero `adb` subprocess.
- **`510 KB`** single unified binary covering both iOS & Android.

## Side-by-Side Live Video Comparison (25-Step iPhone 16 E2E Flow)

> **XCTest (`35.19 s`)** vs **`yubi` Rust (`6.09 s`)** vs **`akayubi` Blood (`6.14 s`)** — recorded live on iPhone 16 (iOS 27.2).

![XCTest vs yubi (Rust) vs akayubi (Blood) 25-step iOS E2E comparison](https://raw.githubusercontent.com/andiasrafil/yubi/main/assets/xctest-vs-yubi-vs-akayubi.gif)

[Watch full-resolution MP4](https://github.com/andiasrafil/yubi/raw/main/assets/xctest-vs-yubi-vs-akayubi.mp4)

## Measured Live Benchmarks (Apple Silicon Mac)

| Platform & Operation | Baseline | `yubi` (Rust) | **`akayubi` (Blood)** |
|---|---:|---:|---:|
| **iOS** 8-action Settings flow (`iPhone 16`) | `21.30 s` (XCTest) | `1.89 s` | **`1.83 s`** (**11.7x** vs XCTest) |
| **iOS** 25-step rich E2E flow *(pure action)* | `31.84 s` (XCTest) | `2.74 s` | **`2.79 s`** (**11.4x** vs XCTest) |
| **Android** `devices` (raw TCP `:5037`) | `14.9 ms` (`adb`) | `2.8 ms` | **`2.7 ms`** (**5.53x** vs `adb`) |
| **Android** `tap` (raw TCP `:5037`) | `25.7 ms` (`adb`) | `11.9 ms` | **`11.8 ms`** (**2.17x** vs `adb`) |
| **Android** `type "bonsai"` | `36.0 ms` (`adb`) | `22.2 ms` | **`18.6 ms`** (**1.93x** vs `adb`) |

## Build from Source

Requires the [Blood toolchain](https://github.com/anomalyco/blood) (`0.0.22+`) and Xcode Command Line Tools on macOS:

```bash
# 1. Build the thin Objective-C CoreSimulator/SimulatorKit bridge
clang -c -fobjc-arc -O2 -Wno-undeclared-selector native/ios_bridge.m -o native/ios_bridge.o
ar rcs native/libios_bridge.a native/ios_bridge.o

# 2. Build akayubi in Blood
blood check
blood build --release -o ./akayubi
./akayubi devices
```

## Bonsai Ecosystem

- [`bonsai`](https://github.com/andiasrafil/bonsai) — Zero-install Bash+Python worktree & slim simulator CLI
- [`matsu`](https://github.com/andiasrafil/matsu) — Rust single-binary edition of `bonsai`
- [`momiji`](https://github.com/andiasrafil/momiji) — `bonsai` **Written in Blood**
- [`yubi`](https://github.com/andiasrafil/yubi) — Rust UI automation CLI + Maestro YAML + MCP server
- **`akayubi`** — `yubi` **Written in Blood** (this repo)

## License

MIT
