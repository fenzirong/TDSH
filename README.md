# TDSH

**把 [DeepSeek Harness](https://github.com/deepseek-ai)（DSH）完整装进安卓手机的轻量级本地客户端 —— 无需电脑、无需服务器、无需 Root。**

<p align="center">
  <img src="https://img.shields.io/badge/version-v1.0.0-4D6BFE?style=flat-square" alt="version">
  <img src="https://img.shields.io/badge/Android-7.0%2B%20(arm64)-3DDC84?style=flat-square" alt="Android">
  <img src="https://img.shields.io/badge/APK-~1.32%20MB-38BDF8?style=flat-square" alt="APK Size">
  <img src="https://img.shields.io/badge/No%20Root-PRoot%20%7C%20Tawcroot-0EA5E9?style=flat-square" alt="No Root">
  <img src="https://img.shields.io/badge/License-MIT-black?style=flat-square" alt="License">
</p>

> ### ⚠️ 非官方声明与致谢
> - 本项目（**TDSH**）是第三方非官方封装，与 DeepSeek **没有任何隶属、合作或背书关系**；"DeepSeek"、"DeepSeek Harness" 等名称归其权利人所有。
> - 本项目最初基于上游开源项目 `Tongyu3/Tdsh-DSH-Mobile-Android-NO-ROOT` 演进而来，特此致谢原作者的开创性工作。现已独立维护于 [fenzirong/TDSH](https://github.com/fenzirong/TDSH)。
> - 按 MIT 协议发布，**不提供任何担保**，请自行评估风险。

<p align="center">
  <img src="docs/img/03-workspace.png" width="240" alt="Workspace">
  <img src="docs/img/05-allowlist.png" width="240" alt="Allowlist">
</p>

---

## 核心架构

TDSH 将 `PRoot / Tawcroot + Ubuntu Rootfs + Node.js + @deepseek-ai/dsh + 移动端增强 WebView` 整合为一个约 **1.32 MB** 的侧载 APK：

```text
┌─────────────────────────── TDSH (Android App) ───────────────────────────┐
│  MainActivity (WebView + dsh-mobile.js 移动端适配) ──► http://127.0.0.1:3080 │
│       │                                                                  │
│       ├─ TdshSplashView（Orbital Precision 纯 Canvas 低功耗开屏动效）      │
│       └─ DshService（前台保活服务 + 守护循环）                             │
│              └─ PRoot（默认稳定） / Tawcroot（可选 3x 加速） / Termux 原生 │
│                     └─ Ubuntu rootfs ── Node.js ── dsh web               │
│                                                                          │
│  可选能力：无障碍服务 / Shizuku 直接命令 + 本地回环控制桥（127.0.0.1:3099） │
└──────────────────────────────────────────────────────────────────────────┘
```

- **首次启动**：自动下载并初始化 Ubuntu 基础环境、Node.js 与 `@deepseek-ai/dsh@latest`（约 150 MB，需联网 1~3 分钟）。
- **日常启动**：全部运行在手机本地，无需外网容器或远程服务器；可在「设置」中按需开启 **Tawcroot** 加速模式以绕开 PRoot `ptrace` 开销。

---

## v1.0.0 亮点与能力

### 极速与轻量化
- **超轻量安装包（~1.32 MB）**：启用 R8 代码与资源收缩（`-dontobfuscate` 保留全部 `@JavascriptInterface` 反射兼容），剔除 `commons-compress` / `androidx.core` 死代码与 70+ 无关语言资源，悬浮球贴纸 WebP 减重 83.7%。
- **冷启动全链路优化**：PRoot 与内置工具按 `versionCode` 与内容哈希缓存、前置并行任务共享 30s 预算、辅助常驻服务延后 8s 启动、`node-linker=hoisted` 扁平依赖自动解锁 `--preserve-symlinks`、内置插件异步非阻塞 I/O。
- **可选加速运行时**：默认使用兼容性最高的 **PRoot**；支持在设置中一键开启 **Tawcroot**（seccomp+SIGSYS，内置 6 项 25s 安全探针，不兼容自动永久回落 PRoot）或 **Termux 原生 bionic Node** 路线。

### 移动端体验与自愈
- **全新开屏动效（Orbital Precision）**：纯 Canvas 零分配绘制，等待期自动节流至 20fps 避免与容器抢占 CPU，收尾揭幕仅 380ms，支持深浅主题无缝衔接与横屏/分屏适配。
- **深度适配新版 DSH UI（含 `0.2.2-rc.5+`）**：自动识别 4 席位 Grid 与旧版双栏设置弹窗，全屏列表/详情两态切换，不依赖 `:has()` 兼容更广的 WebView 版本。
- **大号触控与永不失联的恢复栏**：加载界面的「设置 / 重试」升级为 `72dp × 48dp` 胶囊按钮；遇到白屏、插件卡死或超时时自动恢复原生顶栏，随时可进入设置或一键重试。
- **插件安全模式与界面自愈**：安装不兼容插件导致界面无法渲染时自动停用第三方插件并重启恢复；容器退出自动拉起、渲染进程被杀自动重建。

### 完整 Agent 能力
- **附件与手机文件**：支持图片、视频、音频、文档附件；内置右侧栏「手机文件」只读浏览插件，多选一键引用路径到对话。
- **插件市场与内核热升级**：手机端直接搜索安装社区 DSH 插件，支持一键检测并升级容器内 `@deepseek-ai/dsh` 内核。
- **可选手机自动化（白名单隔离）**：支持无障碍服务（含 vivo/iQOO 自动守护恢复）与 **Shizuku 直接命令**双后端，严格限定仅对用户勾选的白名单 App 生效。
- **多形态与个性化**：手机/平板同一安装包、支持常驻后台服务自启（如本地代理）、8 套桌面与通知图标配色。

---

## 下载与安装

前往 [**Releases**](https://github.com/fenzirong/TDSH/releases) 下载最新的 `Tdsh-*.apk` 传到手机点击安装即可。

- 详细图文上手指南（含 API Key 配置、工作区选择、国产 ROM 安装提示与常见问题）：👉 **[docs/安装与使用说明.md](docs/安装与使用说明.md)**
- 无电脑完成 `WRITE_SECURE_SETTINGS` 一次性授权：👉 **[docs/Shizuku授权教程.md](docs/Shizuku授权教程.md)**

### 文档索引

| 文档 | 内容说明 |
| --- | --- |
| [docs/安装与使用说明.md](docs/安装与使用说明.md) | 首次安装、API Key 填写、工作区与常见问题排查 |
| [docs/插件市场说明.md](docs/插件市场说明.md) | 插件安装/卸载、安全边界与插件安全模式 |
| [docs/Shizuku授权教程.md](docs/Shizuku授权教程.md) | 无电脑通过 Shizuku 授予无障碍守护权限 |
| [docs/第三方插件清单.md](docs/第三方插件清单.md) | 社区插件清单与免责说明 |
| [docs/termux-route.md](docs/termux-route.md) | Termux 原生 Node 加速路线技术说明 |
| [CHANGELOG.md](CHANGELOG.md) | 完整版本更新日志与真机验证记录 |

---

## 环境要求与已知限制

| 项目 | 说明 |
| --- | --- |
| **架构与系统** | 仅支持 **arm64-v8a**，Android 7.0+（`minSdk 24`） |
| **`targetSdk 28`** | Android 10+ 的 W^X 策略禁止 `targetSdk >= 29` 的应用执行私有目录二进制（与 Termux 相同）。因此**仅支持侧载安装**，无法上架 Google Play |
| **首次初始化** | 需联网下载约 150 MB 运行环境，并自备 DeepSeek API Key（或兼容中转站 Key） |
| **QQ / 微信自动化** | 这两款应用主动屏蔽了 `uiautomator` 与无障碍节点树，无法对其进行自动化操作，其余应用不受影响 |
| **无障碍守护授权** | 需一次性授予 `WRITE_SECURE_SETTINGS`（重启与升级均持久保留）：`adb shell pm grant com.dsh.tdsh android.permission.WRITE_SECURE_SETTINGS`（或通过 Shizuku 完成） |

---

## 隐私与安全

- **无自有后端服务器**：API Key 仅保存在本机 App 私有目录，通过环境变量传入本地容器直连所配置的 API 端点。
- **本地控制桥隔离**：手机控制桥仅监听 `127.0.0.1:3099`，每次启动生成随机 Token 并通过只读挂载传入容器，不暴露到共享存储。
- **白名单最小权限**：无障碍与自动化工具仅对用户主动勾选的白名单应用生效，名单外拒绝读取界面树与执行操作。

---

## 从源码构建

需要 **JDK 17** 与 Android SDK（`compileSdk 36`、`build-tools 36.0.0`）：

```bash
git clone https://github.com/fenzirong/TDSH.git
cd TDSH

# 指定本地 Android SDK 路径
echo "sdk.dir=/path/to/Android/Sdk" > local.properties

# 构建 Release APK（产物：app/build/outputs/apk/release/app-release.apk）
./gradlew assembleRelease
```

- **发布签名**：仓库不包含签名密钥。本地出正式包可在根目录放置 `keystore.properties`（`storeFile` / `storePassword` / `keyAlias` / `keyPassword`）；GitHub Actions 发布流会自动读取仓库 Secrets（`DSH_KEYSTORE_B64` / `DSH_KEYSTORE_PASSWORD`）。
- **前端补丁单一事实来源**：`tools/patch.js` 为源文件，构建时由 Gradle `syncMobilePatch` 自动同步为 `app/src/main/assets/dsh-mobile.js`。

---

## 许可证

- 本仓库自有代码采用 **MIT License**，详见 [LICENSE](LICENSE)。
- 打包进 APK 的第三方组件（如 GPLv2 的 `proot` 等）详见 [THIRD-PARTY.md](THIRD-PARTY.md) 与 [LICENSES/](LICENSES/)。

---

# English Summary

**TDSH** is a lightweight (~1.32 MB), no-root Android app that runs [DeepSeek Harness](https://github.com/deepseek-ai) (DSH) locally inside an on-device Linux container (PRoot / optional Tawcroot + Ubuntu + Node.js) with a mobile-adapted WebView UI.

> **Unofficial Notice:** TDSH is an independent, unofficial packaging not affiliated with or endorsed by DeepSeek. Originally forked from `Tongyu3/Tdsh-DSH-Mobile-Android-NO-ROOT` and now maintained at [fenzirong/TDSH](https://github.com/fenzirong/TDSH).

- **Requirements:** arm64-v8a Android 7.0+ (`minSdk 24`, `targetSdk 28` for W^X binary execution — sideload only), ~150 MB free space on first launch, and your own API key.
- **v1.0.0 Highlights:** R8 code/resource shrinking (`-dontobfuscate`) cutting APK size by ~70%, cold-start optimizations (`versionCode` asset caching, hoisted `node-linker`, deferred services, optional Tawcroot 3x speedup), **Orbital Precision** low-power Canvas splash animation, full adaptation for `dsh@0.2.2-rc.5+` 4-seat settings grid, and resilient top-bar recovery controls.
- **Download:** Grab the latest `Tdsh-*.apk` from [Releases](https://github.com/fenzirong/TDSH/releases).
- **License:** MIT for this repository's code; bundled third-party binaries are documented in [THIRD-PARTY.md](THIRD-PARTY.md).
