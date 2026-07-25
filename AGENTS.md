# Mineradio Project Rules — v2.0.2

## Project

Mineradio 是 Windows Electron 桌面音乐播放器，融合桌面模式、歌词舞台、粒子视觉和 3D 歌单架。

- **版本**：`2.0.2`（详见 `package.json`）
- **入口**：`desktop/main.js`（Electron 主进程，~6,175 行）
- **HTTP 服务**：`server.js`（内嵌 HTTP API，~7,293 行）
- **前端**：`public/index.html`（~1,836 行，启动器）→ `public/js/index-loader.js` 动态注入 100 个模块
- **CSS**：`public/css/index.css`（18k 行单文件）
- **框架**：vanilla JS + Three.js r128 / GSAP / music-tempo（`public/vendor/`）
- **运行版**：`E:\桌面\播放器软件\Mineradio\resources\app`
- **统一备份区**：`E:\桌面\播放器软件\工作区备份`

### 远程仓库

| 角色 | URL |
|------|-----|
| 开发 fork | `https://github.com/BA-Capple/Mineradio.git` |
| 上游 | `https://github.com/XxHuberrr/Mineradio.git` |

### 备份分支

fork 原先的 v1.1.666（含 GD Studio 集成）已备份到 `fork-v1.1.666` 分支，变更记录见 `docs/FORK_CHANGES_v1.1.666.md`。

## Architecture

```
Electron 主进程 (desktop/main.js)
├─ 主窗口 → 加载 http://localhost:<port>/index.html
├─ 桌面歌词窗口 → desktop-lyrics.html
├─ 全桌面模式 / 壁纸引擎 / 桌面图标层
├─ 登录 Easter Egg 门控
├─ preload.js → contextBridge 暴露桌面 API
│
HTTP 服务 (server.js)
├─ 音源 API：网易云 / QQ / 酷狗 / 汽水音乐 / Spotify
├─ 音源守门：VIP 授权检测（qq-vip-api.js / qishui 解密）
├─ 代理：音频代理 / 封面代理
├─ 更新：GitHub Release 检测 / 补丁 / 安装包
├─ 辅助：天气电台 / BPM 预分析 (dj-analyzer.js)
│
前端模块 (public/js/modules/ — 100 个文件)
├─ 00-state/   12 个 — 全局状态 / 性能 / 偏好 / Beat / FX
├─ 01-scene/    5 个 — 渲染质量 / 相机 / 控制器
├─ 02-visual/  16 个 — 粒子 / 歌词舞台 / 纹理 / 着色器
├─ 03-beat/     7 个 — BPM / 节拍分析 / 音频监控
├─ 04-shelf/    7 个 — 3D 歌单架布局 / 管理 / 交互
├─ 05-playback/ 19 个 — 搜索 / 播放 / 队列 / 音质 / 自动混音
├─ 06-lyrics/   7 个 — 歌词获取 / 面板 / 进度
├─ 07-fx/      10 个 — 视觉预设 / 颜色 / 壁纸引擎集成
├─ 08-account/  6 个 — 登录 / 更新 / 用户管理
├─ 09-idle-toast-libraries.js — Toast 库
├─ 10-shell/    5 个 — 手势 / 视口 / Splash / 全屏覆盖
└─ 11-main-loop.js — 主循环调度
│
后端模块
├─ cuefield/            8 个 — DJ 自动混音 (recipe/transition/lrc)
├─ qishui-audio-decryptor/ — 汽水音乐音频解密
├─ desktop/            13 个 — 壁纸引擎 / 桌面图标层 / 系统记忆
└─ scripts/            诊断/检查脚本
```

### 模块加载方式

`public/index.html` 只加载 `public/js/index-loader.js`，该 loader 通过动态创建 `<script>` 标签按顺序注入全部 100 个模块文件（顺序由 `modulePaths` 数组决定）。非 ES modules，纯 script 标签作用域链。

## Repository Layout

```text
Mineradio/
├─ public/
│  ├─ index.html              # 入口 (~1.8k 行，薄壳)
│  ├─ css/index.css           # 全部 UI 样式 (~18k 行)
│  ├─ js/
│  │  ├─ index-loader.js      # 模块注入器 (含 100 个模块路径)
│  │  ├─ preload-mode.js      # 启动模式检测
│  │  └─ modules/             # 100 个前端模块
│  ├─ desktop-lyrics.html     # 桌面歌词独立窗口
│  ├─ default-user-fx-archive.json  # 预设存档
│  ├─ sonic-topography-preset.js    # 声波地形预设
│  └─ vendor/                 # Three.js / GSAP / music-tempo
├─ desktop/                   # Electron 进程 (13 个 .js)
├─ cuefield/                  # DJ 自动混音 (8 个 .js)
├─ qishui-audio-decryptor/    # 汽水解密 (3 个 .js)
├─ scripts/                   # 诊断/检查脚本
├─ tests/                     # 20 个测试文件
├─ build/                     # 打包配置
├─ docs/                      # 项目文档
├─ server.js                  # HTTP API (~7k 行)
├─ kugou-api.js / qishui-api.js / spotify-api.js / qq-vip-api.js
├─ dj-analyzer.js             # BPM 分析
├─ package.json               # v2.0.2
└─ CHANGELOG.md
```

## Commands

```powershell
npm start                            # Electron 启动
node --check server.js               # server.js 语法检查
node --check kugou-api.js            # API 文件语法检查
node --check qishui-api.js
node --check spotify-api.js
node --test tests/*.test.js          # 运行测试 (Node 内置 test runner)
npm run build:win:dir                # 构建 unpacked 目录
npm run build:win                    # 构建 NSIS 安装包 (dist/)
npm run build:win:internal-beta      # 内部 beta 版构建
git diff --check                     # 提交前空白检查
```

## Conventions

- **代码风格**：`'use strict'`，全部 `var` 声明（无 let/const），函数声明式，无 ES modules / import/export
- **模块通信**：通过全局变量（`var` 声明在 Global State 模块 `00-core-stores.js`）共享状态。模块间通过函数调用直接耦合
- **HTTP API**：`server.js` 中路由按 `if (pn === '/api/xxx')` 模式组织，同步阻塞式 Node.js
- **音源集成**：新增音源需在 server.js 添加端点 + public/js/modules/05-playback/ 添加搜索/播放/fallback 模块 + 登录状态模块
- **CSS**：单文件 `public/css/index.css`，CSS 变量暗色主题
- **测试**：使用 `node:test` + `node:assert/strict`，按桌面/播放/账户/搜索功能分类
- **打包**：`asar: false`（不打包成 asar），`build.files` 包含 `desktop/` `public/` `cuefield/` 等
- **发布配置**：`package.json` 中 `build.publish` 和 `mineradio.update` 均指向 `XxHuberrr/Mineradio`（上游）
- **性能**：3D 渲染/粒子/歌词舞台是核心体验，优化不能牺牲质感

## Notes

（预留：可在此快速添加新发现的约定或约束）
