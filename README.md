# Gradient-For-Quest-1
wwdawdawda.png
Gradient is a set of ADB commands designed to safely downgrade the Meta Quest 1 user interface to the oldest available layouts hidden inside the system cache. While it naturally pulls up the classic v30+ layout, it is theoretically possible to force the system shell even further back.

---

## Quick Start Guide

Follow these steps to temporarily shift your Quest 1 interface into legacy mode.

### 1. Prerequisites
* A Meta Quest 1 headset with Developer Mode enabled.
* A computer with ADB (Android Debug Bridge) or Meta Quest Developer Hub installed.
* A USB-C data cable connecting your headset to your PC.

### 2. Find Your Headset Serial Number
Before running the command, check your active ADB connections to find your headset's serial tag:
```bash
adb devices
```
*Copy the alphanumeric code string next to your device.*

### 3. Apply the Gradient Downgrade
Run the following combined command string in your terminal. Replace YOUR_SERIAL_NUMBER with your actual headset code:

```bash
adb -s YOUR_SERIAL_NUMBER shell setprop debug.oculus.vrshell.home.legacy null && adb -s YOUR_SERIAL_NUMBER shell pm clear com.oculus.vrshell
```

### 4. Wake the Interface
Put on your headset and press the physical Oculus Button on your right controller. The screen will flash black and reload into the vintage, flat legacy toolbar menu layout!

---

## How to Undo (Return to Default)

This modification is completely safe and non-permanent. If you want to safely restore your Quest 1 back to the standard modern layout, simply restart or power-cycle your headset or run this command:

```bash
adb -s YOUR_SERIAL_NUMBER shell pm clear com.oculus.vrshell
```

---

## Project Goals
* Force trigger the v30+ legacy flat navigation menu.
* Discover valid argument parameters to force-render the pre-v12 light gray menu assets.
* Map out UI element coordinates to build a 1:1 standalone Unity remake of early Oculus environments.
