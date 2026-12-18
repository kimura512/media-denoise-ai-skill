# Media Denoise AI Skill

ローカル環境（Windows / macOS / Linux）で、音声ファイルや動画ファイルの背景ノイズ（エアコン・空調・ファン・マイクのサーッという音など）を AI モデル **DeepFilterNet**（DeepFilterNet3）で自動除去するための Agent Skill です。

- **音声ファイルを入力** → ノイズ除去済みの**音声ファイル**を出力（`<元ファイル名>_denoised.<拡張子>`）
- **動画ファイルを入力** → 映像は無劣化コピーのまま、音声だけノイズ除去した**動画ファイル**を出力（`<元ファイル名>_denoised.<拡張子>`）
- Python や PyTorch の環境構築は不要（公式のプリビルド `deep-filter` バイナリを自動取得して CPU のみで高速動作）

## サンプル音声（Before / After 聴き比べ）

環境音ノイズ入りの日本語音声に DeepFilterNet3 をかけた約 16 秒の聴き比べサンプルです。

- [samples/before_after_demo_ja.mp3](samples/before_after_demo_ja.mp3)（Before → After）

## 前提条件

- `ffmpeg` がインストールされていること（未導入の場合でも、エージェントが案内または導入できます）
  - **macOS**: `brew install ffmpeg`
  - **Windows**: `winget install Gyan.FFmpeg`

## 使い方（Claude / ChatGPT / Gemini 対応）

このリポジトリは Agent Skills 形式（`skills/media-denoise-ai/SKILL.md`）を採用しているため、お使いの AI ツールに合わせて導入できます。

### 1. Claude（Claude Code / Claude Desktop）

- **Claude Code**: `skills/media-denoise-ai` フォルダを `~/.claude/skills/media-denoise-ai`（またはプロジェクト内の `.claude/skills/media-denoise-ai`）に配置します。
- **Claude Desktop**: Skills 設定から `skills/media-denoise-ai/SKILL.md` を追加します。

### 2. ChatGPT（Codex CLI など）

- **Codex CLI**: `skills/media-denoise-ai` フォルダを `~/.agents/skills/media-denoise-ai`（またはプロジェクト内の `.agents/skills/media-denoise-ai`）に配置します。

### 3. Gemini（Gemini CLI / Gemini App）

- **Gemini CLI**: `skills/media-denoise-ai` フォルダを `~/.gemini/skills/media-denoise-ai`（またはプロジェクト内の `.gemini/skills/media-denoise-ai`）に配置します。
- **Gemini App**: スキル管理画面から `SKILL.md` を登録するか、リポジトリ URL を渡して利用します。

### 共通（スキル登録なしで今すぐ使う方法）

どの AI エージェントでも、チャットに以下のように伝えるだけで実行できます。

> https://github.com/kimura512/media-denoise-ai-skill の `skills/media-denoise-ai/SKILL.md` に従って、`sample.mp4` のノイズを除去して。

## 注意事項

- DeepFilterNet は人の話し声に特化したモデルのため、BGM や音楽が入っているファイルに使うと音楽部分も消えてしまいます。トーク・セミナー・インタビュー・会議録音などの話し声中心の素材におすすめです。
- 元のファイルは上書きせず、同じフォルダに `_denoised` を付けた別ファイルとして保存します。

## ライセンス・クレジット

- 本リポジトリのドキュメントおよびスキル定義は **MIT License** です（`LICENSE` 参照）。
- Powered by [DeepFilterNet](https://github.com/Rikorose/DeepFilterNet) (MIT License)
- Inspired by [damionrashford/media-os](https://github.com/damionrashford/media-os) (`media-denoise-ai`, MIT License)
