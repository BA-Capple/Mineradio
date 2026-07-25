# Mineradio Project Rules — v2.0.2

## Project Identity

Mineradio 是 Windows Electron 桌面音乐播放器，融合桌面模式、歌词舞台、粒子视觉和 3D 歌单架。

- **Git 工作区**：`D:\WorkWithDS\Mineradio`
- **远程仓库**：`https://github.com/BA-Capple/Mineradio.git`（开发 fork）
- **上游仓库**：`https://github.com/XxHuberrr/Mineradio.git`
- **当前版本**：`2.0.2`
- **统一备份区**：`E:\桌面\播放器软件\工作区备份`

### 历史备份分支

fork 原先的 1.1.666 版本已备份到 `fork-v1.1.666` 分支（远程同样存在），变更记录见 `docs/FORK_CHANGES_v1.1.666.md`。

## Start Every Session Here

```powershell
D:\WorkWithDS\Mineradio
```

然后读这些文件：
- `AGENTS.md`
- `CHANGELOG.md`、`RELEASE.md`、`package.json`

## Architecture (v2.0.2)

```
┌──────────────────────────────────────────────────────────┐
│  Electron (desktop/main.js) — 约 5,800 行               │
│  • 主窗口加载 index.html                                │
│  • 桌面歌词窗口 / 壁纸模式 / 全桌面模式                  │
│  • 桌面图标层渲染 (desktop-native-icon-layer-runtime.js) │
│  • 壁纸引擎运行时 (wallpaper-engine-runtime.js)          │
│  • 系统记忆 / 应用内存管理                               │
│  • 登录 Easter Egg 门控                                 │
├──────────────────────────────────────────────────────────┤
│  preload.js / overlay-preload.js                        │
│  → contextBridge 暴露桌面 API                           │
├──────────────────────────────────────────────────────────┤
│  HTTP 服务 (server.js — 约 5,400 行)                    │
│  • NeteaseCloudMusicApi (搜索/歌单/歌词/登录)            │
│  • QQ 音乐接口 (cookie 持久化 + VIP 授权)               │
│  • 酷狗音乐 API (kugou-api.js)                         │
│  • 汽水音乐 API (qishui-api.js + 音频解密)              │
│  • Spotify API (spotify-api.js)                        │
│  • QQ VIP API (qq-vip-api.js)                          │
│  • Open-Meteo 天气电台 / GitHub 更新检测                │
│  • 音频代理 / 封面代理 / BPM 预分析                     │
├──────────────────────────────────────────────────────────┤
│  前端 — 模块化架构 (public/js/modules/)                  │
│  ├─ 00-state/          全局状态、性能、偏好、节拍、FX    │
│  ├─ 01-scene/          渲染质量、相机、控制器            │
│  ├─ 02-visual/         粒子、歌词舞台、纹理、着色器      │
│  ├─ 03-beat/           节拍分析、BPM、音频监控           │
│  ├─ 04-shelf/          3D 歌单架布局/交互               │
│  ├─ 05-playback/       播放控制、搜索、队列、音质        │
│  ├─ 06-lyrics/         歌词获取、解析、进度              │
│  ├─ 07-fx/             视觉预设、颜色、壁纸引擎集成      │
│  ├─ 08-account/        登录模态、更新预览                │
│  ├─ 09-idle-toast/     闲置 Toast 库                    │
│  ├─ 10-shell/          手势、视口、面板、Splash         │
│  └─ 11-main-loop.js    主循环调度                       │
├──────────────────────────────────────────────────────────┤
│  额外后端模块                                           │
│  • cuefield/           DJ 自动混音系统                   │
│  • qishui-audio-decryptor/  汽水音频解密                 │
│  • scripts/           检查/诊断脚本                      │
│  • tests/             测试套件                           │
└──────────────────────────────────────────────────────────┘
```

### Key Architectural Facts (v2.0.2)

- **模块化前端**：`public/index.html` 已拆分为 `public/js/modules/` 下 50+ 模块文件，CSS 独立为 `public/css/index.css`（~18k 行）。
- **无前端框架**：纯 vanilla JS，Three.js / GSAP 通过本地 vendor/ 引入。
- **多平台音源**：网易云 + QQ + 酷狗 + 汽水音乐 + Spotify，含授权门控与自动回退。
- **桌面增强**：全桌面模式、壁纸引擎（Wallpaper Engine）、桌面图标层渲染。
- **Electron + HTTP 服务**：`desktop/main.js` 启动内嵌 `server.js` HTTP 服务。

## Repository Layout

```text
Mineradio/
├─ public/
│  ├─ index.html                   # 入口 HTML
│  ├─ css/index.css                # 全部 UI 样式 (~18k 行)
│  ├─ js/modules/                  # 前端业务模块 (50+ 文件)
│  ├─ desktop-lyrics.html          # 桌面歌词窗口
│  ├─ default-user-fx-archive.json # 预设存档
│  └─ vendor/                      # Three.js, GSAP 等
├─ desktop/
│  ├─ main.js                      # Electron 主进程 (~5,800 行)
│  ├─ preload.js / overlay-preload.js
│  ├─ wallpaper-engine-runtime.js  # 壁纸引擎运行时
│  ├─ desktop-native-icon-layer-runtime.js  # 桌面图标层
│  ├─ full-desktop-mode-runtime.js # 全桌面模式
│  └─ system-memory.js / app-memory.js
├─ cuefield/                       # DJ 自动混音系统
├─ qishui-audio-decryptor/         # 汽水音乐解密
├─ scripts/                        # 检查/诊断脚本
├─ tests/                          # 测试套件
├─ build/                          # 打包配置
├─ docs/                           # 项目文档
├─ server.js                       # HTTP API 服务 (~5,400 行)
├─ kugou-api.js / qishui-api.js / spotify-api.js / qq-vip-api.js
├─ dj-analyzer.js                  # 播客/DJ 流分析
├─ package.json                    # v2.0.2
└─ CHANGELOG.md
```

## Commands

```powershell
npm start                           # Electron 启动
node --check server.js              # server.js 语法检查
npm run build:win:dir               # 构建 unpacked 目录
npm run build:win                   # 构建 NSIS 安装包 (dist/)
npm install                         # 安装依赖
```

## Release Workflow

1. 更新 `package.json` / `package-lock.json` 版本号。
2. 更新 `CHANGELOG.md` 顶部。
3. 语法检查：`git diff --check`、`node --check server.js`。
4. `npm run build:win` 构建安装包。
5. 上传 GitHub Release：
   - `dist/Mineradio-x.y.z-Setup.exe`
   - `dist/Mineradio-x.y.z-Setup.exe.blockmap`
   - `dist/latest.yml`

## Guardrails

- 模块化架构：不要试图合并回单文件；js/modules/ 下每个文件职责明确。
- 不要动电影视觉系统，除非用户明确点名。
- 性能优化不能牺牲既有质感。
- 3D 歌单架、歌词舞台、粒子视觉是核心体验，改动前先理解现有模块。
