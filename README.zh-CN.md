# RootSeeker (`xialuyu5-oss`)

[English](README.md) | **简体中文** | [日本語](README.ja.md)

好奇的探索者 · 专注纯 Rust 系统工程、媒体工具、AI 隐私指南与多语言交互式科普/手册项目。

> **协作说明**：这些开源项目由维护者设定目标、审核结果并决定最终发布内容，过程中与 ChatGPT、Grok Build、Devin 和 Antigravity 协同开发；均为独立开源项目，非 OpenAI、xAI、Cognition 或 Google 官方产品。

---

## 主打界面预览 — [`telepulse-oss`](https://github.com/xialuyu5-oss/telepulse-oss)

<p align="center">
  <a href="https://github.com/xialuyu5-oss/telepulse-oss">
    <img src="https://raw.githubusercontent.com/xialuyu5-oss/telepulse-oss/main/docs/screenshots/01-workbench.png?v=2" alt="TelePulse OSS 工作台与 1080P 多线程解析下载界面" />
  </a>
  <br />
  <sub><b>TelePulse OSS</b> — Obsidian Studio 深色桌面工作台（Rust + Tauri v2 + React）：MTProto 与多平台 1080P 解析下载、环回 HTTP 206 边下边播及每日 2 视频本地加密配额。</sub>
</p>

## 全部公开仓库总览（共 8 个）

由于 GitHub 主页默认 Pinned 区域最多只能展示 6 个卡片，这里直接将 `xialuyu5-oss` 下的全部 8 个公开仓库置顶展示在主页最外层，方便一键访问。

### 系统底座、音视频与 GPU 工具

| 仓库 | 技术栈 | 核心定位 | 链接 |
| --- | --- | --- | --- |
| **[`telepulse-oss`](https://github.com/xialuyu5-oss/telepulse-oss)** | Rust · Tauri v2 · React | 纯 Rust MTProto + 多平台 1080P 视频解析/下载与环回 HTTP 206 流播放客户端，内置每日 2 个不同视频的本地加密配额保险箱。 | [进入仓库](https://github.com/xialuyu5-oss/telepulse-oss) · MIT |
| **[`chronobridge`](https://github.com/xialuyu5-oss/chronobridge)** | Rust · C/C++ | 面向 C/C++ 项目的 9-crate Safe-Rust 零拷贝渐进迁移方案，包含权限隔离 `libloading` 差分模糊测试与 Miri strict-provenance FFI 门禁。 | [进入仓库](https://github.com/xialuyu5-oss/chronobridge) |
| **[`clipnest`](https://github.com/xialuyu5-oss/clipnest)** | Python · Web · Android | 支持自部署 Web 与 Android 本地运行的跨平台视频下载器（含轻量微信端预览）。 | [进入仓库](https://github.com/xialuyu5-oss/clipnest) · MIT |
| **[`colab-gpu-guardian`](https://github.com/xialuyu5-oss/colab-gpu-guardian)** | Python · GPU | 可配置 Colab GPU 抢占守护脚本、双心跳保活、防烧卡花费守卫及 Qwen4-35B-A3B vLLM / 双 3090 选型指南。 | [进入仓库](https://github.com/xialuyu5-oss/colab-gpu-guardian) · MIT |

### AI 隐私安全、科学展览与交互手册

| 仓库 | 技术栈 | 核心定位 | 链接 |
| --- | --- | --- | --- |
| **[`ai-privacy-switches`](https://github.com/xialuyu5-oss/ai-privacy-switches)** | HTML · 中/英/日三语 | 3 秒速查 AI Agent、IDE 与网页对话隐私/记忆/防训练开关全手册，覆盖 26 个产品家族、68 款工具（含 23 张真实截图与 PPT/Excel/TOML）。 | [进入仓库](https://github.com/xialuyu5-oss/ai-privacy-switches) · [在线访问](https://xialuyu5-oss.github.io/ai-privacy-switches/) · MIT |
| **[`zhixu-ai-museum`](https://github.com/xialuyu5-oss/zhixu-ai-museum)** | HTML · 8 种语言 | 知序 AI 科学馆（ZhiXu AI Science Museum）：6 幕交互式展览，探索 AI 底层机制、能力边界与人类判断力。 | [进入仓库](https://github.com/xialuyu5-oss/zhixu-ai-museum) · [在线访问](https://xialuyu5-oss.github.io/zhixu-ai-museum/) |
| **[`soma-anatomy-health`](https://github.com/xialuyu5-oss/soma-anatomy-health)** | HTML · WebGL / Three.js | SOMA 3D 人体解剖与健康交互探索器，涵盖 2,914 个解剖结构、肌群联动训练及 A/B 体态成分对比。 | [进入仓库](https://github.com/xialuyu5-oss/soma-anatomy-health) |
| **[`dual-quotient-manual`](https://github.com/xialuyu5-oss/dual-quotient-manual)** | TypeScript · Next.js | 双商训练手册：18 章交互指南、24 题自测评估与每日训练工坊，支持 9 种语言。 | [进入仓库](https://github.com/xialuyu5-oss/dual-quotient-manual) |
