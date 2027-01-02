# Changelog — K.A.R.E.N. Mobile

## `v0.2.0` (`versionCode = 8`) — 2027-01-02
### Added & Improved
- **Remote Keyboard Unicode & IME Hardening (English, Bangla, Conjuncts & Emoji):**
  - `AssistantInputGuard.diffLiveTyping()` now uses Unicode `codePointCount()` so deleting an astral-plane emoji sends 1 `Backspace` instead of 2 UTF-16 code units, and raises the replacement cap from 40 to 200 characters.
  - `LanWebSocketClient` switched `key_type` / `key_hotkey` serialization to `org.json.JSONObject` / `JSONArray` (safe for quotes, tabs, newlines, and Bangla text) and tracks `@Volatile connected` state.
  - `KarenViewModel.updateTypingDraft()` serializes HTTP fallback backspaces + text inside a single coroutine to prevent out-of-order edits during WebSocket reconnects.
  - `ControlScreen` adds `ImeAction.Send` + `KeyboardActions(onSend)` to `TypingComposerCard` and the fullscreen keyboard dock, routing fullscreen Enter through `onSendTypedText()`.
  - Paired Windows host fix (`input_control.py`): sequential UTF-16 surrogate pairs (`high down/up`, then `low down/up`) with `5 ms` pacing and `\r\n`/`\t` virtual-key handling (verified verbatim on Windows 11 Notepad with English, tab, Bangla word, conjuncts `ক্ষ`/`জ্ঞ`, emoji `😀`, Enter, and Backspace).
- **Updater SemVer Comparison Fix (`AndroidUpdateLogic`):**
  - Fixed `compareVersions()` so pre-release tags like `0.1.0-phase10.5` and `0.1.0-phase10.9` properly evaluate as older than `0.2.0` (and `0.1.0-phase12.0` > `0.1.0-phase10.9`), ensuring seamless in-app upgrades.
- **Included from `v0.1.0-phase10.9` (`versionCode = 7`):**
  - Real-time Assistant → Desktop Dialogue Stream (`chat_message_user` / `chat_message_assistant` SSE events).
  - Native Compose `TextFieldValue` IME on `VoiceScreen`, persistent digest-only trusted pairing (`lan_gateway_state.json` v2), Windows `Downloads` bidirectional chunked file sharing (`MediaStore.Downloads`), Xbox Gamepad **View (`BACK`)** & **Menu (`START`)** with layout persistence, 2-finger V+H touchpad scroll + fused `GAME_ROTATION_VECTOR` air-mouse, Orb voice (`AudioRecord` PCM16 → Desktop STT → female-only TTS), and Win32 Unicode/Bangla clipboard sync.

### Fixed
- **Live Keyboard Enter Duplication:** Pressing Enter after live typing clears the draft and sends only `Enter` — never re-types the draft.
- **Updater False "Up to Date":** Previously, `0.1.0-phase12.0` parsed as `[0, 1, 0, 0]` and compared lower than `0.1.0-phase10.5`.

### Known External Desktop Prerequisites (Not Android Bugs)
- System-wide **"K.A.R.E.N. Phone Camera"** (`MFCreateVirtualCamera` DLL) requires one-time Administrator COM registration (`HKLM`) and a trusted code-signing certificate for production distribution.
- System-wide **"K.A.R.E.N. Phone Microphone"** requires enabling `Microphone (Voicemod Virtual Audio Device (WDM))` in Windows Sound Settings (verified `1000.00 Hz` FFT loopback on WDM-KS) or installing signed **VB-CABLE**.
- Live LAN sessions across Windows Firewall require scoped Private-profile rules (TCP `8443`, UDP `48443`).

## `v0.1.0-phase10.5` (`versionCode = 3`) — 2026-12-31
- Initial public release on `KarenxAi/Karen-Mobile-App`.
