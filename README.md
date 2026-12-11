<p align="center">
  <img src="assets/logo.png" width="104" alt="拨叶笔记 Boyenote">
</p>

<h1 align="center">拨叶笔记 Boyenote</h1>

<p align="center">
  数据完全属于你的 <b>AI 笔记</b> —— 本地优先 · 多网盘冗余 · AI 原生
</p>

<p align="center">
  <i>An AI‑native, local‑first note app that keeps your data in open Markdown, on your own devices.</i>
</p>

<p align="center">
  <img alt="beta" src="https://img.shields.io/badge/status-beta%20%E5%86%85%E6%B5%8B-2f7cf0">
  <img alt="platform" src="https://img.shields.io/badge/platform-Android%20%7C%20macOS%20%7C%20Windows-8a94a6">
  <img alt="data" src="https://img.shields.io/badge/data-open%20Markdown-18a56b">
  <img alt="local" src="https://img.shields.io/badge/local-first%20%E7%A6%BB%E7%BA%BF%E5%8F%AF%E7%94%A8-7c5cff">
</p>

<p align="center">
  <a href="https://www.boyenote.com">官网</a> &nbsp;·&nbsp;
  <a href="https://www.boyenote.com/download.html">下载</a> &nbsp;·&nbsp;
  <a href="docs/getting-started.md">快速开始</a> &nbsp;·&nbsp;
  <a href="docs/faq.md">常见问题</a> &nbsp;·&nbsp;
  <a href="CHANGELOG.md">更新日志</a> &nbsp;·&nbsp;
  <a href="https://github.com/Smilecat1202/boyenote/issues/new/choose">提交 Issue</a>
</p>

---

<p align="center">
  <img src="assets/screenshots/desktop-inbox.jpg" alt="拨叶笔记桌面端速记与 AI 识别" width="920">
</p>

纯 Markdown、本地优先，多网盘冗余同步、不丢东西；AI 助手「小叶」帮你整理标签、摘要与分类，但**所有改动都经你确认——它永远不替你乱动**。

不做锁在云端的黑盒，也不做需要反复折腾的极客玩具。拨叶在「好用」和「自主」之间，把两头都占住。

## ✨ 核心特性

### 01 · 好用的本地笔记
- **所见即所得编辑器**：基于 CodeMirror，字节级保真，不擅自改动你的文字。
- **多种视图组织知识**：文件夹、速记、标签、回顾、知识图谱随心切换。
- **关键词 + 语义混合检索**：毫秒级定位，本地向量补充召回，PDF 正文也搜得到。
- **拍照取字 / 图片理解**：拍纸质文档、白板自动提取文字，还能就图片提问、让 AI 配文。
- **录音转写**：离线语音模型按需下载，录音转文字后自动校正，中英文混读也能处理。
- **离线可用**：本地运行，飞机上、断网时照样写。

<p align="center">
  <img src="assets/screenshots/desktop-dictate.jpg" alt="语音听写" width="780">
</p>

### 02 · 多网盘冗余
- **WebDAV、S3、Git 同时配置**，一份内容多处副本，这才叫冗余。
- **不锁定任何厂商**：坚果云、InfiniCloud、NAS、Nextcloud、OSS、MinIO、GitHub / Gitee 都支持。
- **断点续传、限流退避、弱网熔断**，大文件、差网络也能同步完。
- **删除安全闸、冲突双版本**，误删和多端编辑都不丢一个字。
- 同步走**你自己的网盘**，官方不经手、不中转，零订阅费。

<p align="center">
  <img src="assets/screenshots/graph-star.png" alt="知识图谱" width="640">
</p>

### 03 · AI 助手「小叶」
- **智能标题、标签、摘要、分类**，划词即可处理，记录完自动归位。
- **对话问答、就这篇 / 这张图提问**，回答可追溯，不做无凭无据的结论。
- **所有改动都经你确认**：AI 提议、你审批，从不静默写库。
- **云端 Key 或本地模型自由选**，内容不外传，费用你自己定。
- 拍照取字、录音转写后的**自动校正**，让记录更干净。

## 🖼️ 界面一览

<p align="center">
  <img src="assets/screenshots/desktop-review.png" alt="桌面端回顾：往年今日与久违重逢" width="900">
  <br><em>桌面端回顾：往年今日、久违重逢，洗一批旧笔记与过去重逢</em>
</p>

<p align="center">
  <img src="assets/screenshots/mobile-quick.jpg" alt="移动端速记" width="300">
  <br><em>移动端速记：图文、语音随手捕捉，多端同步</em>
</p>

## ⬇️ 下载

应用**免费**，核心功能永久免费、无需注册。安装包通过 [Gitee Releases](https://gitee.com/guozhiyu/boyenote/releases) 与[官网下载页](https://www.boyenote.com/download.html)发布，点进去按平台下载最新版即可。

| 平台 | 状态 | 安装包 |
| --- | --- | --- |
| Android | ✅ 内测中 | `.apk`（Android 8+） |
| macOS | ✅ 内测中 | `.dmg`（Apple 芯片 / Intel） |
| Windows | ✅ 内测中 | `.exe`（x64） |
| iOS / Linux | 📋 已规划 | — |

> 安装包均带正式签名，下载后请核对校验和；Android 首次安装需允许「安装未知来源应用」。

## 🔒 隐私承诺

- **数据是本地文件**：所有笔记以纯 Markdown 存在你自己的设备，不进官方服务器、不依赖云端账号。
- **AI 用你自己的资源**：可自带云端 API Key，或用本地模型离线推理；官方不收集你的笔记内容，Key 只保存在本机安全存储。
- **AI 不静默写库**：每条改动都遵循「提议 → 确认」，由你同意后才执行，全程可留痕、可撤销。
- **开放格式，随时迁移**：坚持开放数据格式、不做私有锁定，任何时候都能完整导出，用别的编辑器打开。

## 📮 反馈与社区

遇到 Bug 或想提功能建议，欢迎进内测群反馈，也可以 [提交 Issue](https://github.com/Smilecat1202/boyenote/issues/new/choose)。

<p align="center">
  <img src="assets/wechat-group.png" width="240" alt="拨叶笔记内测群">
  &nbsp;&nbsp;
  <img src="assets/wechat-personal.png" width="240" alt="个人微信">
</p>

<p align="center">扫码加群；群码过期或满员，可加个人微信，备注「拨叶」拉你进群。</p>

## 📄 版权说明

拨叶**核心程序闭源，保留所有权利（All Rights Reserved）**；笔记采用**开放的纯 Markdown 格式**，数据完全归用户所有。本仓库仅用于产品介绍、文档、资源分发与问题反馈，不包含应用源代码。

**发行方**：大同市平城区水泊寺街道壹科技术服务部（个体工商户），经营者 郭志宇
**统一社会信用代码**：92140213MAKFKJAW3G
