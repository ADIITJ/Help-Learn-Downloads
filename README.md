# Help Learn

A personal learning workspace for **Apple Silicon Mac** and **Windows x64**.

[Visit the website](https://adiitj.github.io/Help-Learn-Downloads/) · [Download the latest release](https://github.com/ADIITJ/Help-Learn-Downloads/releases/latest)

Free direct installers. No GitHub account is needed. This repository contains the public website, installers, checksums and update metadata. Application source remains in a separate private repository.

## Installation

**Mac:** Download the Apple Silicon DMG, open it, and drag Help Learn into Applications. macOS 14 or later is required. A ZIP is available for portable copying. These builds use an ad-hoc signature and are **not Apple notarized**. If macOS blocks the first launch, verify the download origin and checksums, then follow [Apple's per-app approval instructions](https://support.apple.com/en-us/102445). Managed devices may prohibit overrides. Do not disable Gatekeeper globally.

**Windows:** Download `Help-Learn-Windows-x64-Setup.exe` and run the current-user installer. Windows 10/11 x64 and WebView2 are required; the installer offers WebView2 installation when missing. The installer is **not Authenticode signed**; Windows may display an unknown-publisher/SmartScreen prompt. Verify the source and SHA256SUMS before choosing whether to proceed. No administrator installation is normally required.

**Updates:** Use Check for Updates inside the app. Mac uses Sparkle Ed25519 signatures; Windows uses Tauri signed updater packages. The signature keys are pinned in each app. Downloads do not contain shared GitHub credentials. You choose when to install and restart. Update signing is separate from Apple's notarization or Microsoft's publisher-signing services.

## Getting started

- Import an existing Markdown course without a key. The app provides a prompt to copy into the chat where you made the course, then previews the returned table before importing.
- Or configure your own OpenAI, Anthropic, Gemini, or Vertex AI credential. External provider usage has its own terms and charges.
- Courses, manual progress, general lesson notebooks, and separate video/article text and image notes are stored on your computer and persist after restarts.

Back up the entire local data folder. There is no automatic cross-device sync. Credentials are kept in the operating system's credential store. Downloads never include the developer's courses or API keys.

## Attribution

Publisher: **ADIITJ**. Static product mark: **HL-47CE-F0EC**. Product marks do not identify installations, people, or devices. Screenshot resemblance and product marks can offer attribution clues, but do not prove copying.

Free personal use of official binaries. Source reuse, rebranding and redistribution are reserved under the included NOTICE. Third-party course materials remain owned by their publishers.
