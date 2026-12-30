# Security Policy — K.A.R.E.N. Mobile

## Official Distribution & Source
- **Official Android Release Repository:** https://github.com/KarenxAi/Karen-Mobile-App
- **Official Release Downloads:** https://github.com/KarenxAi/Karen-Mobile-App/releases
- **Official Source Repository:** `fsefty/karen-source` (private source repository)
- **Android Package ID:** `com.efty.karen.mobile`
- **Production Signing Certificate SHA-256:**  
  `A2:56:A6:1C:04:22:E5:A0:E4:B3:77:15:E7:80:BA:A2:50:75:0B:DD:88:F3:E8:83:57:73:51:00:94:FE:1A:C7`

Only install APKs downloaded from the official repository above whose SHA-256 checksum and signing certificate fingerprint match the published values.

## Security Architecture
- Local LAN transport only — no cloud relay or Firebase backend.
- Strict TLS certificate SHA-256 fingerprint pinning during pairing and WSS sessions.
- Android Keystore AES-256-GCM encryption for device tokens; `allowBackup="false"` and `usesCleartextTraffic="false"`.
- Runtime permissions (`CAMERA`, `RECORD_AUDIO`, `POST_NOTIFICATIONS`) are requested only when needed.
- `FileProvider` is strictly scoped to `cache/karen_updates/` for APK updates.
- In-app updates (`AndroidUpdateManager`) enforce HTTPS-only downloads, draft/prerelease blocking on the stable channel, atomic `.part` download cleanup, SHA-256 verification, package identity check, signing-certificate continuity check, and explicit Android package installer confirmation (never silent).

## Reporting a Vulnerability
Do **not** post exploit details, tokens, credentials, or private user data in a public issue.

Please report security issues privately using **GitHub Security Advisories** on this repository (`Security` tab → `Report a vulnerability`, if enabled) or through the repository maintainer's verified GitHub account profile.

## Secret & Signing Key Policy
No private keys, `.p12`/`.jks` keystores, passwords, DPAPI blobs, or personal credentials are ever stored in this repository or in the source repository.
