# Release Notes — K.A.R.E.N. Mobile `v0.2.0`

## App Metadata
- **Package ID:** `com.efty.karen.mobile`
- **Version:** `0.2.0` (`versionCode = 8`)
- **APK File:** `karen-mobile-v0.2.0.apk`
- **APK Size:** `82,407,206` bytes
- **APK SHA-256:** `4851bfa44cc66704a426101c5ec7c91c987c71b518fcbeb68472841751483f20`
- **Minimum Android:** Android 8.0 Oreo (`minSdk = 26`, `targetSdk = 35`)
- **Production Signing Certificate SHA-256:** `A2:56:A6:1C:04:22:E5:A0:E4:B3:77:15:E7:80:BA:A2:50:75:0B:DD:88:F3:E8:83:57:73:51:00:94:FE:1A:C7`

---

## English

### Highlights
- **Remote Keyboard Overhaul (English, Bangla, Conjuncts & Emoji):** Proper Unicode codepoint Backspace counting, `JSONObject`/`JSONArray` WebSocket escaping, serialized HTTP fallback ordering, `ImeAction.Send` across composer and fullscreen keyboard dock, and Enter-only submission without re-typing live drafts.
- **In-App Updater Fix:** Fixed SemVer comparison so users upgrading from `v0.1.0-phase10.5` (or local `0.1.0-phase10.9`) reliably discover `v0.2.0`.
- **Real-Time Assistant & Dialogue Stream:** Instant message delivery into Desktop Dialogue Stream with shared `conversation_id`, plus Orb voice (`AudioRecord` PCM16 → Desktop STT → female-only TTS WAV playback).
- **Full Companion Suite:** Persistent TLS-pinned LAN pairing, Windows `Downloads` & Android `Downloads/K.A.R.E.N.` chunked file sharing with SHA-256 verification, Xbox Gamepad (`BACK`/`START`/`HOME` + saved layout), smooth touchpad (2-finger V+H scroll, double-click, long-press), fused gyro air-mouse, and Unicode/Bangla clipboard sync.

### Quality Gates
- Android JUnit suite: **35 / 35 passed** (0 failures, 0 errors, 0 skipped).
- Android Lint (`lintDebug` + `lintVitalRelease`): **0 errors / fatal**.
- APK Signature (`apksigner`): **Valid (Scheme v2, RSA 4096)** matching the original production certificate.
- In-place upgrade verified via `adb install -r` over `0.1.0-phase10.9` (`versionCode = 7 → 8`).

### Known External Desktop Prerequisites
- System-wide Windows **"K.A.R.E.N. Phone Camera"** requires one-time Administrator COM registration (and trusted code signing for production distribution).
- System-wide Windows **"K.A.R.E.N. Phone Microphone"** requires enabling `Microphone (Voicemod Virtual Audio Device (WDM))` in Windows Sound Settings or installing signed **VB-CABLE**.
- Windows Firewall Private-profile rules (TCP `8443` / UDP `48443`) are required on the PC for LAN discovery and TLS pairing.

### Upgrade & Checksum Verification
Install directly **over** your existing K.A.R.E.N. Mobile app (do **not** uninstall) to keep all settings and pairing state. Verify the SHA-256 checksum against `karen-mobile-v0.2.0.apk.sha256` or `SHA256SUMS.txt`. Full instructions: **[INSTALL.md](INSTALL.md)**.

---

## বাংলা (Bangla Summary)

### `v0.2.0`-এর মূল উন্নতি
- **রিমোট কীবোর্ড আপগ্রেড (ইংরেজি, বাংলা, যুক্তাক্ষর ও ইমোজি):** সঠিক ইউনিকোড ব্যাকস্পেস গণনা, নিরাপদ JSON WebSocket এনকোডিং, সিরিয়ালাইজড HTTP ফলব্যাক, `ImeAction.Send` এবং Enter চাপলে ডুপ্লিকেট টেক্সট রিট্যাপ বাগ ফিক্স।
- **ইন-অ্যাপ আপডেটার ফিক্স:** SemVer তুলনা ঠিক করা হয়েছে, যাতে `v0.1.0-phase10.5` বা `0.1.0-phase10.9` ব্যবহারকারীরা সহজেই `v0.2.0` আপডেট পান।
- **সম্পূর্ণ কম্প্যানিয়ন ফিচার:** রিয়েল-টাইম অ্যাসিস্ট্যান্ট ও Dialogue Stream, Orb ভয়েস (নারী কণ্ঠ), TLS-পিনড স্থায়ী পেয়ারিং, Windows/Android চাঙ্কড ফাইল শেয়ারিং, Xbox গেমপ্যাড, ২-ফিঙ্গার স্ক্রল মাউসপ্যাড, জাইরো এয়ার-মাউস ও বাংলা ক্লিপবোর্ড সিঙ্ক।

বিস্তারিত ইনস্টলেশন গাইড: **[INSTALL.md](INSTALL.md)**
