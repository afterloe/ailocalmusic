<div align="center">

# AI 本地音乐播放器

**本地曲库 · DeepSeek AI 推荐 · HarmonyOS & Windows / Linux**

把完整曲库交给 DeepSeek 生成推荐，音频永远留在本机。

</div>

## 截图

<img src="docs/screenshots/desktop-player.png" alt="桌面端播放页">

<p align="center"><sub>桌面端 · 播放页：声浪歌词、LRC 歌词滚动、无缝播放</sub></p>

| 桌面端 · AI 推荐 | HarmonyOS · 播放页 |
|:---:|:---:|
| <img src="docs/screenshots/desktop-recommend.png" width="460" alt="桌面端 AI 推荐"> | <img src="docs/screenshots/harmony-player.png" width="220" alt="HarmonyOS 播放页"> |

## 项目简介

一套面向个人用户的本地音乐播放器：扫描本地曲库、播放与歌词、歌单与听歌历史，并可选接入 DeepSeek，根据完整曲库生成带理由的推荐。项目提供两个独立客户端：

- **HarmonyOS 原生版**：ArkTS / ArkUI，支持服务卡片与小艺 A2A 智能体。
- **Windows / Linux 桌面版**：Tauri 2 + Rust + React，支持无缝播放、EQ、系统媒体键与托盘。

两套客户端共用同一套产品设计、数据模型与 AI 推荐逻辑，代码各自独立。

## 功能亮点

- **本地优先**：曲库、歌词、歌单、收藏和听歌历史全部保存在本机；音频文件不会被复制或上传。
- **AI 推荐**：将曲库文本发送给 DeepSeek（使用自己的 API Key），流式展示思考过程与推荐理由；网络异常或 10 秒无数据时自动回退本机推荐。
- **更懂你的曲库**：支持数量/主题/排除歌单的个性化推荐，也支持把外部大模型返回的 JSON 结果导入并匹配本地歌曲。
- **桌面端播放体验**：无缝切歌、Opus/WMA 支持、LRC 单曲/批量导入、歌词偏移、5 段实时 EQ、系统媒体键（SMTC）、系统托盘、关闭到托盘、自动更新。
- **鸿蒙端体验**：后台播放、声浪可视化、歌词、四套主题皮肤、人声增强/环绕声场、服务卡片、小艺 A2A 智能体。
- **无账号、无广告、无统计上报**。

## 仓库

| 仓库 | 平台 | 技术栈 | 说明 |
|---|---|---|---|
| **本仓库** | — | — | 项目总览、截图与发布入口 |
| [`ailocalmusic-harmony`](https://github.com/afterloe/ailocalmusic-harmony) | HarmonyOS NEXT | ArkTS · ArkUI · RDB | 鸿蒙原生客户端 |
| [`ailocalmusic-desktop`](https://github.com/afterloe/ailocalmusic-desktop) | Windows / Linux | Tauri 2 · Rust · React 19 · SQLite | 桌面客户端 |

> 主仓库通过 Git submodule 引用两个客户端，GitHub 文件列表中的 `harmony/`、`desktop/` 即子项目入口。

### 子项目

| 目录 | 说明 | 仓库 |
|---|---|---|
| `harmony/` | HarmonyOS 客户端 | [ailocalmusic-harmony](https://github.com/afterloe/ailocalmusic-harmony) |
| `desktop/` | 桌面客户端 | [ailocalmusic-desktop](https://github.com/afterloe/ailocalmusic-desktop) |

克隆主仓库时连同子模块一起拉取：

```bash
git clone --recursive https://github.com/afterloe/ailocalmusic.git
```

## 功能对比

| 能力 | HarmonyOS | 桌面端 |
|---|:---:|:---:|
| 本地曲库扫描 | ✅ | ✅ |
| 歌词（LRC 自动加载 / 导入 / 偏移） | ✅ | ✅ |
| 歌单、收藏、听歌历史 | ✅ | ✅ |
| AI 推荐（DeepSeek + 本机回退） | ✅ | ✅ |
| 个性化推荐 / 外部模型结果导入 | ✅ | ✅ |
| 音效 | 人声增强、环绕声场 | 5 段 EQ + 预设 |
| 声浪可视化 | ✅ | ✅ |
| 无缝播放 | — | ✅ |
| 服务卡片 / 小艺 A2A | ✅ | — |
| 系统媒体键 / 托盘 | — | ✅ |
| 自动更新 | 应用市场 | Tauri Updater |
| 平台 | HarmonyOS NEXT | Windows（优先）/ Linux |

## 数据与隐私

- 音频只在本地读取和播放，不会上传。
- 使用 AI 推荐时，仅发送曲库文本信息（歌名、歌手、专辑等）；不配置 Key 时仍可使用本机推荐。
- 桌面端 API Key 保存在系统密钥环；鸿蒙端保存在应用本地配置。
- 应用无账号体系，不做使用统计上报。

## 快速开始

本项目按客户端拆分为独立仓库，克隆后分别构建：

- **桌面端**：见 [`ailocalmusic-desktop`](https://github.com/afterloe/ailocalmusic-desktop)，需要 Node、Rust 与 WebView2。
- **HarmonyOS 端**：见 [`ailocalmusic-harmony`](https://github.com/afterloe/ailocalmusic-harmony)，使用 DevEco Studio 打开构建。

桌面端可在 GitHub Releases 获取便携版；鸿蒙端签名与上架材料见鸿蒙仓库的 `release/` 目录。

## 说明

- 个人自用项目，非商业发行；未附带开源许可证。
- 截图使用个人测试曲库，歌曲信息仅用于界面展示。
- AI 生成内容仅供参考，使用时请遵守对应模型服务商的条款。
