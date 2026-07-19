# Gradient-For-Quest-1



Gradient is a lightweight homebrew and system-tweak toolkit for the Meta Quest 1, allowing you to unlock hidden features, boost performance, and customize the interface via safe ADB commands.

---

## Quick Start
*   **Reqs:** Quest 1 (Dev Mode), ADB installed or Meta Quest Dev Hub, USB-C connection.

Run `adb devices` to find the serial number, then put it where it says "YOUR_SERIAL_NUMBER".

---

## The Mod Toolkit: Fun Stuff
Run these commands in your terminal (replace YOUR_SERIAL_NUMBER with your actual headset code):

### 1. Legacy Menu Layout
```bash
adb -s YOUR_SERIAL_NUMBER shell setprop debug.oculus.vrshell.home.legacy null && adb -s YOUR_SERIAL_NUMBER shell pm clear com.oculus.vrshell
```

### 2. High-Res Graphics (2048x2048)
```bash
adb -s YOUR_SERIAL_NUMBER shell setprop debug.oculus.textureWidth 2048 && adb -s YOUR_SERIAL_NUMBER shell setprop debug.oculus.textureHeight 2048
```

### 3. CPU/GPU Max Performance (Level 5)
```bash
adb -s YOUR_SERIAL_NUMBER shell setprop debug.oculus.cpuLevel 5 && adb -s YOUR_SERIAL_NUMBER shell setprop debug.oculus.gpuLevel 5
```

### 4. 1080p Recording (15Mbps)
```bash
adb -s YOUR_SERIAL_NUMBER shell setprop debug.oculus.capture.width 1920 && adb -s YOUR_SERIAL_NUMBER shell setprop debug.oculus.capture.height 1080 && adb -s YOUR_SERIAL_NUMBER shell setprop debug.oculus.capture.bitrate 15000000
```

### 5. Disable Guardian Grid
```bash
adb -s YOUR_SERIAL_NUMBER shell setprop debug.oculus.guardian_pause 1
```

---

## How to Undo
These modifications are non-permanent. A simple headset restart will revert changes to default.
