<p align="center">
  <strong>English</strong> · <a href="./README_ZH.md">简体中文</a> · <a href="./README_ZH_TW.md">繁體中文</a> · <a href="./README_JA.md">日本語</a> · <a href="./README_KO.md">한국어</a> · <a href="./README_DE.md">Deutsch</a> · <a href="./README_FR.md">Français</a> · <a href="./README_ES.md">Español</a> · <a href="./README_IT.md">Italiano</a> · <a href="./README_NL.md">Nederlands</a>
</p>

# KeyEase for macOS

> **Official Website (10 Languages)**: https://shunshoujian.top  
> **Latest Release (`v4.3`, Apple Double-Notarized Universal DMG, 3.59 MB)**: https://api.shunshoujian.top/download/latest.dmg  
> **Free 7-Day Trial (No Card Required)**: Download, open KeyEase, and try all 6 features free for 7 days — then unlock permanently for **$9.99 USD** one-time (no subscription).  
> **Release Log & SHA-256 Verification**: https://shunshoujian.top/changelog  
> **Legal & Transparency**: [Privacy Policy](https://shunshoujian.top/privacy) · [Terms of Service](https://shunshoujian.top/terms) · [7-Day Refund Policy](https://shunshoujian.top/refund)

**KeyEase** is an ultra-lightweight, pure native Swift macOS utility built for Windows users switching to **MacBook Air, MacBook Pro, Mac mini (M1–M6+), iMac, Mac Studio, or Intel Macs**.

Instead of installing heavy Windows virtual machines or writing fragile Karabiner JSON scripts, KeyEase restores complete Windows keyboard muscle memory in 10 seconds — without modifying macOS system files.

*(Note: This repository serves as the official public documentation, release archive, SHA-256 verification log, and issue tracker for KeyEase. Verified binaries are published via GitHub Releases and the official website.)*

---

## 📸 Feature Overview

![KeyEase 6 Core Features](./features-overview.jpg)

---

## ✨ Why KeyEase?

- **Ultra-Light Native Swift**: Only **3.59 MB** Universal Binary (`arm64` + `x86_64`), ~30–60 MB quiet background RAM, zero Electron, zero Chromium, zero ads.
- **Officially Apple Double-Notarized**: Signed with Apple Developer ID (`Xiaolu Liu`, Team ID: `P7287ZBMR8`) and double-notarized (`.app` & `.dmg`) by Apple Gatekeeper.
- **Broad Hardware & OS Compatibility**: Works on **Apple Silicon (M1, M2, M3, M4, M5, M6 & newer)** and **Intel Macs**, **macOS 12 Monterey through macOS 26 Tahoe**.
- **10 Built-In Languages**: English, Simplified Chinese, Traditional Chinese, Japanese, Korean, German, French, Spanish, Italian, and Dutch.
- **100% Local & Privacy-First**: Zero keystroke logging, zero screenshot or clipboard cloud upload, zero tracking SDKs. Works permanently offline after one-time activation.
- **Free 7-Day Trial + Fair One-Time Lifetime Purchase**: Try all features free for 7 days (no card required), then **$9.99 USD** once — no subscription, 1-click self-service device transfer, backed by a [7-Day Refund Policy](https://shunshoujian.top/refund).

---

## 🚀 6 Core Features

1. **Complete Windows Keyboard Shortcuts & Finder Muscle Memory**
   - `Ctrl + C / V / X / Z / Y (Redo) / A / S / F / W / T`, `Ctrl + Shift + V` plain-text paste, `Ctrl + Shift + T` reopen closed tab, `F5` / `Ctrl + F5` browser refresh.
   - `Home` / `End` line navigation and `Ctrl + Arrow / Backspace / Delete` word editing.
   - Finder: `Enter` to open, `F2` to rename, `Delete` (or `Backspace` on MacBook) to move to Trash, and **`Ctrl + X` → `Ctrl + V` Cut & Move files**.
   - Automatic smart bypass for Terminal, SSH, VMs, Remote Desktop (TeamViewer, AnyDesk, RustDesk), and games.

2. **True Windows MRU `Alt + Tab` Window Switcher**
   - Pure AppKit centered multi-row card grid following genuine Windows Most-Recently-Used window order.
   - Switch directly between individual windows of the same app while ignoring closed Dock apps and corner notification popups.

3. **120Hz Zero-Flash Annotated Screenshots & Screen Pins (`Ctrl + Alt + A` / `Win + Shift + S` / `PrtSc`)**
   - Instant freeze-screen capture with solid red arrows, rectangles, circles, brush, mosaic blur, text labels, Desktop save, and always-on-top floating pins.
   - **Direct Paste Everywhere (`v4.1+`)**: Dual-format pasteboard output (PNG + TIFF + auto-cleaned temporary file URL) lets you press `Ctrl + V` to paste screenshots **directly onto Desktop & Finder folders** as crisp `.png` files — while still pasting seamlessly into chat apps, browsers, and editors.

4. **Finder Right-Click New Spreadsheet (`.xlsx`) & Document (`.docx`)**
   - Native `FinderSync` extension generates real ECMA-376 `.xlsx` and `.docx` files on Desktop, local folders, iCloud Drive, and OneDrive without requiring Office installed.

5. **Reliable Multi-IME Input Source Switching (`Ctrl + Shift` / `Win + Space`)**
   - Smoothly cycles between keyboard layouts and international input methods across macOS 12–26.

6. **Optional Local Clipboard History (`Alt + V` / `Option + V`)**
   - Off by default (`0 RAM` when off); enable anytime to keep 10–50 local text & screenshot entries with timestamps, click-to-zoom image preview, one-click copy (including direct paste to Desktop), and automatic password-manager concealment skip.

---

## 📊 4 Solutions Compared

![Switching from Windows to Mac — 4 Solutions Compared](./comparison.jpg)

---

## 🔒 Security & SHA-256 Verification

Every official release is signed with Apple Developer ID (`Xiaolu Liu`, Team ID: `P7287ZBMR8`), Hardened Runtime, and double-notarized (`.app` + `.dmg`) by Apple Gatekeeper.

- **Latest Version**: `v4.3` (`Build 430`)
- **File**: `ShunShouJian-v4.3.dmg` (`3,766,368` bytes / `3.59 MB`)
- **SHA-256**: `30cd0c696026cf56daf7b64b7ee364aaac51b419f7ff1be17f2230ad5467f0c1`

Verify independently in macOS Terminal:

```bash
shasum -a 256 ShunShouJian-v4.3.dmg
spctl --assess --type open --context context:primary-signature --verbose ShunShouJian-v4.3.dmg
```

---

## 📝 Recent Changelog

- **v4.3 (2026-12-28)**: Instant smooth first launch (background permission & icon prewarming), built-in **no-card 7-day free trial**, 10-language native macOS permission prompts, and refined `Ctrl+Shift` input switching (`3.59 MB`, Apple double-notarized).
- **v4.2 (2026-12-26)**: Added HID-level priority channel for enabled screenshot & global hotkeys; dual-arch universal build (`3.59 MB`), Apple double-notarized.
- **v4.1 (2026-12-26)**: Enabled direct `Ctrl + V` pasting of screenshots & clipboard history images onto Desktop / Finder folders; upgraded in-app feedback uploads with >250 KB auto-compression and parallel HTTP/2 transport.
- **v4.0 (2026-12-26)**: Unified clean international branding and native-only 10-language menus.
- **v3.9 (2026-12-25)**: Launched 10-language internationalization with on-demand zero-bloat JSON loading.

Full changelog & checksum archive: https://shunshoujian.top/changelog

---

## ❓ FAQ

**Q: I just bought a MacBook or Mac mini M4 and can't get used to macOS shortcuts. Do I need Windows dual-boot?**  
No. KeyEase runs natively on macOS (~50 MB RAM) and gives you familiar Windows shortcuts, `Alt+Tab`, screenshots, and Finder right-click new Excel/Word in 10 seconds without installing a VM.

**Q: Does KeyEase work on both Apple Silicon (M1–M6+) and Intel Macs?**  
Yes. Every release is a Universal Binary (`arm64` + `x86_64`) supporting macOS 12 Monterey through macOS 26 Tahoe.

**Q: How is KeyEase licensed?**  
One-time lifetime purchase (**$9.99 USD**), no recurring subscription, offline permanent activation, free self-service transfer when switching Macs, and a 7-day refund guarantee.

---

## 💬 Support & Feedback

We reply to every email and GitHub Issue within **24 hours**:

- 🌐 **Official Website**: https://shunshoujian.top
- 🐛 **Bug Reports & Suggestions**: Open a [GitHub Issue](../../issues)
- ✉️ **Support Email**: `mluuliu14@gmail.com`
