# K.A.R.E.N. Mobile (Android)

Official public distribution repository for the **K.A.R.E.N. Mobile** Android companion app (*Kinetic Artificial Responsive Efty's Network*).

[![Download K.A.R.E.N. Mobile APK](https://img.shields.io/badge/Download%20v0.2.0%20APK-Releases-3DDC84?style=for-the-badge&logo=android&logoColor=white)](https://github.com/KarenxAi/Karen-Mobile-App/releases/latest)

---

## English

### What is K.A.R.E.N.?
**K.A.R.E.N.** is a Windows personal AI assistant focused on local control, privacy, and secure LAN connectivity with its companion Android app. No cloud relay or Firebase backend is required to connect your phone and PC.

### Features
- **Secure LAN Pairing:** Pair with your Windows PC via QR code (`karen://`, `KRN-`, JSON) or manual private IPv4 with strict constant-time TLS certificate fingerprint pinning.
- **Real-Time Assistant & Dialogue Stream:** Send messages directly into Desktop Dialogue Stream with instant SSE delivery, shared conversation history, and Orb voice (`AudioRecord` PCM16 → Desktop STT → female-only TTS WAV playback).
- **Remote Keyboard (EN, Bangla, Conjuncts & Emoji):** Live character streaming with Unicode codepoint Backspace diffing, `JSONObject`/`JSONArray` WebSocket escaping, serialized HTTP fallback, `ImeAction.Send`, and Enter-only submission without duplicating live drafts.
- **Mousepad, Gyro Air-Mouse & Xbox Gamepad:** Smooth touchpad with strict 2-finger V+H scroll, double-click, and long-press; fused `GAME_ROTATION_VECTOR` air-mouse; Xbox Gamepad (`BACK`/`START`/`HOME`) with drag-edit layout persistence.
- **Bidirectional File Sharing & Clipboard:** Browse Windows `Downloads` and Android `Downloads/K.A.R.E.N.` with multi-file chunked transfers, SHA-256 verification, pause/resume/cancel, and Win32 Unicode/Bangla clipboard sync with secret filtering.
- **Monitoring, Security & Approvals:** Live CPU/RAM/LAN telemetry, approval-gated power controls, Emergency Stop, permission/activity logs, 14 authentic Google AI Studio Compose screens, 6 theme presets, and HTTPS-verified in-app updates.

### Supported Android Version & Latest Release
| Property | Value |
| --- | --- |
| Package ID | `com.efty.karen.mobile` |
| Latest Release | **`v0.2.0`** (`versionCode = 8`) |
| APK Size | `82,407,206` bytes |
| APK SHA-256 | `4851bfa44cc66704a426101c5ec7c91c987c71b518fcbeb68472841751483f20` |
| Minimum Android | Android 8.0 Oreo (`minSdk = 26`) |
| Target Android | Android 15 (`targetSdk = 35`) |
| Official Releases | https://github.com/KarenxAi/Karen-Mobile-App/releases |
| Production Certificate SHA-256 | `A2:56:A6:1C:04:22:E5:A0:E4:B3:77:15:E7:80:BA:A2:50:75:0B:DD:88:F3:E8:83:57:73:51:00:94:FE:1A:C7` |

### Download & Install
No Git, GitHub login, or Android Studio is required.
1. Open [Releases](https://github.com/KarenxAi/Karen-Mobile-App/releases/latest) and download **`karen-mobile-v0.2.0.apk`** and **`karen-mobile-v0.2.0.apk.sha256`**.
2. Optionally verify the SHA-256 checksum (`4851bfa44cc66704a426101c5ec7c91c987c71b518fcbeb68472841751483f20`).
3. Tap the APK in your Android file manager.
4. Enable **Allow from this source** if prompted, then tap **Install**.
5. Open **K.A.R.E.N.** and scan the QR code from Desktop **Settings → Mobile Connect**.

Full guide: **[INSTALL.md](INSTALL.md)** | Security policy: **[SECURITY.md](SECURITY.md)** | Changes: **[CHANGELOG.md](CHANGELOG.md)**

### Upgrading Without Losing Data
Use **Menu → App Update → Check for Updates** or install the newer official APK directly **over** your existing app. In-place upgrades preserve pairing and settings when signed by the same production certificate (`A2:56:A6:...:1A:C7`).

### Permissions & Privacy
- Local LAN communication only; zero cloud relay, zero analytics SDKs, zero embedded API keys.
- `allowBackup="false"`, `usesCleartextTraffic="false"`, `FileProvider` `exported="false"`, `NEARBY_WIFI_DEVICES` (`neverForLocation`).
- `CAMERA`, `RECORD_AUDIO`, and `POST_NOTIFICATIONS` are requested only when you use QR/webcam, microphone/voice, or background approval notifications.
- Android Keystore AES-256-GCM token storage; strict leaf-certificate TLS pinning.

### Known Desktop Host Prerequisites
- System-wide Windows **"K.A.R.E.N. Phone Camera"** requires one-time Administrator COM registration of the native Media Foundation virtual camera DLL (and trusted code signing for production Windows distribution).
- System-wide Windows **"K.A.R.E.N. Phone Microphone"** requires enabling `Microphone (Voicemod Virtual Audio Device (WDM))` in Windows Sound Settings or installing signed **VB-CABLE**.
- Windows Firewall Private-profile rules (TCP `8443`, UDP `48443`) are required on the PC for LAN discovery and pairing.

### Troubleshooting
- **App not installed:** Ensure Android 8.0+, sufficient free storage, and no conflicting debug-key build installed.
- **QR / LAN connection fails:** Confirm phone and PC are on the same private Wi-Fi/LAN (not guest/isolated Wi-Fi) and PC firewall permits Private-profile TCP `8443` / UDP `48443`.
- **Update check fails:** Stable channel ignores draft/prerelease entries; retry on an active internet connection.

### Source Repository
Development source is maintained privately in `fsefty/karen-source`. This repository (`KarenxAi/Karen-Mobile-App`) hosts official public documentation, checksums, release notes, and signed APK releases only.

---

## বাংলা (Bangla Guide)

### K.A.R.E.N. কী?
**K.A.R.E.N.** (*Kinetic Artificial Responsive Efty's Network*) হলো Windows কম্পিউটারের জন্য তৈরি একটি ব্যক্তিগত AI অ্যাসিস্ট্যান্ট, যা কোনো ক্লাউড রিলে ছাড়াই আপনার লোকাল নেটওয়ার্কে (LAN) নিরাপদভাবে Android ফোনের সাথে যুক্ত হয়।

### কীভাবে APK ডাউনলোড ও ইনস্টল করবেন?
1. [GitHub Releases](https://github.com/KarenxAi/Karen-Mobile-App/releases/latest) পেজ থেকে **`karen-mobile-v0.2.0.apk`** এবং **`karen-mobile-v0.2.0.apk.sha256`** ডাউনলোড করুন।
2. আপনার ফাইল ম্যানেজার থেকে APK ফাইলটিতে ট্যাপ করুন।
3. Android যদি *"Allow from this source"* অনুমতি চায়, তবে তা চালু করে **Install** করুন।
4. অ্যাপ খুলে ডেস্কটপের **Settings → Mobile Connect** QR কোড স্ক্যান করে পেয়ার করুন।

### পরবর্তী Version Update
অ্যাপের **Menu → App Update → Check for Updates** থেকে অথবা নতুন অফিসিয়াল APK আগের অ্যাপের **উপরেই** ইনস্টল করুন — একই সার্টিফিকেট থাকলে আপনার ডেটা ও পেয়ারিং সুরক্ষিত থাকবে।

বিস্তারিত: **[INSTALL.md](INSTALL.md)** | নিরাপত্তা: **[SECURITY.md](SECURITY.md)** | পরিবর্তন তালিকা: **[CHANGELOG.md](CHANGELOG.md)**
