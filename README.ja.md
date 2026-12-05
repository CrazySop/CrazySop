# RootSeeker (`xialuyu5-oss`)

[English](README.md) | [简体中文](README.zh-CN.md) | **日本語**

Curious explorer · Rust システム基盤、メディアツール、AI プライバシーガイド、多言語インタラクティブ教材を開発・公開しています。

> **共同制作について**：本プロフィール上の各プロジェクトは、メンテナーが目的設定・レビュー・リリース判断を行い、ChatGPT、Grok Build、Devin、Antigravity と協働して構築した独立したオープンソースプロジェクトです（OpenAI・xAI・Cognition・Google の公式製品ではありません）。

---

## 注目の UI プレビュー — [`telepulse-oss`](https://github.com/xialuyu5-oss/telepulse-oss)

<p align="center">
  <a href="https://github.com/xialuyu5-oss/telepulse-oss">
    <img src="https://raw.githubusercontent.com/xialuyu5-oss/telepulse-oss/main/docs/screenshots/01-workbench.png?v=2" alt="TelePulse OSS Obsidian Studio ワークベンチ ＆ 1080p インスペクター" />
  </a>
  <br />
  <sub><b>TelePulse OSS</b> — Obsidian Studio ダークデスクトップ UI（Rust + Tauri v2 + React）：MTProto ＆ 1080p 動画ダウンローダー、ループバック HTTP 206 ストリーミング、1日2本のローカル暗号化枠。</sub>
</p>

## 公開リポジトリ一覧（全 8 件）

GitHub プロフィールの Pinned 表示は最大 6 件までのため、`xialuyu5-oss` 配下の全 8 公開リポジトリをプロフィール最上層に直接まとめています。

### システム・メディア・GPU ツール

| リポジトリ | 技術スタック | 概要 | リンク |
| --- | --- | --- | --- |
| **[`telepulse-oss`](https://github.com/xialuyu5-oss/telepulse-oss)** | Rust · Tauri v2 · React | 純 Rust MTProto ＆ マルチプラットフォーム 1080p 動画ダウンローダー / ループバック HTTP 206 ストリーマー（1 日 2 本までの暗号化日次制限付き）。 | [Repository](https://github.com/xialuyu5-oss/telepulse-oss) · MIT |
| **[`chronobridge`](https://github.com/xialuyu5-oss/chronobridge)** | Rust · C/C++ | 既存の C/C++ 基盤を 9 クレート構成の Safe-Rust ゼロコピー転送へ段階移行するアーキテクチャ（権限分離 `libloading` 差分ファジング＆Miri strict-provenance FFI ゲート付き）。 | [Repository](https://github.com/xialuyu5-oss/chronobridge) |
| **[`clipnest`](https://github.com/xialuyu5-oss/clipnest)** | Python · Web · Android | セルフホスト Web および Android ローカル実行対応の動画ダウンローダー（軽量 WeChat プレビュー含む）。 | [Repository](https://github.com/xialuyu5-oss/clipnest) · MIT |
| **[`colab-gpu-guardian`](https://github.com/xialuyu5-oss/colab-gpu-guardian)** | Python · GPU | 設定可能な Colab GPU 確保・二重ハートビート維持・課金暴走防止ガード、および Qwen4-35B-A3B vLLM / 2×3090 選定ガイド。 | [Repository](https://github.com/xialuyu5-oss/colab-gpu-guardian) · MIT |

### AI プライバシー・サイエンス展示・インタラクティブ教材

| リポジトリ | 技術スタック | 概要 | リンク |
| --- | --- | --- | --- |
| **[`ai-privacy-switches`](https://github.com/xialuyu5-oss/ai-privacy-switches)** | HTML · 日/英/中 | 3 秒で確認できる AI Agent・IDE・Web チャットのプライバシー／メモリ／学習拒否スイッチ完全ガイド（26 ファミリー・68 ツール、実 UI スクショ 23 点＆Excel/PPT/TOML 同梱）。 | [Repository](https://github.com/xialuyu5-oss/ai-privacy-switches) · [Live Site](https://xialuyu5-oss.github.io/ai-privacy-switches/) · MIT |
| **[`zhixu-ai-museum`](https://github.com/xialuyu5-oss/zhixu-ai-museum)** | HTML · 8 言語 | ZhiXu AI Science Museum：AI の仕組み・能力境界・人間の判断力を探求する 6 幕構成のインタラクティブ展示（8 言語対応）。 | [Repository](https://github.com/xialuyu5-oss/zhixu-ai-museum) · [Live Site](https://xialuyu5-oss.github.io/zhixu-ai-museum/) |
| **[`soma-anatomy-health`](https://github.com/xialuyu5-oss/soma-anatomy-health)** | HTML · WebGL / Three.js | 2,914 の解剖構造、筋群連動トレーニング、A/B 体組成比較を備えた SOMA 3D 人体解剖・ヘルスエクスプローラー。 | [Repository](https://github.com/xialuyu5-oss/soma-anatomy-health) |
| **[`dual-quotient-manual`](https://github.com/xialuyu5-oss/dual-quotient-manual)** | TypeScript · Next.js | Dual Quotient Training Manual：全 18 章ハンドブック、24 問セルフチェック、9 言語対応のデイリー実践ワークショップ。 | [Repository](https://github.com/xialuyu5-oss/dual-quotient-manual) |
