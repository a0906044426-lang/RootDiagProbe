# RootDiagProbe - Android Temp Root & KSU Diagnostic Tool

A lightweight diagnostic utility designed for Android enthusiasts and modders (supports English, Traditional Chinese, and Japanese). 

Before attempting to run bootloader-locked **Temporary Root (Temp Root)** exploit tools, use **RootDiagProbe** to pre-check your device environment and avoid unnecessary crashes, bootloops, or execution errors.

## ✨ Key Features
* **Temp Root Compatibility Assessment**: Automatically inspects your Linux Kernel version (`uname -r`), Android API level, and Security Patch date to determine whether your device meets the conditions for Temp Root exploits.
* **2-Second Background Trigger Monitor**: Tap "Start Monitoring" to jump to your home screen and launch your target exploit app; RootDiagProbe will automatically return to the foreground after 2 seconds to verify if `uid=0` and SELinux states have changed.
* **Low-Level Environment Overview**: Displays device model, supported ABIs, SELinux enforcement status (`getenforce`), and existing `su` / `KernelSU (ksud)` binary paths.

## 📥 How to Download & Use
1. Go to the **[Releases](../../releases)** section on the right and download the latest `.apk` file.
2. Install and open **RootDiagProbe** to view your device's system details and Temp Root compatibility verdict.
3. *(Optional)* To test an exploit tool in real time, tap the monitoring button, launch your target app within 2 seconds, and wait for the app to automatically bring back the updated diagnostic report.

## ⚠️ Disclaimer
* This application is strictly a **read-only diagnostic and compatibility checker**. It does **not** contain any exploit code, rooting binaries, or system modification capabilities.
* Compatibility results are for reference only and may vary depending on vendor security mechanisms (such as Samsung Knox).
