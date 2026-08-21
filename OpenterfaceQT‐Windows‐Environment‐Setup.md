This guide walks through setting up a Windows host to run (and optionally build) Openterface QT.

## Supported Windows Versions

| OS | Architecture | Status |
|---|---|---|
| Windows 10 | x64 | ✅ Supported |
| Windows 11 | x64 | ✅ Supported |
| Windows 11 | ARM64 | ✅ Supported |

---

## 1. Install the Application (Most Users)

### Option A — Installer (recommended)

1. Download the latest installer from the [Releases page](https://github.com/TechxArtisanStudio/Openterface_QT/releases):
   - x64: `openterfaceQT_windows_amd64_installer.exe`
2. ARM64 users: grab `openterfaceQT_windows_arm64_installer` from the latest successful run of the [Windows ARM64 Build](https://github.com/TechxArtisanStudio/Openterface_QT/actions/workflows/windows-arm64-build.yaml) workflow (Actions tab → pick a run → Artifacts).
3. Run it — drivers and the application are installed automatically.
4. Launch **Openterface Mini-KVM** from the Start Menu.

### Option B — Portable

1. Download from the Releases assets (x64) or the Actions tab (ARM64):
   - x64: `openterfaceQT_windows_amd64_portable.exe` — on the [Releases page](https://github.com/TechxArtisanStudio/Openterface_QT/releases)
   - ARM64: `openterfaceQT_windows_arm64_portable` — latest successful run of [Windows ARM64 Build](https://github.com/TechxArtisanStudio/Openterface_QT/actions/workflows/windows-arm64-build.yaml)
2. Run it directly, or extract and run `openterfaceQT.exe`.
3. No system changes — safe to run from a USB drive. The ARM64 portable build is fully static and has no runtime DLL dependencies.

---

## 2. Driver Setup

The Mini-KVM enumerates as three USB functions:

| Function | Chip | Driver |
|---|---|---|
| Video capture (webcam) | MS2109 / MS2109S / MS2130S | Built-in Windows UVC — **no install needed** |
| Serial (COM port) | **CH340** | **CH340/CH341 driver required** |
| Serial (COM port) | CH32V208 | Built-in Windows CDC-ACM driver — **no install needed** |
| HID (firmware / register access) | — | Built-in Windows HID — **no install needed** |

Only the **CH340** serial chip needs a separate driver install. The CH32V208 is recognized by Windows out of the box.

### What you'll see in Device Manager

| Chip | Before driver install | After driver install |
|---|---|---|
| **CH340** | `USB2.0-Serial` under *Other devices* (no COM port) | `USB-SERIAL CH340 (COMx)` under *Ports (COM & LPT)* |
| **CH32V208** | `USB Serial Device` under *Ports (COM & LPT)* | Same — no action needed |

If your device has a CH340 chip and the driver is not yet installed, follow the steps below.

### Installing the CH340 Serial Driver

The installer normally handles this. If the serial device shows as `USB2.0-Serial` under *Other devices* instead of a COM port:

1. Download the CH341SER driver from the manufacturer: <https://www.wch-ic.com/downloads/CH341SER_EXE.html>
2. Install it, **or** use the driver bundled with the repository:
   ```cmd
   pnputil -a CH341SER.INF
   ```
   (run from an elevated Command Prompt)
3. After install, verify in **Device Manager → Ports (COM & LPT)** — you should see `USB-SERIAL CH340 (COMx)`.

> **Windows 11 Version 22H2 note:** some users report the bundled driver fails to install automatically. Use the manual method above if keyboard/mouse do not respond after plugging in the device.

---

## 3. Permissions

The Mini-KVM's video capture appears to Windows as a webcam. Windows privacy settings can block camera access — including for desktop apps — even after the driver is installed correctly.

Open **Settings → Privacy & security → Camera access** and make sure all three of these are **On**:

| Setting | Why it's needed |
|---|---|
| **Camera access** (master toggle) | Enables camera devices system-wide. If this is off, no app can use any camera. |
| **Let apps access your camera** | Allows apps to enumerate and open camera devices. |
| **Let desktop apps access your camera** | Allows classic Win32 / desktop apps — like Openterface QT — to open the camera. Openterface is a desktop app, not a Microsoft Store app, so this toggle is the one that actually gates it. |

If the app launches but shows a black / blank video preview while the driver is fine, the most common cause is one of these toggles being off.

---

## 4. Verify the Setup

1. Plug the Mini-KVM into the Windows host via USB.
2. Connect the target machine's HDMI output to the Mini-KVM's HDMI input.
3. Open **Openterface Mini-KVM** — the target's display should appear in the capture window.
4. Test keyboard and mouse forwarding by typing into the capture window.

If the video works but keyboard/mouse do not, the CH340 driver is the usual cause (see above).

---

## 5. Build from Source (Developers)

Only needed if you want to modify the code. x64 users who just want to run the app should use §1. ARM64 users can grab a pre-built binary from the Actions tab instead of building locally.

### Option A — Qt Creator (x64)

1. Install Qt for open source: <https://www.qt.io/download-qt-installer-oss>
   - Recommended version: **Qt 6.4.3**
2. Via Qt Maintenance Tool, add:
   - Qt MultiMedia
   - Qt SerialPort
3. Clone this repository.
4. Open the project in Qt Creator, build, run.

### Option B — MSYS2 (ARM64, local build)

> **Most users on Windows 11 ARM do not need to build from source.** Pre-built ARM64 binaries (installer + portable `.exe`) are produced by the [Windows ARM64 Build](https://github.com/TechxArtisanStudio/Openterface_QT/actions/workflows/windows-arm64-build.yaml) workflow — open a recent run on the Actions tab and download the `openterfaceQT_windows_arm64_portable` or `openterfaceQT_windows_arm64_installer` artifact. Build locally only if you want to modify the code.

The CI workflows build a fully static ARM64 executable using the MSYS2 **CLANGARM64** environment.

**Prerequisites** — install the CLANGARM64 toolchain:

```bash
pacman -S --needed \
    mingw-w64-clang-aarch64-clang \
    mingw-w64-clang-aarch64-compiler-rt \
    mingw-w64-clang-aarch64-cmake \
    mingw-w64-clang-aarch64-make \
    mingw-w64-clang-aarch64-pkgconf \
    mingw-w64-clang-aarch64-zlib \
    mingw-w64-clang-aarch64-bzip2 \
    mingw-w64-clang-aarch64-xz \
    mingw-w64-clang-aarch64-openssl \
    mingw-w64-clang-aarch64-libiconv \
    mingw-w64-clang-aarch64-libb2 \
    mingw-w64-clang-aarch64-brotli \
    mingw-w64-clang-aarch64-libjpeg-turbo \
    mingw-w64-clang-aarch64-libusb \
    mingw-w64-clang-aarch64-pcre2 \
    mingw-w64-clang-aarch64-zstd \
    mingw-w64-clang-aarch64-lz4 \
    mingw-w64-clang-aarch64-libpng \
    mingw-w64-clang-aarch64-freetype \
    mingw-w64-clang-aarch64-fontconfig \
    mingw-w64-clang-aarch64-harfbuzz \
    mingw-w64-clang-aarch64-pixman \
    mingw-w64-clang-aarch64-libxml2 \
    mingw-w64-clang-aarch64-glib2 \
    mingw-w64-clang-aarch64-gettext-runtime \
    mingw-w64-clang-aarch64-expat \
    mingw-w64-clang-aarch64-libffi \
    mingw-w64-clang-aarch64-libwinpthread
```

> `mingw-w64-clang-aarch64-libwinpthread` is **required** — glib2 and harfbuzz pull in `libwinpthread-1.dll` at runtime and it must be statically linked.

**Build** (run from the CLANGARM64 MSYS2 shell):

```bash
mkdir build && cd build
cmake .. \
    -DCMAKE_BUILD_TYPE=Release \
    -DCMAKE_C_COMPILER=/clangarm64/bin/clang \
    -DCMAKE_CXX_COMPILER=/clangarm64/bin/clang++ \
    -DCMAKE_PREFIX_PATH="C:/Qt6-arm64;C:/ffmpeg-static-arm64" \
    -DOPENTERFACE_ARCH=arm64 \
    -DOPENTERFACE_BUILD_STATIC=ON \
    -DSTATIC_LINKAGE=ON \
    -DCMAKE_EXE_LINKER_FLAGS="-static-libgcc -static-libstdc++ -Wl,-Bstatic,-lzstd,-lwinpthread,-Bdynamic"
cmake --build . -j
```

For the full static Qt + FFmpeg build, see the CI workflow: [`.github/workflows/windows-arm64-build.yaml`](https://github.com/TechxArtisanStudio/Openterface_QT/blob/main/.github/workflows/windows-arm64-build.yaml).

---

## 6. Troubleshooting

### Keyboard / Mouse not responding

1. Check **Device Manager → Ports (COM & LPT)** for `USB-SERIAL CH340 (COMx)`.
2. If missing or shows as *"Unknown device"*, reinstall the CH340 driver (see §2).
3. Unplug and re-plug the Mini-KVM.
4. If still failing, try a different USB port (preferably USB 2.0, directly on the motherboard — avoid hubs).

### Video capture not detected

1. Check **Device Manager → Cameras** (or *Imaging Devices*) — the MS2109 should appear as a webcam.
2. If the device is listed but the preview is black / blank, check **Settings → Privacy & security → Camera access** — all three toggles must be On (see §3).
3. If the device is missing entirely, try a different USB cable/port.

### "Application was unable to start correctly (0xc000007b)"

Usually a missing Visual C++ redistributable. Install the latest from Microsoft:
<https://learn.microsoft.com/en-us/cpp/windows/latest-supported-vc-redist>

### Build error: Qt6 not found

Set `CMAKE_PREFIX_PATH` to your Qt install, e.g.:
```
-DCMAKE_PREFIX_PATH="C:/Qt/6.4.3/msvc2019_64"
```

---

## Related

- [Linux Environment Setup](OpenterfaceQT‐Linux‐Environment‐Setup)
- [Linux Permission Access](Linux-permission-access)
- [Keyboard Shortcuts](Keyboard-shortcuts)
- [Common Software Problems](Common-software-problems)
- [Building from Source — BUILD.md](https://github.com/TechxArtisanStudio/Openterface_QT/blob/main/docs/BUILD.md)
- [Platform Guides — tutorial 06](https://github.com/TechxArtisanStudio/Openterface_QT/blob/main/docs/tutorial/06-platform-guides.md)
