# Codex Mobile
origional APP :
[![Android CI](https://github.com/aeewws/codex-mobile-oneapk/actions/workflows/android-ci.yml/badge.svg)](https://github.com/aeewws/codex-mobile-oneapk/actions/workflows/android-ci.yml)
[![MIT License](https://img.shields.io/github/license/aeewws/codex-mobile-oneapk)](LICENSE)
![Platform](https://img.shields.io/badge/platform-Android%209%2B%20arm64--v8a%20%7C%20x86__64-3DDC84)
![Status](https://img.shields.io/badge/status-offline--gguf%20single--apk-0A7EA4)

Codex Mobile is an Android AI coding assistant designed as a mobile-native product rather than a terminal wrapper.

This version runs **100% offline using local `.gguf` models** via on-device `llama.cpp` inference and writes generated files **directly into any user-selected folder** via Android's Storage Access Framework (SAF). It requires no internet connection, no root access, no external Termux installation, and no OpenAI login—with English as the sole default language across the entire app.

Quick links: [Project brief](docs/project-brief.en.md) · [Setup](docs/setup.en.md) · [Roadmap](docs/roadmap.en.md) · [Contributing](CONTRIBUTING.md) · [Security](SECURITY.md)

## Direct Download

If you want to install and use the app without building from source, download the APK from the Releases page:

- [Latest release]
- Recommended asset: `app-debug.apk` (`io.github.aeewws.codexmobile`)

Fastest path after install:

1. Install the APK on your Android device
2. Open **Workspace** and pick any local `.gguf` model file from device storage
3. Select an **Output Folder** using the system folder picker (with persistent read/write access)
4. Choose your preferred folder write mode (`Read-Only`, `Ask Before Write`, or `Auto-Write`)
5. Start chatting offline and writing code or files directly into your selected folder

## Why This Exists

Terminal-first coding workflows are powerful on desktop, but poorly suited for touchscreens and mobile environments. Codex Mobile focuses on turning local AI-assisted coding into a true Android-first workflow without requiring cloud connectivity or root setup.

Current focus areas:

- Chat-first mobile coding experience running fully offline on-device
- Direct reading, editing, and writing inside a user-chosen project folder
- Local thread persistence, history management, and streaming generation controls
- Mobile-friendly model parameter tuning (`n_ctx`, CPU threads, temperature, max tokens)
- Safe, zero-broad-permission file access compliant with modern Android storage rules

## What Changed In This Version

- **Offline `.gguf` Inference Engine:** Integrated on-device `llama.cpp` (`llamacpp-kotlin`) as the default engine—no internet, no embedded CLI binary, and no OpenAI account required.
- **Direct Selected-Folder File Writing:** Added Android SAF (`OpenDocumentTree` + `DocumentFile`) support to browse, read, create, overwrite, and delete files directly inside the chosen output folder, with path-traversal protection and automatic subfolder creation.
- **AI File Directives & One-Tap Save:** Automatically parses `<read_file>` and `<write_file>` / fenced file directives during offline generation (respecting your write permission mode), and adds a **Write to Folder** button directly on chat code blocks.
- **English-Only Localization & Cleanup:** Replaced all Chinese UI strings, runtime messages, and resources with English, and removed legacy Chinese WebView assets and region-specific pickers (such as WPS Office).
- **Zero Root & Zero Broad Storage Permissions:** Runs completely unrooted using Android's system Photo Picker and SAF document pickers, while keeping the legacy CLI backend available in **Settings** as an optional mode.

## Current Status

This project is an active, functional Android prototype built around local on-device inference and direct workspace editing.

- Native Android app built with Jetpack Compose and Material Design 3
- Supports `arm64-v8a` and `x86_64` ABIs out of the box
- Runs local `.gguf` models offline with streaming token output and stop controls
- Persists offline conversations, renames, archives, and model/folder selections locally
- English-only UI and documentation
- Optional legacy CLI backend mode available in **Settings** for advanced custom setups

This repository publishes the Android app source project only, not bundled GGUF model weights.

## Screenshots

| Attachments | History | Settings |
| --- | --- | --- |
| ![Attachments](docs/images/attachments.jpg) | ![History](docs/images/history.jpg) | ![Settings](docs/images/settings.jpg) |

## Current Capabilities

- Pick any local `.gguf` model with header validation, automatic reload on launch, and configurable `n_ctx`, thread count, temperature, and max tokens
- Select a target output folder via SAF with persistent read/write access across app restarts
- Inspect, create, edit, and delete files inside the selected folder from the **Workspace → Files** panel
- Execute automatic `<read_file>` context lookups and `<write_file>` creations/updates with **Read-Only**, **Ask Before Write**, or **Auto-Write** permission modes
- Save any generated code block to a custom relative path in one tap via **Write to Folder**
- Attach images (Camera / Photo Picker) and documents (PDF, DOCX, XLSX, text, or files from the selected folder) without broad storage permissions
- Manage offline chat threads locally (create, switch, rename, archive, restore, delete)
- Optionally switch to the legacy CLI backend in **Settings** if an embedded/local runtime is provided

## Architecture Overview

```mermaid
graph TD
    A[Codex Mobile App<br>Jetpack Compose UI] --> B[Local GGUF Engine<br>llama.cpp on-device]
    A --> C[Workspace File Manager<br>Android SAF / DocumentFile]
    A --> D[Offline Conversation Store<br>Local JSON History]
    B -->|Streaming tokens & directives| E[Workspace Action Parser<br>read_file / write_file]
    E -->|Respects PermissionMode| C
    C -->|Direct Read / Write| F[User-Selected Folder]
    A -.->|Optional Legacy Mode| G[CLI Backend Manager]

    style A fill:#0A7EA4,stroke:#fff,stroke-width:2px,color:#fff
    style B fill:#3DDC84,stroke:#fff,stroke-width:2px,color:#fff
    style C fill:#333,stroke:#fff,stroke-width:2px,color:#fff
```

## Repository Signals

- Android CI runs on pull requests and pushes to `main`
- Issue templates and pull request templates are configured
- Dependabot is enabled for dependency updates
- Security policy and code ownership files are included

## Environment & Runtime Expectations

End-user requirements:

- Android 9+ device (`minSdk 28`)
- `arm64-v8a` or `x86_64` architecture
- A `.gguf` model file stored on the device
- No internet connection, browser login, or root access required for offline mode

Developer build requirements:

- JDK 21 and Android SDK (compileSdk 36, minSdk 28, targetSdk 36)
- Standard Gradle build (no external runtime archive required for offline GGUF mode)
- Optional: `CODEX_MOBILE_RUNTIME_ARCHIVE` only if you want to package an optional CLI runtime for the legacy backend mode

See [docs/setup.en.md](docs/setup.en.md) for additional setup notes.

## Development

Build configuration:

- Single unified package (`io.github.aeewws.codexmobile`) with `arm64-v8a` and `x86_64` native support
- Uses `androidx.documentfile` for SAF folder operations and `llamacpp-kotlin` for local GGUF inference

Common local commands:

```bash
./gradlew testDebugUnitTest
./gradlew assembleDebug
```

(Optional) If packaging a legacy CLI runtime archive alongside the offline GGUF engine:

```bash
export CODEX_MOBILE_RUNTIME_ARCHIVE=/absolute/path/to/codex-runtime-package
```

## Repository Boundaries

This repository contains the Android application source code only.

Excluded from the repository:

- `.gguf` model weights and user-generated workspace files
- Local offline chat histories (`offline_gguf_threads.json`)
- App-private auth/runtime files and caches
- Embedded runtime archives or device-specific root configurations
- Machine-local `local.properties` or private release keystores

## Current Limitations

- Inference speed and maximum context size depend on device RAM, CPU performance, and `.gguf` quantization size
- `.gguf` model files must be provided on-device by the user (none are bundled inside the APK)
- Small or heavily quantized local models may require explicit prompting to reliably emit `<write_file>` tags instead of standard Markdown code blocks (use the **Write to Folder** button on any code block as a fallback)
- Legacy CLI backend mode still requires a separate runtime archive injected at build time

## Roadmap & Contributing

See [docs/roadmap.en.md](docs/roadmap.en.md) for upcoming plans.

If you would like to contribute, please read [CONTRIBUTING.md](CONTRIBUTING.md) first.

## Notes

This project is not affiliated with OpenAI, `llama.cpp` maintainers, or Termux. On-device GGUF inference is powered by `llamacpp-kotlin` / `llama.cpp`, and direct folder access relies exclusively on Android's standard Storage Access Framework.

## License

This project is licensed under the [MIT License](LICENSE).
