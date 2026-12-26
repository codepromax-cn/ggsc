# 好好学习卡片（Good Good Study Card）

中文 | **[English](README.md)**

<p align="center">
  <img src="docs/og.png" alt="好好学习卡片" width="720">
</p>

<p align="center">
  <strong>用间隔重复算法，高效记住任何内容。</strong><br>
  Android · iOS · HarmonyOS · Windows · macOS · Linux
</p>

---

**好好学习卡片**是一款跨平台背单词 / 背知识卡片应用，只为一件事而生：*把记忆做扎实*。创建 Markdown 卡片、添加图片、跨平台分享卡片组——离线优先，无需账号，数据默认留在你的设备上。

## 核心功能

- **间隔重复算法，完全透明** —— 简化 SM-2 算法为每张卡片安排最佳复习时机，每个评分按钮直接显示下次间隔。
- **四种学习模式** —— 牌组学习、全局待复习、收藏夹、单卡学习，外加「新 / 学习中 / 已掌握」看板，全局进度一目了然。
- **丰富的卡片内容** —— 问题与答案均支持 Markdown，每张卡片最多 8 张图片，9 种分类颜色快速区分主题。
- **跨平台分享** —— 导出 `.ggsdeck` / `.ggscard` 文件即可在安卓、iOS、鸿蒙、Windows、macOS 与 Linux 之间互导。无需账号，无需服务器。
- **桌面小组件** —— 主屏与锁屏小组件直接翻卡学习，无需打开应用。
- **学习统计** —— 连续学习天数、学习时长、正确率、每日活动时间线与各牌组表现。
- **离线优先 · 数据自留** —— 无需注册，数据默认只存在本机；回收站保留 30 天，误删随时可恢复。
- **三种提醒** —— 单卡定时提醒、每日学习提醒、定期备份提醒，学习节奏不断档。
- **平台专属能力** —— iOS：iCloud 同步、Siri 快捷指令；HarmonyOS：华为云备份、碰一碰分享。

## 下载

测试版发布于 [GitHub Releases](https://github.com/codepromax-cn/ggsc/releases)，部分平台同步提供 [Gitee 发行版](https://gitee.com/codepromax-cn/ggsc/releases) 镜像（国内用户推荐使用 Gitee 镜像加速下载）。Linux 与 Windows 的 `20261226` 构建目前仅在 GitHub 提供。正式版的商店上架正在准备中。

| 平台 | 版本 | 下载 | SHA-256 |
|---|---|---|---|
| Android | `1.0-test.20261226`（测试版） | [ggsc-release-20261226.apk](https://github.com/codepromax-cn/ggsc/releases/download/v1.0-test.20261226/ggsc-release-20261226.apk) (29.1 MB) · [Gitee 镜像](https://gitee.com/codepromax-cn/ggsc/releases/download/v1.0-test.20261226/ggsc-release-20261226.apk) | `cd2fca68f7143ea28e517cb7381123be9ed567d86f0c10bd60770f0bcb557e36` |
| Linux (x64) | `1.0.0-test.20261226`（测试版） | [ggsc-1.0.0-test.20261226-x64.AppImage](https://github.com/codepromax-cn/ggsc/releases/download/v1.0.0-test.20261226/ggsc-1.0.0-test.20261226-x64.AppImage) (121.5 MB) | `59eb9ee9fc6cd4d5461cf595aac262c9abdfbff2005ff18b944145fe04f6eda0` |
| Windows (x64) | `0.1.0-test.20261226`（测试版） | [GoodGoodStudyCard-Setup-0.1.0-test.20261226.exe](https://github.com/codepromax-cn/ggsc/releases/download/v0.1.0-test.20261226/GoodGoodStudyCard-Setup-0.1.0-test.20261226.exe) (47.8 MB) | `11be9824c33e4b8473510bc85b59cfd6bd884b914fd9e78abff86c0f1d331de2` |
| macOS (arm64) | `1.0-test.20261226`（测试版） | [GoodGoodStudyCard-1.0-test.20261226-arm64.dmg](https://github.com/codepromax-cn/ggsc/releases/download/v1.0-test.20261226/GoodGoodStudyCard-1.0-test.20261226-arm64.dmg) (6.2 MB) · [Gitee 镜像](https://gitee.com/codepromax-cn/ggsc/releases/download/v1.0-test.20261226/GoodGoodStudyCard-1.0-test.20261226-arm64.dmg) | `3fe9750854ddedf43cdb958d5603f8eef0a8146edf52ccb8cc1b90522a28d049` |
| iOS | — | 即将上线 | — |
| HarmonyOS | — | 即将上线 | — |

**安装说明**

安装或跳过系统安全提示前，请先核对下载文件的 SHA-256 校验和是否与上表一致：

- **macOS**：`shasum -a 256 <file>`
- **Linux**：`sha256sum <file>`
- **Windows (PowerShell)**：`Get-FileHash <file> -Algorithm SHA256`

然后按对应平台步骤安装：

- **Android**：APK 未通过 Play 商店分发——安装时按提示允许浏览器「安装未知应用」即可。
- **Linux**：为 AppImage 添加可执行权限后运行：
  ```bash
  chmod +x ggsc-1.0.0-test.20261226-x64.AppImage
  ./ggsc-1.0.0-test.20261226-x64.AppImage
  ```
- **Windows**：双击 NSIS 安装包即可安装（无需管理员权限）。首次启动时 Windows SmartScreen 会提示「未知发布者」，点击「更多信息 → 仍要运行」继续。需要 Windows 10 1909 及以上，x64。
- **macOS**：打开 DMG，将应用拖入「应用程序」。构建未签名——首次启动会被 macOS 拦截：打开「系统设置 → 隐私与安全性」，点击「仍要打开」（或在终端运行 `xattr -dr com.apple.quarantine /Applications/GoodGoodStudyCard.app`）。需要 macOS 14.0 及以上，Apple Silicon。

## 官网与牌组广场

访问 **[ggscard.cn](https://ggscard.cn)** —— 项目官网：

- 浏览**牌组广场**，下载 `.ggsdeck` 文件，或直接输入短 ID（如 `AB3X9K`）把整组卡导进应用。
- 中英文**图文教程**，覆盖每一个功能。
- 浏览器里直接**在线试用**真实的学习交互——装之前先试试。

## 关于本仓库

本仓库托管好好学习卡片的**发布文件与版本说明**。后续版本统一使用按平台区分的附注标签（`<platform>-v<version>`，其中 `<platform>` 为 `android`、`ios`、`harmonyos`、`windows`、`macos` 或 `linux`；历史版本保留原有 `v<version>` 标签以免已有链接失效），并在版本说明中附上 SHA-256 校验和，发布于 [GitHub Releases](https://github.com/codepromax-cn/ggsc/releases)，并在可用时提供 [Gitee 发行版](https://gitee.com/codepromax-cn/ggsc/releases) 镜像。产品官网、牌组广场与文档请访问 [ggscard.cn](https://ggscard.cn)。
