# Changelog — K.A.R.E.N. Mobile

## Unreleased / Prepared (`0.1.0-phase9.7`, `versionCode = 1`) — Pre-release / Pending CI & Device QA
### Added
- Integrated all 14 authentic Google AI Studio Compose screens and 6 theme presets (`Electric Blue`, `Electric Cyan`, `Neon Orange`, `Cyber Violet`, `Emerald Pulse`, `Crimson Glow`).
- Added adaptive, round, legacy, and Android 13+ monochrome launcher icons from official branding.
- Connected production LAN Gateway pairing (`karen://`, `KRN-`, JSON), strict TLS SHA-256 pinning, Android Keystore AES-256-GCM token storage, live telemetry, remote input/gamepad, allowlisted file transfer, tasks, approvals, system controls, and Emergency Stop.
- Added `LanMediaClient` for TLS-pinned WSS fallbacks (`screen/stream`, `webcam/stream`, `audio/stream`).
- Implemented hardened `AndroidUpdateManager` and `AndroidUpdateLogic` targeting `KarenxAi/Karen-Mobile-App` with HTTPS-only downloads, atomic `.part` temp files, SHA-256 verification, package identity check, signing-certificate continuity check, and user-confirmed `FileProvider` install flow.

### Fixed
- Aligned `AndroidUpdateLogic.kt` trusted release URL allowlist with `https://github.com/KarenxAi/Karen-Mobile-App/releases/` and added regression unit test coverage.

### Known Limitations
- Native Android WebRTC `PeerConnection` is **not** yet integrated (WSS media fallbacks are not equivalent to native WebRTC).
- Desktop host live audio capture is **not** yet wired (the host audio track currently emits silence frames).
- Physical Android device verification (install, upgrade, camera QR, live LAN media, updater end-to-end) is still **pending**.
