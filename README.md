# KeyEase顺手键 (KeyEase for macOS)

> **Official Website (10 Languages)**: https://shunshoujian.top  
> **Latest Release (`v4.2`, Apple Double-Notarized Universal DMG, 3.49 MB)**: https://api.shunshoujian.top/download/latest.dmg  
> **Release Log & SHA-256 Verification**: https://shunshoujian.top/changelog  
> **Legal & Transparency**: [Privacy Policy](https://shunshoujian.top/privacy) · [Terms of Service](https://shunshoujian.top/terms) · [7-Day Refund Policy](https://shunshoujian.top/refund)

**KeyEase** (Chinese name: **KeyEase顺手键 / KeyEase順手鍵**) is a super-lightweight, pure native Swift macOS utility built for Windows users switching to **MacBook Air, MacBook Pro, Mac mini (M1–M6+), iMac, Mac Studio, or Intel Macs**.

Instead of installing heavy Windows VMs or writing fragile Karabiner JSON scripts, KeyEase restores complete Windows muscle memory in 10 seconds — without modifying macOS system files.

*(Note: This repository is the official public documentation, release archive, SHA-256 checksum verification, and issue tracker for KeyEase. Application binaries are distributed via GitHub Releases and the official website.)*

---

## 📸 Preview / 功能一览

![KeyEase 6 Core Features](./features-overview.jpg)

![KeyEase vs Other Solutions](./comparison.jpg)

---

## ✨ Why KeyEase? / 为什么选择 KeyEase顺手键？

- **Ultra-Light Native Swift**: Only **3.49 MB** Universal Binary (`arm64` + `x86_64`), ~30–60 MB quiet background RAM, zero Electron, zero Chromium, zero ads.
- **Officially Apple Double-Notarized**: Signed with official Apple Developer ID (`Xiaolu Liu`, Team ID: `P7287ZBMR8`) and double-notarized (`.app` & `.dmg`) by Apple Gatekeeper.
- **Broad Hardware & OS Compatibility**: Works on **Apple Silicon (M1, M2, M3, M4, M5, M6 & newer)** and **Intel Macs**, **macOS 12 Monterey through macOS 26 Tahoe**.
- **10 Native Built-In Languages**: `简体中文`, `繁體中文`, `English`, `日本語`, `한국어`, `Deutsch`, `Français`, `Español`, `Italiano`, `Nederlands`.
- **100% Local & Privacy-First**: Zero keystroke logging, zero screenshot/clipboard cloud upload, zero tracking SDKs. Works permanently offline after one-time activation.
- **Fair One-Time Lifetime Purchase**: **$4.99 USD** (International) / **¥29.9 CNY** (China) — no subscription, 1-click self-service device transfer, backed by a [7-Day Refund Policy](https://shunshoujian.top/refund).

---

## 🚀 6 Core Features / 六大核心功能

1. **Complete Windows Keyboard Shortcuts & Finder Muscle Memory**
   - `Ctrl + C / V / X / Z / Y (Redo) / A / S / F / W / T`, `Ctrl + Shift + V` plain-text paste, `Ctrl + Shift + T` reopen closed tab, `F5` / `Ctrl + F5` browser refresh.
   - `Home` / `End` line navigation and `Ctrl + Arrow / Backspace / Delete` word editing.
   - Finder: `Enter` to open, `F2` to rename, `Delete` (or `Backspace` on MacBook) to move to Trash, and **`Ctrl + X` → `Ctrl + V` Cut & Move files**.
   - Automatic smart bypass for Terminal, SSH, VMs, Remote Desktop (TeamViewer, AnyDesk, RustDesk, ToDesk, Sunlogin), and games.

2. **True Windows MRU `Alt + Tab` Window Switcher**
   - Pure AppKit centered multi-row card grid following genuine Windows Most-Recently-Used window order.
   - Switch directly between individual windows of the same app while ignoring closed Dock apps and corner notification popups.

3. **120Hz Zero-Flash Annotated Screenshots & Screen Pins (`Ctrl + Alt + A` / `Win + Shift + S` / `PrtSc`)**
   - Instant freeze-screen capture with solid red arrows, rectangles, circles, brush, mosaic blur, text labels, Desktop save, and always-on-top floating pins.
   - **Direct Paste Everywhere (`v4.1+`)**: Dual-format pasteboard output (PNG + TIFF + auto-cleaned temporary file URL) lets you press `Ctrl + V` to paste screenshots **directly onto Desktop & Finder folders** as crisp `.png` files — while still pasting seamlessly into chat apps, browsers, and editors.

4. **Finder Right-Click New Spreadsheet (`.xlsx`) & Document (`.docx`)**
   - Native `FinderSync` extension generates real ECMA-376 `.xlsx` and `.docx` files on Desktop, local folders, iCloud Drive, and OneDrive without requiring WPS or Microsoft Office installed.

5. **Reliable Multi-IME Input Source Switching (`Ctrl + Shift` / `Win + Space`)**
   - Smoothly cycles between keyboard layouts and CJK/international IMEs (ABC, Apple Pinyin, Sogou, etc.) on macOS 12–26.

6. **Optional Local Clipboard History (`Alt + V` / `Option + V`)**
   - Off by default (`0 RAM` when off); enable anytime to keep 10–50 local text & screenshot entries with timestamps, click-to-zoom image preview, one-click copy (including direct paste to Desktop), and automatic password-manager concealment skip.

---

## 📊 Quick Comparison / 方案对比

| Criterion / 维度 | macOS Key Swap | Karabiner Scripts | Windows VM / Dual-Boot | **KeyEase顺手键** |
| :--- | :--- | :--- | :--- | :--- |
| Setup / 上手难度 | Easy (many conflicts) | Complex JSON rules | Heavy install | **Ready in 10s / 10 秒上手** |
| Footprint / 资源占用 | 0 MB | ~60 MB | 40 GB+ disk · 8 GB+ RAM | **3.49 MB · ~50 MB RAM** |
| Right-Click New `.xlsx`/`.docx` | No | No | Yes | **Native Finder Menu / 原生右键** |
| Windows `Alt + Tab` Grid | No | No | Yes | **True MRU Grid / 真窗口级切窗** |
| Screenshot & Paste to Desktop | No | No | Extra app needed | **Built-In / 截完直贴桌面和微信** |
| Terminal / Game Safety | Breaks globally | Manual rules | Separate OS | **Automatic Smart Bypass / 智能避让** |

---

## 🔒 Security & SHA-256 Verification / 官方签名与哈希校验

Every official build is signed with Apple Developer ID (`Xiaolu Liu`, Team ID: `P7287ZBMR8`), Hardened Runtime, and double-notarized (`.app` + `.dmg`) by Apple Gatekeeper.

- **Latest Version**: `v4.2` (`Build 420`)
- **File**: `ShunShouJian-v4.2.dmg` (`3,658,782` bytes / `3.49 MB`)
- **SHA-256**: `df4ad1232e1976809d00a48b7c43a29b2f371f9da45d60767bbd773337dc25ac`

Verify independently in macOS Terminal:

```bash
shasum -a 256 ShunShouJian-v4.2.dmg
spctl --assess --type execute --verbose /Applications/顺手键.app
codesign -dvv /Applications/顺手键.app
```

---

## 📝 Recent Changelog / 最近更新记录

- **v4.2 (2026-12-26)**: Added HID-level priority channel for enabled screenshot & global hotkeys; dual-arch universal build (`3.49 MB`), Apple double-notarized.
- **v4.1 (2026-12-26)**: Enabled direct `Ctrl + V` pasting of screenshots & clipboard history images onto Desktop / Finder folders; upgraded in-app feedback uploads with >250 KB auto-compression and parallel HTTP/2 transport.
- **v4.0 (2026-12-26)**: Unified `KeyEase顺手键` / `KeyEase` branding and clean native-only 10-language menus.
- **v3.9 (2026-12-25)**: Launched 10-language internationalization with on-demand zero-bloat JSON loading.

Full changelog & checksum archive: https://shunshoujian.top/changelog

---

## ❓ FAQ / 常见问题

**Q: I just bought a MacBook / Mac mini M4 and can't get used to macOS shortcuts. Do I need to install Windows dual-boot?**  
No. KeyEase顺手键 runs natively on macOS (~50 MB RAM) and gives you Windows shortcuts, `Alt+Tab`, screenshots, and Finder right-click new Excel/Word in 10 seconds without touching Windows VMs.

**Q: Does KeyEase work on both Apple Silicon (M1–M6+) and Intel Macs?**  
Yes. Every release is a Universal Binary (`arm64` + `x86_64`) supporting macOS 12 Monterey through macOS 26 Tahoe.

**Q: How is KeyEase licensed?**  
One-time lifetime purchase (**$4.99 USD** international / **¥29.9 CNY** China), no recurring subscription, offline permanent activation, free self-service transfer when switching Macs, and a 7-day refund guarantee.

---

## 💬 Support & Feedback / 官方支持与问题反馈

We reply to every email and GitHub Issue within **24 hours**:

- 🌐 **Official Website**: https://shunshoujian.top
- 🐛 **Bug Reports & Feature Requests**: Open a [GitHub Issue](../../issues)
- ✉️ **International Support**: `mluuliu14@gmail.com`
- ✉️ **中国区售后邮箱**: `172213288@qq.com`
