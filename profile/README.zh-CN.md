<div align="center">

# Vibe Island

**为你的 AI 编程助手而生的灵动岛** —— macOS 原生，就在 MacBook 刘海区。

[English](https://github.com/vibeislandapp/.github/blob/main/profile/README.md) · **中文** · [日本語](https://github.com/vibeislandapp/.github/blob/main/profile/README.ja.md) · [한국어](https://github.com/vibeislandapp/.github/blob/main/profile/README.ko.md)

[官网](https://vibeisland.app) · [安装](https://vibeisland.app/#download) · [Discord](https://discord.gg/2GmjPVtc3d) · [反馈 Bug](https://github.com/vibeislandapp/vibe-island/issues/new?template=bug_report.yml)

</div>

---

## Vibe Island 是什么

Vibe Island 把 MacBook 的刘海变成一个 AI 编程助手的控制中心。实时监控 Claude Code、Codex、Cursor、Gemini CLI、Antigravity、OpenCode、Grok Build 等 31 个 AI 编程 Agent —— 批准权限、回答问题、一键跳回精确的终端会话，整个流程不离开当前工作。

- **零配置** —— 首次启动自动为所有检测到的 CLI 配置 hooks
- **精确跳转** —— 点一下直接跳到 iTerm2、Ghostty、Warp、Terminal.app、VS Code、Cursor 等终端/IDE 的精确 tab 与分屏
- **本地优先** —— Agent 通过本机 Unix socket 与刘海通信；你和 Agent 的对话与代码都留在 Mac 上，无需账号
- **原生 Swift** —— 内存占用不到 100MB，空闲时 CPU 近乎零，支持 Apple 芯片与 Intel

## 快速开始

```sh
brew install --cask vibe-island
```

或直接从 [vibeisland.app](https://vibeisland.app) 下载，也可以在 [Mac App Store](https://apps.apple.com/us/app/id6818366218) 获取。

## 相关仓库

| | |
|---|---|
| [`vibe-island`](https://github.com/vibeislandapp/vibe-island) | Bug 反馈、功能建议、社区讨论 |
| [`vibe-island-updates`](https://github.com/edwluo/vibe-island-updates) | 发布渠道（appcast.xml + DMG） |

## 支持的 AI 编程 Agent（31 个）

Claude Code · Codex · ZCode · Gemini CLI · Antigravity · Cursor · Trae · OpenCode · MiMoCode · Droid · Devin · Qoder · QoderWork · Qwen · QwenWork · Grok Build · Kimi Code · Kimi · DeepSeek (CodeWhale) · DeepSeek Harness · Mistral Vibe · Copilot · CodeBuddy · WorkBuddy · 豆包工作（Beta）· Kiro · Hermes · Amp · Pi Agent · Oh My Pi · Gajae Code

Mac App Store 版不支持豆包工作。

## 支持的终端、IDE 与 Agent 应用

iTerm2 · Ghostty · Warp · Terminal.app · WezTerm · Kitty · Otty · tmux · Zellij · cmux · VS Code · Cursor · Antigravity · Zed · Codex 与 Claude 桌面版 · T3 Code · Orca · Conductor · 等等

---

<div align="center">
由 <a href="https://github.com/edwluo">Edward Luo</a> 打造
</div>
