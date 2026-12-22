<img width="1024" height="1024" alt="Gemini_Generated_Image_cb53feefa37ef69f" src="https://github.com/user-attachments/assets/5cb41da2-a077-4660-8b45-6eb5f9cbfb0f" />
# Deplay

A lightweight, open-source Android TV launcher designed to debloat and streamline the **Play TV BOX 4K**. Deplay focuses strictly on **apps**, **profiles**, and **settings**—no promotional rails, no sponsored rows, and no extra clutter.

> **Disclaimer:** Deplay is an independent community project and is **not affiliated with, endorsed by, or associated with Play** or its partners.

## Highlights

- **Free & open-source:** Inspect, modify, and build the source code yourself.
- **Low memory footprint:** Uses **less than 512 MB** of device memory.
- **Focused UX:** Dedicated solely to launching apps, switching profiles, and opening settings.
- **Build-to-install:** No prebuilt APK distribution required—compile the APK directly from source.

## Features

- **Apps view:** Clean grid/row access to installed TV and sideloaded applications.
- **Profiles:** Switch between user profiles without navigating carrier/operator overlays.
- **Settings:** Quick shortcuts to Android TV and system configuration screens.

## Building & Installing the APK

Prebuilt APKs are not published; to install Deplay, build it locally using Android Studio or Gradle.

### Prerequisites

- **JDK** (matching your Android Gradle Plugin requirements)
- **Android SDK** with platform tools (`adb`)
- **Play TV BOX 4K** with **ADB over TCP/IP** (or USB debugging, if supported) enabled

### Build from Source

1. Clone the repository:

   ```bash
   git clone [https://github.com/](https://github.com/)<your-username>/deplay.git
   cd deplay
