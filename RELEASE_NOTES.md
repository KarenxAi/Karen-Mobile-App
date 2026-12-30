# Release Notes — K.A.R.E.N. Mobile `v0.1.0-phase9.7` (Draft / Pre-release)

> **Status:** Not yet published publicly — awaiting GitHub Actions signed CI dry-run verification and physical-device smoke testing. This release will be marked as a **Pre-release / Beta** when published before hardware testing is completed.

## App Metadata
- **Package ID:** `com.efty.karen.mobile`
- **Version:** `0.1.0-phase9.7` (`versionCode = 1`)
- **Minimum Android:** Android 8.0 Oreo (`minSdk = 26`, `targetSdk = 35`)
- **Production Certificate SHA-256:** `A2:56:A6:1C:04:22:E5:A0:E4:B3:77:15:E7:80:BA:A2:50:75:0B:DD:88:F3:E8:83:57:73:51:00:94:FE:1A:C7`

---

## English

### What's Included
- All 14 authentic Google AI Studio Compose screens and 6 theme presets.
- Official adaptive, round, legacy, and Android 13+ monochrome launcher icons.
- Secure LAN Gateway pairing (`karen://`, `KRN-`, JSON), strict TLS SHA-256 pinning, and Android Keystore AES-256-GCM token storage.
- Live PC telemetry, remote mouse/keyboard/gamepad, allowlisted file transfer, task & approval handling, system controls, and Emergency Stop.
- Hardened in-app updater (`AndroidUpdateManager`) targeting `KarenxAi/Karen-Mobile-App` with HTTPS-only downloads, `.part` atomic download cleanup, SHA-256 verification, package ID check, signing-certificate verification, and explicit Android installer confirmation.

### Known Limitations (Read Before Installing)
- **Native Android WebRTC `PeerConnection` is not yet integrated.** Media streaming uses TLS-pinned WSS fallbacks (`LanMediaClient`), which are not equivalent to native WebRTC.
- **Desktop host live audio capture is not yet wired.** The backend audio track currently emits silence frames instead of live microphone/loopback audio.
- **Physical Android device testing is pending.** Clean install, in-place upgrade, QR camera pairing, screen/webcam streaming, audio, and updater install confirmation have not yet been verified on physical hardware.

### Installation
Follow **[INSTALL.md](INSTALL.md)** for step-by-step installation, SHA-256 checksum verification, *Allow from this source* instructions, and data-preserving upgrade steps.

---

## বাংলা (Bangla Summary)

### এই ভার্সনে যা আছে
- ১৪টি আসল Google AI Studio Compose স্ক্রিন ও ৬টি থিম।
- অফিসিয়াল adaptive/round/monochrome লঞ্চার আইকন।
- নিরাপদ LAN পেয়ারিং, TLS ফিঙ্গারপ্রিন্ট পিনিং এবং Keystore টোকেন সুরক্ষা।
- লাইভ PC টেলিমেট্রি, রিমোট মাউস/কীবোর্ড/গেমপ্যাড, ফাইল ট্রান্সফার, টাস্ক/অ্যাপ্রুভাল এবং Emergency Stop।
- HTTPS-only এবং SHA-256 যাচাইকৃত ইন-অ্যাপ আপডেট সিস্টেম (`KarenxAi/Karen-Mobile-App`)।

### জানা সীমাবদ্ধতা
- Native Android WebRTC `PeerConnection` এখনো যুক্ত হয়নি (WSS fallback নেটিভ WebRTC-এর সমতুল্য নয়)।
- ডেস্কটপ লাইভ অডিও ক্যাপচার এখনো যুক্ত হয়নি (বর্তমান ট্র্যাক শুধু silence frame পাঠায়)।
- আসল Android ফোনে ইনস্টল, আপডেট ও হার্ডওয়্যার পরীক্ষা এখনো বাকি (**PENDING**)।

বিস্তারিত ইনস্টলেশন গাইড: **[INSTALL.md](INSTALL.md)**
