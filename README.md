# Umal.ai (عملائي) for Chrome

Umal.ai helps you send personalised messages to your own customer lists from WhatsApp Web.

- Website, download and install steps: https://umalai.rkzly.com/en/download/ (Arabic: https://umalai.rkzly.com/ar/download/)
- Support: https://umalai.rkzly.com/en/support/ or email yaaajes@gmail.com
- Privacy policy: https://umalai.rkzly.com/en/privacy/ (a copy is in [PRIVACY.md](PRIVACY.md))

## Verify your download
The download page lists the SHA-256 of the current zip. Compare it with the output of `certutil -hashfile umal-ai.zip SHA256` on Windows or `shasum -a 256 umal-ai.zip` on macOS and Linux.

## Umal.ai Pro: one-click updates (0.6.2 and later)

| File | What it is |
|---|---|
| [pro/umal-ai-pro-0.6.2.zip](https://raw.githubusercontent.com/yaj3es-netizen/brandname-releases/main/pro/umal-ai-pro-0.6.2.zip) | Umal.ai Pro 0.6.2 (one "Umal.ai Pro" folder inside, Load unpacked) |
| [updater/umal-ai-pro-updater-0.6.2.zip](https://raw.githubusercontent.com/yaj3es-netizen/brandname-releases/main/updater/umal-ai-pro-updater-0.6.2.zip) | Windows Updater: run `install.bat` once, then "Update now" inside Umal.ai Pro installs every new version in one click |
| [store/umal-ai-extension-0.6.1.zip](https://raw.githubusercontent.com/yaj3es-netizen/brandname-releases/main/store/umal-ai-extension-0.6.1.zip) | Chrome Web Store upload (store edition, unchanged in 0.6.2) |
| [SHA256SUMS-0.6.2.txt](https://raw.githubusercontent.com/yaj3es-netizen/brandname-releases/main/SHA256SUMS-0.6.2.txt) | SHA-256 of the three files above |
| [updates/pro.json](https://raw.githubusercontent.com/yaj3es-netizen/brandname-releases/main/updates/pro.json) | Update feed read by Umal.ai Pro and its Updater: `version`, `url`, `sha256`, `size`, `notes_en`, `notes_ar`, `released`, `updater_url` |

Every download is checked against its SHA-256 before anything on your computer changes.
