# Arc (Android, Kotlin + Jetpack Compose)

[![Build APK](../../actions/workflows/build.yml/badge.svg)](../../actions/workflows/build.yml)

Bring-your-own-key AI chat app. Providers: OpenAI, Anthropic, Google Gemini, OpenRouter, any OpenAI-compatible endpoint.

## Screenshots
<p>
  <img src="docs/screenshots/screen-1.jpg" width="150">
  <img src="docs/screenshots/screen-2.jpg" width="150">
  <img src="docs/screenshots/screen-4.jpg" width="150">
  <img src="docs/screenshots/screen-5.jpg" width="150">
</p>

## Open & run
1. Android Studio (Koala or newer) -> File > Open -> this folder. Let Gradle sync (it downloads the wrapper/Gradle 8.7).
2. Run on a device/emulator with Google Play services (API 26+).
3. Settings > Add API key (use + for as many as you like) and pick a model from the box above the keyboard.

## Enable Google Drive sync
1. console.cloud.google.com > create a project > APIs & Services > enable **Google Drive API**.
2. OAuth consent screen: add the scope `.../auth/drive.file` and add yourself as a test user.
3. Credentials > Create OAuth client ID > **Android**: package `com.aichat.app` + your debug SHA-1
   (`./gradlew signingReport`).
4. In the app: Settings > Connect to Drive. The app looks for the folder (default `AIChatHistory`),
   uses it if present, creates it if not. Each chat is stored as `chat_<id>.json` in it.

## How the requirements map to code
| # | Requirement | Where |
|---|-------------|-------|
| 1 | API key per provider, multiple keys | `Providers.kt`, `SettingsUi.kt` (AccountDialog), `Store.kt` (encrypted) |
| 2-3 | Drive folder check/create, chat history in it | `DriveStore.ensureFolder/save/list/load`, `DriveAuth.kt` |
| 4 | ChatGPT/Claude-style chats, history drawer, titles, delete | `ChatViewModel.kt`, `Ui.kt` (HistoryPanel) |
| 5 | Rich rendering: tables, LaTeX, code+copy, Mermaid, any Unicode/RTL script, per-file widgets | `Ui.kt` (MarkdownView, FileWidget) |
| 6 | Settings: keys, Drive, system prompt, temperature, tokens, theme, font... | `SettingsUi.kt`, `Data.kt` (SettingsSchema) |
| 7 | Home = New chat, model switcher + attach in input, incognito toggle top-right | `Ui.kt` (ChatScreen, InputBar) |
| 8 | AI-initiated model switching | system prompt lists models; tool `switch_model` |
| 9 | AI can read/change every setting | tools `get_settings` / `update_setting` driven by SettingsSchema |

## AI tool protocol
The model ends a reply with a fenced ```tool block (JSON). The app runs it, adds a `[tool_result]`
message, and the model continues (max 5 rounds). Works the same on every provider.
Safety: API keys are never visible to the AI; `ai_can_edit_settings` can only be changed by the user.

## Adding a setting
Add one `SettingDef` to `SettingsSchema` in `Data.kt`. It appears in the Settings screen and is
automatically readable/editable by the AI.

## Notes / limits
- Markdown rendering loads marked, KaTeX, mermaid from jsDelivr (needs internet). To work offline,
  bundle those files in `assets/` and point the `<script>` tags there.
- Default model IDs are presets; edit them per key to any model your account supports.
- Images and PDFs are sent natively (PDF: Anthropic, Gemini, OpenAI); text/CSV/code files are inlined.
- Incognito chats are held in memory only: not saved locally and not sent to Drive.

## Command-line build
`./gradlew assembleDebug` — the included `gradlew` script downloads Gradle 8.7 on first run
(no wrapper jar needed). Requires JDK 17 and the Android SDK (platform 34); set `ANDROID_HOME`
or `sdk.dir` in `local.properties`. APK: `app/build/outputs/apk/debug/app-debug.apk`.

## Performance design (why it is smooth)
- Chat text is rendered by a **native Compose markdown renderer** (`Markdown.kt`): no WebView per message.
  Only LaTeX display blocks and Mermaid diagrams use a WebView, and only after the reply is finished.
- Streaming tokens are buffered and flushed ~20x/second; only the live bubble recomposes. The list is
  `reverseLayout`, so it stays pinned to the newest message with no scroll calls.
- Each setting is its own state object (typing in the system prompt no longer redraws the app); disk writes are debounced.
- Encrypted storage, JSON building (base64 attachments), image decoding and Drive I/O all run off the main thread.
- No build is `debuggable` and release uses R8; Compose baseline profiles are installed via profileinstaller.
  For best results install the **release** APK.

## Model availability + auto-switching
- Dots: green = available, yellow = slow/unstable, red = unavailable, grey = not checked yet.
- Status comes from (a) a 1-token test request per model every ~3 min while the app is open (Settings: "Check model availability")
  and (b) the real outcome of every chat request (HTTP 429/5xx/overloaded/timeouts turn a model red/yellow).
- Settings > "Auto-switch models": before each message the app uses the best green model; if a model is overloaded
  mid-request it silently retries on the next best one and shows a notice. A model you pick by hand is respected unless it is red.
- The AI sees each model's status and can call `switch_model` too.

## Chat titles
After the first reply, the AI writes a short title for the chat (stored in history and as the Drive file description).
