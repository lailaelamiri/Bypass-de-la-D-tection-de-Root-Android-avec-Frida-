# Lab 11 — Root Detection Bypass with Frida

**Target:** `owasp.mstg.uncrackable1`  
**Device:** Android Emulator 5554  
**Frida:** 17.9.1  
**Date:** 2026-04-27

---

## Overview

This lab demonstrates a complete root detection bypass on the OWASP MAS **Uncrackable Level 1** Android application using Frida. The app detects emulator/root environments and terminates itself — three instrumentation scripts are chained to neutralize every detection layer: Java API hooks, native syscall hooks, and Frida self-concealment.

---

## Repository Structure

```
lab11-frida-bypass/
├── README.md
├── scripts/
│   ├── bypass_root.js       # Java-layer root detection hooks
│   ├── bypass_native.js     # Native open/access/stat hooks
│   └── anti_frida.js        # Frida self-concealment hooks
└── docs/
    └── lab11_report.md      # Full lab report with logs and analysis
```

---

## Prerequisites

| Requirement | Version |
|---|---|
| Python | 3.9+ |
| Frida CLI | 17.9.1 |
| frida-tools | matching Frida version |
| ADB | any recent version |
| Android Emulator (x86_64) | API 28+ recommended |

```bash
pip install frida frida-tools
```

---

## Setup

### 1. Push and start frida-server

Copy the server binary to the emulator, set permissions, and launch as root.

```bash
adb push frida-server-17.9.1-android-x86_64 /data/local/tmp/frida-server
adb shell chmod 755 /data/local/tmp/frida-server
adb root
adb shell "/data/local/tmp/frida-server &"
```

<img width="925" height="411" alt="frida-server running on emulator" src="https://github.com/user-attachments/assets/357e01cd-e552-44f2-bde1-ebeae34563d9" />

### 2. Forward Frida ports

Expose the Frida agent ports from the emulator to the host machine.

```bash
adb forward tcp:27042 tcp:27042
adb forward tcp:27043 tcp:27043
```

<img width="783" height="228" alt="adb port forwarding output" src="https://github.com/user-attachments/assets/8835adab-efec-40ed-8484-6749779a24c3" />

### 3. Verify device visibility

Confirm that the emulator is detected by Frida and that the target app is listed.

```bash
frida-ps -Uai
```

<img width="1195" height="741" alt="frida-ps output showing uncrackable1" src="https://github.com/user-attachments/assets/ebb7bcda-9f5e-4ca6-82e8-63fd11d46cc7" />

`owasp.mstg.uncrackable1` should appear in the process list.

---

## Usage

### Run all three scripts at once

Spawn the app fresh and inject all bypass layers in a single command.

```bash
frida -U -f owasp.mstg.uncrackable1 \
  -l scripts/bypass_root.js \
  -l scripts/bypass_native.js \
  -l scripts/anti_frida.js
```

Then resume execution in the Frida REPL:

```
%resume
```

<img width="929" height="796" alt="Frida console output after injection" src="https://github.com/user-attachments/assets/07bb9786-984f-42dd-a13c-475795ca25e7" />

### Run Java bypass only (minimal)

```bash
frida -U -f owasp.mstg.uncrackable1 -l scripts/bypass_root.js
```

---

## Before / After

Without the bypass, the app detects the rooted emulator immediately and displays a blocking alert that cannot be dismissed — the app then exits.

**Before injection**

<img width="566" height="350" alt="Root detected alert blocking the app" src="https://github.com/user-attachments/assets/04de4a3d-99dc-44a8-b446-cd19fcc191fa" />

After all three scripts are injected, the alert never appears. The main activity loads normally and the secret string input field becomes accessible.

**After injection**

<img width="435" height="649" alt="App running normally after bypass" src="https://github.com/user-attachments/assets/343e150e-239c-4afd-b78e-7717160d9778" />

---

## Scripts

### `bypass_root.js` — Java Layer

Hooks Java APIs used by the app to detect a rooted environment. Covers all four `Runtime.exec()` overloads to ensure no variant slips through.

| Target | Hook | Effect |
|---|---|---|
| `android.os.Build.TAGS` | `Object.defineProperty` | Returns `release-keys` instead of `test-keys` |
| `java.io.File.exists()` | Method override | Returns `false` for all paths in the blocklist |
| `java.lang.Runtime.exec()` | All 4 overloads | Replaces `su`/`busybox` commands with `echo` |
| `com.scottyab.rootbeer.RootBeer` | `isRooted()` | Returns `false` (silently skipped if library absent) |

### `bypass_native.js` — Native Layer

Hooks libc functions at the native level to intercept filesystem checks that bypass the Java layer entirely.

| Function | Arg hooked | Behavior on suspicious path |
|---|---|---|
| `open` | arg[0] | Returns `-1` (ENOENT) |
| `openat` | arg[1] | Returns `-1` |
| `access` | arg[0] | Returns `-1` |
| `stat` | arg[0] | Returns `-1` |
| `lstat` | arg[0] | Returns `-1` |

Suspicious paths covered: `/system/bin/su`, `/system/xbin/su`, `/system/bin/busybox`, `/proc/mounts`, `/proc/self/mounts`.

### `anti_frida.js` — Self-Concealment

Reduces Frida's visibility to the app's own anti-instrumentation checks.

| Target | Hook | Effect |
|---|---|---|
| `java.lang.System.getenv()` | Method override | Returns `null` for any key containing `frida` |
| `java.net.Socket.connect()` | Method override | Throws `Connection refused` for ports `27042`/`27043` |

---

## Expected Console Output
<img width="913" height="621" alt="Screenshot 2026-04-27 112646" src="https://github.com/user-attachments/assets/eb135cbf-3509-4964-b8f7-90fc3af86af1" />

```
Spawning 'owasp.mstg.uncrackable1'...
Spawned 'owasp.mstg.uncrackable1'. Resuming main thread!

Build info patched
Native checks patched
Instrumentation layer hidden
File.exists bypass for /system/bin/su
File.exists bypass for /system/xbin/su
File.exists bypass for /system/app/Superuser.apk
File.exists bypass for /system/xbin/daemonsu
File.exists bypass for /system/etc/init.d/99SuperSUDaemon
File.exists bypass for /system/bin/.ext/.su
```

---

## Detection Vectors Neutralized

```
Uncrackable1 root checks
├── Java layer
│   ├── Build.TAGS == "test-keys"          --> patched (release-keys)
│   ├── File.exists(/system/bin/su)        --> patched (false)
│   ├── File.exists(/system/xbin/su)       --> patched (false)
│   ├── File.exists(/system/app/Superuser) --> patched (false)
│   ├── Runtime.exec("su")                 --> patched (blocked)
│   └── RootBeer.isRooted()                --> not present in this APK
└── Native layer
    ├── open("/system/bin/su")             --> patched (-1)
    ├── openat("/system/xbin/su")          --> patched (-1)
    ├── access("/system/bin/su")           --> patched (-1)
    ├── stat("/system/bin/busybox")        --> patched (-1)
    └── lstat("/proc/mounts")             --> patched (-1)
```

---

## Troubleshooting

| Symptom | Cause | Fix |
|---|---|---|
| `unrecognized arguments: --no-pause` | Option removed in Frida 16+ | Remove `--no-pause`, use `%resume` in REPL |
| `unable to find process` | App not running | Use `-f` flag to spawn, not `-n` to attach |
| `unable to access process` | Insufficient permissions | Run `adb root` before starting frida-server |
| Native hooks produce no logs | App already started before injection | Always use `-f` to spawn fresh |
| `ClassNotFoundException: RootBeer` | Library not bundled in this APK | Expected — skip message is normal |

---

## References

- [OWASP Mobile Security Testing Guide (MASTG)](https://mas.owasp.org/MASTG/)
- [Frida Documentation](https://frida.re/docs/)
- [UnCrackable Mobile Apps — OWASP](https://mas.owasp.org/crackmes/)

---

## Disclaimer

This project is for educational purposes only, conducted in a controlled lab environment against intentionally vulnerable applications. Do not use these techniques against applications or devices you do not own or have explicit permission to test.
