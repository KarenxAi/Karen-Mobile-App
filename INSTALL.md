# Installation & Upgrade Guide — K.A.R.E.N. Mobile

Official Releases: https://github.com/KarenxAi/Karen-Mobile-App/releases  
Package ID: `com.efty.karen.mobile`  
Minimum Android: Android 8.0 Oreo (`minSdk = 26`, `targetSdk = 35`)  
Production Signing Certificate SHA-256:  
`A2:56:A6:1C:04:22:E5:A0:E4:B3:77:15:E7:80:BA:A2:50:75:0B:DD:88:F3:E8:83:57:73:51:00:94:FE:1A:C7`

> **Safety Rule:** Never install modified APKs from unofficial websites, messaging groups, or third-party app stores. Always download directly from `github.com/KarenxAi/Karen-Mobile-App/releases`.

---

## Step-by-Step Installation (English)

1. **Open the official Releases page:** Visit https://github.com/KarenxAi/Karen-Mobile-App/releases in your browser (no GitHub account required).
2. **Download the official APK:** Select the release version you want and download the `.apk` asset.
3. **Download the SHA-256 checksum file:** Download the matching `.sha256` file from the same release.
4. **Verify the checksum:** Confirm the file hash matches before installing:
   - **Windows PowerShell:**
     ```powershell
     Get-FileHash .\karen-mobile-v<version>.apk -Algorithm SHA256
     ```
   - **Linux / macOS / Termux:**
     ```bash
     sha256sum -c karen-mobile-v<version>.apk.sha256
     ```
   - **Optional signer verification (Android SDK `apksigner`):**
     ```bash
     apksigner verify --print-certs karen-mobile-v<version>.apk
     ```
     Confirm `Signer #1 certificate SHA-256 digest` equals:
     `a256a61c0422e5a0e4b37715e780baa250750bdd88f3e8835773510094fe1ac7`
5. **Open the APK:** Locate the downloaded file in your Android File Manager or browser Downloads list and tap it.
6. **Allow installation from this source (if prompted):** Tap **Settings**, enable **Allow from this source** for that specific browser/file manager only, and return.
7. **Review the Android package installer:** Verify the app name (**K.A.R.E.N.**) and confirm no unexpected system warning appears.
8. **Confirm installation:** Tap **Install**. K.A.R.E.N. never installs silently and never bypasses Android's installer prompt.
9. **Open K.A.R.E.N.:** Launch the app from your home screen or app drawer.
10. **Pair with your Windows PC:** Open **Menu → Device Pairing**, scan the QR code shown in your desktop app under **Settings → Mobile Connect**, confirm the TLS fingerprint, and approve the pairing request on your PC.

---

## Upgrading Without Losing App Data

1. Download the newer official APK from https://github.com/KarenxAi/Karen-Mobile-App/releases (or use **Menu → App Update → Check for Updates** inside the app).
2. Verify its SHA-256 checksum against the release's `.sha256` asset.
3. Install the APK **directly over** the existing installation (do **not** uninstall first).
4. Android preserves your existing app data (paired PCs, DataStore preferences, theme preset, and Keystore tokens) when the package ID (`com.efty.karen.mobile`) and signing certificate match.
5. In-app updates download over **HTTPS only** into a temporary `.part` file, delete partial files on cancel/error, verify SHA-256, package ID, and signer continuity, and then open Android's official installer for your explicit confirmation.

### Signature Mismatch ("App not installed" / certificate conflict)
- Android automatically rejects any update signed with a different certificate than the installed app.
- **Do NOT casually uninstall the existing app**, because uninstalling can permanently delete your local app data and pairing state.
- First, verify that you downloaded the APK strictly from `https://github.com/KarenxAi/Karen-Mobile-App/releases` and that its SHA-256 checksum and signer digest match the official values above.
- If the official release digest matches this document yet still conflicts with your installed copy, you may have an earlier development/debug build installed. Verify the source and contact the project maintainer through the official repository issue/security channel before making any change that deletes app data.

---

## ধাপে ধাপে ইনস্টলেশন গাইড (বাংলা)

১. **অফিসিয়াল Releases পেজ খুলুন:** ব্রাউজারে https://github.com/KarenxAi/Karen-Mobile-App/releases খুলুন (GitHub অ্যাকাউন্ট লাগবে না)।  
২. **APK ডাউনলোড করুন:** পছন্দের রিলিজ থেকে অফিসিয়াল `.apk` ফাইলটি ডাউনলোড করুন।  
৩. **SHA-256 চেকসাম ডাউনলোড করুন:** একই রিলিজ থেকে `.sha256` ফাইলটিও ডাউনলোড করুন।  
৪. **চেকসাম যাচাই করুন:** উপরের কমান্ড (`Get-FileHash` বা `sha256sum -c`) দিয়ে APK ফাইলটির SHA-256 হ্যাশ মিলিয়ে নিন। চাইলে `apksigner verify --print-certs` দিয়ে সার্টিফিকেট SHA-256 মিলিয়ে নিন।  
৫. **ফাইল ম্যানেজার থেকে APK খুলুন:** ডাউনলোড করা `.apk` ফাইলে ট্যাপ করুন।  
৬. **Allow from this source অনুমতি দিন:** Android চাইলে **Settings**-এ গিয়ে শুধুমাত্র ওই নির্দিষ্ট ব্রাউজার বা ফাইল ম্যানেজারের জন্য অনুমতি চালু করুন।  
৭. **ইনস্টলার পর্যালোচনা করুন:** অ্যাপের নাম (**K.A.R.E.N.**) ও সতর্কবার্তা দেখে নিন।  
৮. **ইনস্টল নিশ্চিত করুন:** **Install** বাটনে ট্যাপ করুন (নীরব ইনস্টলেশন করা হয় না)।  
৯. **অ্যাপ চালু করুন:** হোম স্ক্রিন বা অ্যাপ ড্রয়ার থেকে K.A.R.E.N. খুলুন।  
১০. **PC-এর সাথে পেয়ার করুন:** **Menu → Device Pairing** খুলে ডেস্কটপ অ্যাপের **Settings → Mobile Connect** থেকে QR কোড স্ক্যান করুন, TLS ফিঙ্গারপ্রিন্ট নিশ্চিত করুন এবং PC-তে পেয়ারিং অনুমোদন করুন।

### ডেটা না হারিয়ে আপডেট ও Signature Mismatch
- সবসময় নতুন অফিসিয়াল APK আগের অ্যাপের **উপরেই** ইনস্টল করুন — আগে uninstall করবেন না।
- Android যদি **Signature Mismatch** দেখায়, তাহলে বুঝবেন APK-টি অন্য কী দিয়ে সাইন করা। কখনোই সতর্কবার্তা এড়িয়ে যাবেন না এবং হুট করে অ্যাপ uninstall করবেন না (কারণ এতে ডেটা মুছে যেতে পারে)। অফিসিয়াল সোর্স ও চেকসাম যাচাই করুন এবং প্রয়োজনে এই রিপোজিটরির অফিসিয়াল সিকিউরিটি/ইস্যু চ্যানেলের মাধ্যমে রক্ষণাবেক্ষণকারীর সাথে যোগাযোগ করুন।
