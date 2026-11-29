# Neon Pulse Visualizer — Android APK Build Guide

This package contains a complete, ready-to-compile Android Gradle project wrapping your HTML app inside a hardware-accelerated Android WebView with runtime microphone permission handling and Android 10+ AudioPlaybackCapture system audio streaming.

## Option A: Build APK in the Cloud via GitHub Actions (No Android Studio needed)
1. Unzip this folder and push it to a new GitHub repository.
2. Open the **Actions** tab in your GitHub repository.
3. Run the **Build Android APK** workflow (or it runs automatically on push).
4. Download **app-debug.apk** from the workflow run's Artifacts section (~90 seconds).

## Option B: Build APK Locally with Android Studio or Gradle
1. Open this folder in **Android Studio** (or ensure JDK 17 + Android SDK 34 are installed).
2. Run:
   ```bash
   gradle assembleDebug
   ```
3. Install onto a connected Android phone via ADB:
   ```bash
   adb install -r app/build/outputs/apk/debug/app-debug.apk
   ```
