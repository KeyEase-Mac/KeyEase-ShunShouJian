<p align="center">
  <a href="./README.md">English</a> · <a href="./README_ZH.md">简体中文</a> · <a href="./README_ZH_TW.md">繁體中文</a> · <strong>日本語</strong> · <a href="./README_KO.md">한국어</a> · <a href="./README_DE.md">Deutsch</a> · <a href="./README_FR.md">Français</a> · <a href="./README_ES.md">Español</a> · <a href="./README_IT.md">Italiano</a> · <a href="./README_NL.md">Nederlands</a>
</p>

# KeyEase for macOS — WindowsからMacへ乗り換えた人の必須ネイティブツール

> **公式サイト（10言語対応）**: https://shunshoujian.top  
> **最新 Apple公証ユニバーサル版（`v4.2`, 3.49 MB）**: https://api.shunshoujian.top/download/latest.dmg  
> **更新履歴・SHA-256検証**: https://shunshoujian.top/changelog  
> **規約とポリシー**: [プライバシーポリシー](https://shunshoujian.top/privacy) · [利用規約](https://shunshoujian.top/terms) · [7日間返金ポリシー](https://shunshoujian.top/refund)

**KeyEase** は、Windows から **MacBook Air / MacBook Pro / Mac mini（M1〜M6+）/ iMac / Intel Mac** に乗り換えたユーザーのための超軽量ネイティブ Swift ユーティリティです。仮想マシンや複雑な設定スクリプトなしで、インストール後わずか 10 秒で慣れ親しんだ Windows のショートカット操作、`Alt+Tab` ウィンドウ切替、注釈付きスクリーンショット、Finder 右クリックでの Excel / Word 新規作成を実現します。

![KeyEase 6 Core Features](./features-overview.jpg)

## 🚀 6つの主な機能

1. **Windows 習慣のショートカット＆Finder 強化**：`Ctrl+C/V/X/Z/Y/A/S/F/W/T`、`F5` 更新、`F2` 名前変更、`Enter` でファイルを開く、`Delete` でゴミ箱へ、`Ctrl+X/V` でファイル切り取り移動。ターミナル・リモートデスクトップ・ゲームは自動バイパス。
2. **本格的な Windows 風 `Alt + Tab` ウィンドウ切替**：MRU（最近使用順）の中央グリッド表示で、同じアプリの複数ウィンドウも直感的に切り替え。
3. **120Hz ゼロフラッシュ注釈スクリーンショット（`Ctrl + Alt + A` / `Win + Shift + S`）**：矢印・枠線・モザイク・文字入れ・画面ピン留め対応。`Ctrl+V` でチャットアプリにも**デスクトップ／Finder フォルダへ直接 `.png` 貼り付け**も可能。
4. **Finder 右クリックで Excel（`.xlsx`）/ Word（`.docx`）を新規作成**：Office 未インストールでも標準ファイルを即生成（iCloud / OneDrive 対応）。
5. **安定した入力ソース切替（`Ctrl + Shift`）** ＆ **オフライン対応クリップボード履歴（`Alt + V`、初期設定オフでメモリ消費ゼロ、パスワード自動除外）**。
6. **軽量・安全・買い切り**：Apple Developer ID（`Xiaolu Liu / P7287ZBMR8`）二重公証済み、バックグラウンドメモリ約 50 MB、完全オフライン動作。**$4.99 USD** の一回買い切り（サブスクなし、Mac 買い替え時の無料移行対応）。

![4 Solutions Compared](./comparison.jpg)

## 🔒 セキュリティと SHA-256 検証（`v4.2`）

- **インストーラー**: `ShunShouJian-v4.2.dmg`（`3,658,782` バイト / `3.49 MB`）
- **SHA-256**: `df4ad1232e1976809d00a48b7c43a29b2f371f9da45d60767bbd773337dc25ac`

```bash
shasum -a 256 ShunShouJian-v4.2.dmg
spctl --assess --type open --context context:primary-signature --verbose ShunShouJian-v4.2.dmg
```

## 💬 サポート（24時間以内に返信）

- 🌐 公式サイト: https://shunshoujian.top
- 🐛 不具合報告・要望: [GitHub Issues](../../issues)
- ✉️ サポートメール: `mluuliu14@gmail.com`
