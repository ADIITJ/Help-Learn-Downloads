# Help Learn — private Mac downloads

Free native learning workspace for invited users. This repository contains **downloadable applications and release instructions only**. Application source is kept separately and is not included in this repository or GitHub's generated source archives.

Download the latest release from the **Releases** section. Choose:

- **DMG**: open it, drag Help Learn into Applications, eject the image, then open the app.
- **Universal ZIP**: unzip and copy Help Learn.app to Applications or another writable folder.

Both formats support Apple Silicon and Intel Macs running **macOS 14 or later**. No Xcode, Homebrew, Python, installer service, App Store account, or subscription is required to run Help Learn. Downloaders need a GitHub account and access to this private repository.

The free build is **ad-hoc signed and not Apple notarized**. Gatekeeper may require a first-launch approval. Verify the official download and SHA-256 checksums, then follow [Apple's per-app approval instructions](https://support.apple.com/en-us/102445) if you choose to trust it. Managed work/school Macs may prohibit that approval. Keep normal security protections enabled.

Use **Import existing course** without API keys: copy its prompt into the chat where you already built your course, paste back the Markdown answer, preview, and import. Optional in-app AI/search APIs require your own provider credentials and have their own account/quota terms.

Courses, notes, imported context, handwritten attachments and progress are stored locally in `~/Library/Application Support/HelpLearn`. They survive app and Mac restarts. Quit the app on both Macs before copying the entire folder to transfer an existing library. API keys remain in each Mac's Keychain. Downloads contain no developer courses or credentials.

## Attribution and integrity

Publisher: **ADIITJ**. Product identity: `47CE9E80-F0EC-4934-AF87-B071F405A0BC`. Public mark: **HL-47CE-F0EC**.

The UI and icon have a seven-bar product seal. **About Help Learn** shows a release/source fingerprint and an offline integrity check. Release assets include `ReleaseManifest.json` and `SHA256SUMS.txt` for comparison with the trusted files here. These marks identify the product/build, not users or devices. There is no screenshot collection, telemetry or installation tracker. A screenshot mark alone does not establish copying.

Copyright © 2026 ADIITJ. The binary is free for personal learning. Rebranding, removal of attribution, source reuse and redistribution require publisher permission. Third-party educational resources and user content retain their respective ownership and terms. See the NOTICE supplied with the app.
