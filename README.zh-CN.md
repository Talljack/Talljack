<h1 align="center">Talljack</h1>

<p align="center">
  <a href="./README.md">English</a> · <strong>简体中文</strong>
</p>

<p align="center">
  <strong>独立开发者，专注于本地优先的 Apple 原生应用、AI 开发工具与独立创作者平台。</strong>
</p>

<p align="center">
  把日常高频痛点做成克制、顺手的好产品——从零云端明文的 AI 密钥保险库、原生 iOS/macOS 工具，<br />
  到沉浸式 AI 英语练习平台、独立开发者简历社区与开源工具箱。
</p>

<p align="center">
  <a href="https://www.talljack.me">个人官网</a> ·
  <a href="https://www.talljack.me/apps">全部应用</a> ·
  <a href="https://www.talljack.me/keybox">KeyBox</a> ·
  <a href="https://echo-type.app">EchoType</a> ·
  <a href="https://indiehackers.cv">IndieHackers.cv</a> ·
  <a href="https://x.com/Talljackcv">关注 X</a>
</p>

---

## 核心产品

### [KeyBox 密钥盒](https://www.talljack.me/keybox) — 零云端明文的本地保险库与 AI Agent 密钥代理

面向 macOS & iOS 与 AI 时代打造的纯本地 AES-256-GCM 加密保险库。一库统管网站密码、Passkeys、RFC 6238 两步验证码（2FA）、Apple Wallet 质感银行卡与 60+ 开发者 API Key——支持 `brew install --cask talljack/tap/keybox` 一行安装、`⌥K → ↩` 自动填入 T3 Code / Cursor / 浏览器，以及 `kb setup` 一键接入 AI Agent 零明文 MCP。

[**下载 macOS 安装包 (Apple 公证 DMG) ↓**](https://www.talljack.me/downloads/keybox/KeyBox-0.5.2-macOS.dmg) &nbsp;·&nbsp; [**iOS App Store →**](https://apps.apple.com/app/id6846464778) &nbsp;·&nbsp; [**GitHub / MCP 技能 →**](https://github.com/Talljack/keybox-mcp) &nbsp;·&nbsp; [**了解更多 →**](https://www.talljack.me/keybox)

`Swift 6` `SwiftUI` `CryptoKit` `macOS 14+` `iOS 17+` `MCP / CLI` `零云端明文`

### [EchoType](https://github.com/Talljack/echo-type) [![Stars](https://img.shields.io/github/stars/Talljack/echo-type?style=flat-square&label=stars)](https://github.com/Talljack/echo-type/stargazers) — 用真实内容学透英语

集听、说、读、写于一体的 AI 英语练习工作台。导入任意文章、YouTube 视频、音频或文档，即可生成沉浸式精听、跟读、发音反馈、CEFR 评估与间隔复习闭环。

[**打开 Web 版 →**](https://echo-type.app) &nbsp;·&nbsp; [**下载桌面端 →**](https://github.com/Talljack/echo-type/releases)

`Next.js 16` `React 19` `TypeScript` `Tauri 2` `Vercel AI SDK` `Supabase`

### [IndieHackers.cv](https://indiehackers.cv) — 独立开发者的工作量证明与真实 MRR 社区

面向独立开发者的 Bento 风格个人主页平台，支持 Stripe 真实收入验证徽章、项目发版时间线、可盈利 Micro-SaaS 实战拆解与独立开发工具箱。

[**访问 IndieHackers.cv →**](https://indiehackers.cv) &nbsp;·&nbsp; [**项目介绍 →**](https://www.talljack.me/indiehackers)

`Next.js` `Supabase` `Stripe` `Tailwind CSS` `Vercel`

---

## Apple 原生应用矩阵

| 应用 | 平台 | 一句话介绍 | 链接 |
| --- | --- | --- | --- |
| [**拾票 Pino**](https://www.talljack.me/pino) | iOS | 截图与票据自动识别记账，本地优先零广告 | [介绍页](https://www.talljack.me/pino) · [App Store](https://apps.apple.com/app/id6840207236) |
| [**日迹 DayMark**](https://www.talljack.me/daymark) | iOS | 自动生活时间线、足迹地图与 Apple 健康串联 | [介绍页](https://www.talljack.me/daymark) · [App Store](https://apps.apple.com/app/id6840523622) |
| [**毛豆漫行 RoveDrive**](https://www.talljack.me/rove) | iOS | 特斯拉暗黑座舱伴侣与自驾风景轨迹记录 | [介绍页](https://www.talljack.me/rove) · [App Store](https://apps.apple.com/app/id6812572524) |
| [**回声英语 EchoWeave**](https://www.talljack.me/echo-learn) | iOS | 沉浸式英语影子跟读、逐句精听与间隔复习 | [介绍页](https://www.talljack.me/echo-learn) · [App Store](https://apps.apple.com/app/id6840533594) |
| [**有续 Continuo**](https://www.talljack.me/youji) | iOS | 极简习惯与日常节奏追踪，28 天可视化热力图 | [介绍页](https://www.talljack.me/youji) · [App Store](https://apps.apple.com/app/id6785554921) |
| [**Menu Hub**](https://github.com/Talljack/menu-hub) | macOS | 键盘优先的原生 macOS 菜单栏管理器，支持 10 种语言 | [介绍页](https://www.talljack.me/menu-hub) · [下载](https://github.com/Talljack/menu-hub/releases/latest) |

---

## 开源工具箱

| 项目 | 解决什么问题 | 热度 |
| --- | --- | --- |
| [keybox-mcp](https://github.com/Talljack/keybox-mcp) | KeyBox 零明文 AI Agent MCP 分发仓库、通用 `keybox-secrets` 技能（支持 `npx skills add`）与 `.kbvault` 独立解密脚本 | [![Stars](https://img.shields.io/github/stars/Talljack/keybox-mcp?style=flat-square&label=stars)](https://github.com/Talljack/keybox-mcp/stargazers) |
| [homebrew-tap](https://github.com/Talljack/homebrew-tap) | Talljack 官方 Homebrew 软件源（`brew install --cask talljack/tap/keybox` 一行安装公证应用与 `kb` CLI） | [![Stars](https://img.shields.io/github/stars/Talljack/homebrew-tap?style=flat-square&label=stars)](https://github.com/Talljack/homebrew-tap/stargazers) |
| [shipzero](https://github.com/Talljack/shipzero) | 基于 Next.js 16、AI SDK 7、Supabase RLS、Stripe + Creem 与 Agent Skills 的开源 AI SaaS 建站模板 | [![Stars](https://img.shields.io/github/stars/Talljack/shipzero?style=flat-square&label=stars)](https://github.com/Talljack/shipzero/stargazers) |
| [skills](https://github.com/Talljack/skills) | 适用于 Codex、Claude Code、OpenCode、Gemini CLI 与 Hermes Agent 的可复用 Agent Skills | [![Stars](https://img.shields.io/github/stars/Talljack/skills?style=flat-square&label=stars)](https://github.com/Talljack/skills/stargazers) |
| [skill-market](https://github.com/Talljack/skill-market) | 可自托管的个人 AI Agent Skills 技能市场，内置 22 个实战技能与一键安装命令（[在线体验](https://skills.indiehackers.cv)） | [![Stars](https://img.shields.io/github/stars/Talljack/skill-market?style=flat-square&label=stars)](https://github.com/Talljack/skill-market/stargazers) |
| [ios-qa-agent](https://github.com/Talljack/ios-qa-agent) | 本地优先的 iOS Simulator AI QA 自动化验收 Agent | [![Stars](https://img.shields.io/github/stars/Talljack/ios-qa-agent?style=flat-square&label=stars)](https://github.com/Talljack/ios-qa-agent/stargazers) |
| [menu-hub](https://github.com/Talljack/menu-hub) | 无需录屏权限的原生 Swift 6 macOS 菜单栏管理器 | [![Stars](https://img.shields.io/github/stars/Talljack/menu-hub?style=flat-square&label=stars)](https://github.com/Talljack/menu-hub/stargazers) |
| [vscode-auto-space](https://github.com/Talljack/vscode-auto-space) | 在 VS Code 中自动为中英文之间添加舒适空格 | [![Installs](https://img.shields.io/visual-studio-marketplace/i/talljack.vscode-auto-space?style=flat-square&label=installs)](https://marketplace.visualstudio.com/items?itemName=talljack.vscode-auto-space) |
| [unplugin-remove](https://github.com/Talljack/unplugin-remove) | 构建时自动移除 `console`、`debugger` 等调试代码 | [![npm downloads](https://img.shields.io/npm/dm/unplugin-remove?style=flat-square&label=downloads)](https://www.npmjs.com/package/unplugin-remove) |
| [content-manager-mcp](https://github.com/Talljack/content-manager-mcp) | 通过 MCP 协议管理 Markdown、生成文档与检索笔记 | [![Stars](https://img.shields.io/github/stars/Talljack/content-manager-mcp?style=flat-square&label=stars)](https://github.com/Talljack/content-manager-mcp/stargazers) |

<details>
<summary><strong>更多历史作品</strong></summary>
<br />

- [echo-type-wordbook-extension](https://github.com/Talljack/echo-type-wordbook-extension) — 划词收集网页生词到 EchoType AI 生词本的浏览器扩展
- [vue3-hotKey](https://github.com/Talljack/vue3-hotKey) — 类型安全的 Vue 3 快捷键组合库
- [daily-code-stats](https://github.com/Talljack/daily-code-stats) — 轻量级 GitHub Action 每日代码统计
- [github-trending-email](https://github.com/Talljack/github-trending-email) — 每日 GitHub Trending 邮件速递
- [remote-jobs](https://github.com/Talljack/remote-jobs) — 每日更新的远程工作机会聚合平台
- [monaco-editor-component](https://github.com/Talljack/monaco-editor-component) — 面向 React 与 Vue 的 Monaco Editor / DiffEditor 封装
- [Cooponent](https://github.com/Talljack/Cooponent) — iOS 与 macOS 可复用 SwiftUI 组件库

</details>

## 我的开发理念

- **产品优先**：从真实高频痛点出发，快速交付最小可用闭环，在自己每天重度使用中持续打磨。
- **本地与隐私优先**：凡是能在端侧完成加密与处理的，绝不上传明文到云端。
- **原生体验至上**：Apple 平台坚持 Swift 6 / SwiftUI / AppKit 原生体验，跨端桌面首选轻量 Tauri。
- **持续沉淀与开源**：把通用工作流、Skills 与基础组件开源共享。

## 技术栈

`Swift 6` · `SwiftUI` · `TypeScript` · `React` · `Next.js` · `Node.js` · `Rust` · `Tauri` · `Python` · `MCP`

---

<p align="center">
  <strong>对独立开发、Apple 原生应用或 AI Agent 工具感兴趣？</strong><br />
  <a href="https://www.talljack.me/apps">浏览全部应用 →</a> &nbsp;·&nbsp; <a href="https://www.talljack.me/about">交流与联系 →</a>
</p>
