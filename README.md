# ふそうのAI青色申告 27 — 公式MCP連携ガイド＆プロンプト集

[![Official Website](https://img.shields.io/badge/Official-Website-2f6fb0)](https://www.mobility.co.jp/kaikei/)
[![MCP Guide](https://img.shields.io/badge/MCP-Specification-0284c7)](https://www.mobility.co.jp/kaikei/mcp.html)
[![OS](https://img.shields.io/badge/OS-Windows%2011-0c2a4c)](https://www.mobility.co.jp/kaikei/download.html)

個人事業主・フリーランス向けの買い切り型Windows用青色申告・確定申告ソフト **「[ふそうのAI青色申告 27](https://www.mobility.co.jp/kaikei/)」** に標準搭載されている、**ローカルMCP（Model Context Protocol）サーバー**の公式連携ガイドおよび実践プロンプト集です。

> [!NOTE]
> 本リポジトリは商用ソフトウェア「ふそうのAI青色申告 27」のドキュメントおよびプロンプト集を公開するものです。アプリ本体のソースコードは非公開（プロプライエタリ）です。プログラム本体は[公式ダウンロードページ](https://www.mobility.co.jp/kaikei/download.html)から入手できます（ユーザー登録不要・30日間全機能無料お試し可）。

---

## 概要・特長

「ふそうのAI青色申告 27」は、外部のAIエージェント（Claude Desktop、Claude Code、Cursor、VS Code、Windsurf、Antigravity、Gemini CLI、GitHub Copilot CLI）と接続できる **ローカルMCPサーバー** をソフト本体に内蔵しています。

* **全76分野・約280操作にフル対応**：日々の仕訳入力・試算表の確認だけでなく、領収書PDFの証憑添付（電子帳簿保存法対応）、家事按分、固定資産管理、青色申告決算書・所得税確定申告書・消費税申告書の作成、e-Tax向けデータ（`.xtx`）の書き出しまでAIから直接実行できます。
* **JSONの手編集不要・ワンクリック登録**：ソフト内のメニュー「オプション ＞ AI連携セットアップ」がPC上のAIクライアントを自動検出し、設定ファイルを安全に更新します（Node.js や Python などの事前環境構築は不要です）。
* **ローカル実行・3段階の権限管理**：サーバーはWindows PC内でローカル実行（`stdio`）されるため、外部APIキーは不要です。「読取専用」「書込を許可」「破壊的操作を許可」の3段階で権限を制御でき、変更履歴にも操作者名が記録されます。

---

## MCPサーバー技術仕様

| 項目 | 仕様 |
|---|---|
| **製品名** | ふそうのAI青色申告 27（株式会社扶桑モビリティ） |
| **対応OS** | Windows 11 |
| **トランスポート** | ローカル `stdio`（改行区切り JSON-RPC 2.0） |
| **公開ツール設計** | 4メタツール抽象化型（`list_operations` / `describe_operation` / `resolve_codes` / `invoke_operation`） |
| **操作可能範囲** | 全76分野・約280操作（仕訳・帳簿・集計・証憑添付・家事按分・決算書・確定申告書・e-Tax出力 等） |
| **認証・セキュリティ** | 外部APIキー不要（ローカルPC完結）。パスワード保護された事業所データには連携用アクセスキー（環境変数 `FUSOKAIKEI_ACCESS_KEY`）で対応 |
| **対応AIクライアント** | Claude Desktop（通常版・Store版）/ Claude Code / Cursor / VS Code (Copilot) / Windsurf / Antigravity / Gemini CLI / GitHub Copilot CLI |
| **利用条件** | 30日間全機能無料試用可（登録不要）／ 製品版は買い切り（年会費0円） |

詳しくは [MCPサーバー連携 公式紹介ページ](https://www.mobility.co.jp/kaikei/mcp.html) および [セットアップマニュアル](https://www.mobility.co.jp/kaikei/manual/feature/ai-setup.html) をご覧ください。

---

## クイックスタート（3ステップ）

1. **ソフトをインストール**：[ダウンロードページ](https://www.mobility.co.jp/kaikei/download.html)からインストーラーを入手してインストールします（登録不要・30日間無料試用可）。
2. **AIクライアントを準備**：Claude Desktop や Claude Code、Cursor などのAIクライアントをインストールし、サインインを完了します。
3. **ワンクリックで連携登録**：本ソフトを起動し、メニュー「**オプション ＞ AI連携セットアップ**」から対象クライアントの **［登録］** をクリックして、AIクライアントを再起動します。

クライアント別の詳細な手順は [AIをセットアップする（公式マニュアル）](https://www.mobility.co.jp/kaikei/manual/feature/ai-setup.html) をご参照ください。

---

## 実践プロンプト集（`prompts/`）

そのままコピー＆ペーストして使える確定申告・経理業務用のプロンプト集です。

* [01. 日々の記帳・領収書PDF一括仕訳＆証憑添付](prompts/01_daily-bookkeeping-and-receipts.md)
* [02. 銀行・クレジットカード明細CSVの一括仕訳](prompts/02_csv-import-and-reconciliation.md)
* [03. 月次試算表・経費推移・消費税区分チェック](prompts/03_monthly-review-and-tax-check.md)
* [04. 決算整理（家事按分）・青色申告決算書・e-Tax出力](prompts/04_year-end-closing-and-etax.md)

---

## 参考リンク

* **製品公式サイト**：https://www.mobility.co.jp/kaikei/
* **MCP連携 紹介・仕様ページ**：https://www.mobility.co.jp/kaikei/mcp.html
* **30日間無料ダウンロード**：https://www.mobility.co.jp/kaikei/download.html
* **セットアップマニュアル**：https://www.mobility.co.jp/kaikei/manual/feature/ai-setup.html
* **パスワード保護データのAI操作手順**：https://www.mobility.co.jp/kaikei/manual/feature/password-protected-office.html
* **お役立ちコラム（MCP対応会計ソフト比較）**：https://www.mobility.co.jp/kaikei/column/003_ai-accounting-software-comparison.html

---

## English Summary

**Fuso AI Aoiro Shinkoku 27** (`ふそうのAI青色申告 27`) is a Windows 11 desktop accounting and Japanese blue-return tax filing software for sole proprietors and freelancers, developed by **Fuso Mobility Co., Ltd.**

It comes with a built-in local **MCP (Model Context Protocol) server** (`stdio`) that exposes ~280 operations across 76 categories via 4 meta-tools (`list_operations`, `describe_operation`, `resolve_codes`, `invoke_operation`)—covering everything from daily journal entries and PDF receipt attachments to financial statements and Japanese e-Tax (`.xtx`) export.

* **One-click setup**: Built-in "AI Integration Setup" automatically configures Claude Desktop, Claude Code, Cursor, VS Code (Copilot), Windsurf, Antigravity, Gemini CLI, and GitHub Copilot CLI.
* **Local & secure**: Runs locally on Windows 11 with 3-tier permission control (Read-only / Write / Dangerous operations) and no external API key required for the accounting server itself.
* **Note**: This repository provides documentation and prompt templates only. The application binary is proprietary software (30-day free trial available without registration at https://www.mobility.co.jp/kaikei/download.html).
