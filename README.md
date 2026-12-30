# K.A.R.E.N. Mobile (Android)

Official public distribution repository for the **K.A.R.E.N. Mobile** Android companion app (*Kinetic Artificial Responsive Efty's Network*).

> **Release Status:** The first verified GitHub Release (**Beta / Pre-release**) is **pending** GitHub Actions CI verification and physical-device smoke testing.
> Once published, the direct APK download and SHA-256 checksum will appear on the [GitHub Releases](https://github.com/KarenxAi/Karen-Mobile-App/releases) page.
>
> **Known Media Limitations (Current Build):**
> - Native Android WebRTC `PeerConnection` is **not** yet integrated; streaming uses TLS-pinned WSS fallbacks, which are not equivalent to native WebRTC.
> - Desktop host live audio capture is **not** yet wired; the backend audio track currently emits silence frames rather than live microphone/loopback audio.

---

## English

### What is K.A.R.E.N.?
**K.A.R.E.N.** is a Windows personal AI assistant focused on local control, privacy, and secure LAN connectivity with its companion Android app. No cloud relay or Firebase backend is required to connect your phone and PC.

### What the Android Companion App Currently Does
- **Secure LAN Pairing:** Pair with your Windows PC via QR code (`karen://`, `KRN-`, JSON) or manual private IPv4 with strict TLS certificate fingerprint pinning.
- **Dashboard & Monitoring:** Live telemetry (CPU, RAM, LAN throughput, uptime) and session security activity.
- **Remote PC Control:** Touchpad mouse, keyboard input, hotkeys, and landscape gamepad layout.
- **Screen, Webcam & Audio Interfaces:** TLS-pinned WSS media fallbacks (`screen/stream`, `webcam/stream`, `audio/stream`) — see Known Limitations above.
- **File Transfer & Approvals:** Allowlisted file browsing/transfer, task viewing, foreground/background approval prompts, allowlisted system controls, and Emergency Stop.
- **Customization & Updates:** 14 Google AI Studio Compose screens, 6 theme presets, and HTTPS-verified in-app update checking via `AndroidUpdateManager`.

### Supported Android Version & App Identity
| Property | Value |
| --- | --- |
| Package ID | `com.efty.karen.mobile` |
| Minimum Android | Android 8.0 Oreo (`minSdk = 26`) |
| Target Android | Android 15 (`targetSdk = 35`) |
| Current Prepared Build | `0.1.0-phase9.7` (`versionCode = 1`, Pre-release / Pending CI) |
| Official Releases | https://github.com/KarenxAi/Karen-Mobile-App/releases |
| Production Certificate SHA-256 | `A2:56:A6:1C:04:22:E5:A0:E4:B3:77:15:E7:80:BA:A2:50:75:0B:DD:88:F3:E8:83:57:73:51:00:94:FE:1A:C7` |

*(No fabricated screenshots are published. Authentic screenshots will be added after capture on a physical Android device.)*

### Download & Install (Quick Summary)
You do **not** need Git, GitHub login, or Android Studio to install K.A.R.E.N. Mobile.
1. Open the [Releases](https://github.com/KarenxAi/Karen-Mobile-App/releases) page and download the official `.apk` and `.sha256` checksum files.
2. Verify the SHA-256 checksum (optional but recommended).
3. Tap the `.apk` file in your Android file manager.
4. When Android asks, enable **Allow from this source** for that browser/file manager.
5. Confirm installation manually and open **K.A.R.E.N.** to pair with your PC.

Full step-by-step guide: **[INSTALL.md](INSTALL.md)**

### Upgrading
Download the newer official APK (or use **Menu → App Update → Check for Updates** inside the app) and install it **over** the existing app. In-place upgrades preserve your app data when signed by the same production certificate. See **[INSTALL.md](INSTALL.md#upgrading-without-losing-app-data)** for signature-mismatch guidance.

### Security & Privacy
- Local LAN communication only; TLS certificate fingerprint pinning enforced.
- Android Keystore AES-256-GCM token storage; `allowBackup="false"` and `usesCleartextTraffic="false"`.
- In-app updates enforce HTTPS-only downloads, SHA-256 checksum matching, package identity, and signing-certificate continuity.
- Never installs silently — Android's official installer always asks for your confirmation.

See **[SECURITY.md](SECURITY.md)**.

### Troubleshooting
- **App not installed:** Confirm Android 8.0+, sufficient storage, and that you did not previously install a debug build with a different key.
- **Blocked by Play Protect / unknown source:** Enable **Allow from this source** only for your trusted browser/file manager, and always verify the official source & SHA-256 checksum first.
- **QR pairing fails:** Confirm phone and PC are on the same reachable local network (no guest Wi-Fi isolation), refresh the QR code on desktop, and allow **Camera** permission when prompted.
- **Update check fails:** Draft and prerelease builds are ignored on the stable channel; wait for a published official release.

### Official Source Repository
Source development repository: `fsefty/karen-source` (private source repository).  
This public repository (`KarenxAi/Karen-Mobile-App`) hosts official documentation, release notes, checksums, and signed Android APK releases only.

---

## বাংলা (Bangla Guide)

### K.A.R.E.N. কী?
**K.A.R.E.N.** (*Kinetic Artificial Responsive Efty's Network*) হলো Windows কম্পিউটারের জন্য তৈরি একটি ব্যক্তিগত AI অ্যাসিস্ট্যান্ট, যা কোনো ক্লাউড রিলে ছাড়াই আপনার লোকাল নেটওয়ার্কে (LAN) নিরাপদভাবে Android ফোনের সাথে যুক্ত হয়।

### Android App কী কাজে ব্যবহার হয়?
- **নিরাপদ পেয়ারিং:** Windows PC-এর QR কোড স্ক্যান করে বা প্রাইভেট IP দিয়ে TLS ফিঙ্গারপ্রিন্ট যাচাইয়ের মাধ্যমে সংযুক্ত হওয়া।
- **সিস্টেম মনিটরিং:** CPU, RAM, নেটওয়ার্ক স্পিড এবং সিকিউরিটি লগ দেখা।
- **রিমোট কন্ট্রোল:** মাউস, কীবোর্ড, শর্টকাট ও গেমপ্যাড দিয়ে PC নিয়ন্ত্রণ।
- **ফাইল ও টাস্ক:** অনুমোদিত ফাইল ট্রান্সফার, টাস্ক/অ্যাপ্রুভাল দেখা, সিস্টেম কন্ট্রোল এবং **Emergency Stop**।
- **থিম ও আপডেট:** ১৪টি আসল স্ক্রিন, ৬টি থিম এবং নিরাপদ ইন-অ্যাপ আপডেট চেক।

*(বর্তমান সীমাবদ্ধতা: Native Android WebRTC `PeerConnection` এবং ডেস্কটপ লাইভ অডিও ক্যাপচার এখনো সম্পূর্ণ যুক্ত হয়নি। বিস্তারিত **[RELEASE_NOTES.md](RELEASE_NOTES.md)**-এ দেখুন।)*

### কীভাবে APK ডাউনলোড ও ইনস্টল করবেন?
1. [GitHub Releases](https://github.com/KarenxAi/Karen-Mobile-App/releases) পেজ থেকে সর্বশেষ অফিসিয়াল `.apk` এবং `.sha256` ফাইল ডাউনলোড করুন (কোনো GitHub লগইন বা Android Studio লাগবে না)।
2. আপনার Android ফাইল ম্যানেজার থেকে `.apk` ফাইলটিতে ট্যাপ করুন।
3. Android যদি *"Allow from this source"* অনুমতি চায়, তাহলে **Settings**-এ গিয়ে আপনার ব্রাউজার বা ফাইল ম্যানেজারের জন্য অনুমতি চালু করে ফিরে আসুন।
4. **Install** বাটনে ট্যাপ করে ইনস্টল নিশ্চিত করুন (K.A.R.E.N. কখনোই নীরবে ইনস্টল হয় না)।
5. অ্যাপ খুলে **Menu → Device Pairing** থেকে ডেস্কটপ অ্যাপের **Settings → Mobile Connect** QR কোড স্ক্যান করুন।

### পরবর্তী Version কীভাবে Update করবেন?
নতুন অফিসিয়াল APK ডাউনলোড করে (অথবা অ্যাপের **Menu → App Update → Check for Updates** ব্যবহার করে) আগের অ্যাপের **উপরেই** ইনস্টল করুন। একই অফিসিয়াল সার্টিফিকেট দিয়ে সাইন করা থাকলে আপনার অ্যাপের ডেটা ও পেয়ারিং সুরক্ষিত থাকবে।

### Install বা Update ব্যর্থ হলে কী করবেন?
- Signature mismatch দেখলে কখনোই সতর্কবার্তা এড়িয়ে যাবেন না — অফিসিয়াল [Releases](https://github.com/KarenxAi/Karen-Mobile-App/releases) পেজ থেকে APK পুনরায় ডাউনলোড করে SHA-256 চেকসাম মিলিয়ে নিন।
- অযথা পুরোনো অ্যাপ **uninstall** করবেন না, কারণ এতে অ্যাপের ডেটা মুছে যেতে পারে।

সম্পূর্ণ বাংলা ও ইংরেজি নির্দেশিকা: **[INSTALL.md](INSTALL.md)**  
নিরাপত্তা নীতি: **[SECURITY.md](SECURITY.md)** | পরিবর্তন তালিকা: **[CHANGELOG.md](CHANGELOG.md)**
