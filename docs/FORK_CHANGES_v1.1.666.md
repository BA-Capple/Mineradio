# Mineradio 开发 fork 变更记录

> **说明**：记录基于上游 [XxHuberrr/Mineradio](https://github.com/XxHuberrr/Mineradio) fork 后 BA-Capple/Mineradio 的所有改动。
> **分叉点提交**：`6b13010`
> **当前版本**：`v1.1.666`
> **导出日期**：2026-07-16

---

## 1. 变更概览

| 指标 | 数值 |
|------|------|
| 提交数 | 10 |
| 改动的文件 | 9 |
| 新增行数 | 471 |
| 删除行数 | 168 |

---

## 2. 提交时间线

### 2.1 `fa256f5` — feat: add GD Studio as third music source with fallback chain
**日期**：2026-07-15 18:26

核心功能：接入 GD Studio 在线音乐平台 API。

**影响文件**：`server.js`, `public/index.html`

#### server.js 后端变更
- 新增 `GD_BR_MAP` 音质映射表（128k～24bit 无损）
- 新增 `GD_API_BASE` 及 `GD_INTERNAL_SOURCES` 内部源列表（9 个源）
- 新增 `GD_PIC_CACHE` 封面缓存（最大 200 条，LRU 淘汰）
- 新增函数：
  - `gdCacheSet(key, val)` — 缓存封面 URL，带 GC
  - `gdApiFetch(params)` — 封装 GD Studio API 请求，10s 超时
  - `gdBrForLevel(level)` — 将音质偏好转为 GD Studio BR 值
  - `gdFetchCover(picId, source)` — 获取封面 URL（带缓存）
  - `mapGDSearchItems(list, gdSource)` — 将 GD 搜索结果映射为统一格式
  - `handleGDSearch(keywords, limit)` — 多源轮询搜索（逐个尝试 9 个内部源）
  - `handleGDSongUrl(id, gdInternalSource, qualityPreference)` — 获取播放 URL，多源轮询
- 新增 HTTP 路由：
  - `GET /api/gd/search?keywords=xxx&limit=6` — 搜索接口
  - `GET /api/gd/song/url?id=xxx&source=xxx&quality=xxx` — 播放 URL 接口
- 修复 `audioProxyHeadersFor()`：为 `music.126.net` / `163.com` / `126.net` 设置正确的 Referer `https://music.163.com/`（避免 GD Studio URL 被封）

#### public/index.html 前端变更
- 搜索模块：新增 `gdstudio` 源搜索（`search-term` 事件处理 + `searchRemoteSong`）
- 播放流程：
  - `playQueueAt()` 支持 `gdstudio` provider 的 URL 获取路径
  - 音质降级逻辑跳过 `gdstudio`（不降级 GD Studio 音质）
- Fallback 链重构：
  - 新增 3 向 fallback 链：netease → qq → gdstudio（`allOtherProviders()`）
  - `triedProviders` 数组追踪已尝试的源，避免重复尝试
  - 未登录时自动跳过 QQ/网易云
  - 增加繁简中文归一化匹配（`normalizeChinese()`）
  - `searchAlternatePlatformSong()` 支持多源轮询
- 歌词获取：`fetchLyric()` 支持 `gdstudio` provider 获取歌词
- UI：添加 `showSourceFallbackNotice()` 通知提示

---

### 2.2 `77e2daf` — docs: rewrite README, add CI/CD workflow, update gitignore
**日期**：2026-07-15 18:39

**影响文件**：`.gitignore`, `.github/workflows/build.yml`（新增）, `README.md`

- `.gitignore`：添加 `.reasonix/` 条目
- 新增 `.github/workflows/build.yml`：GitHub Actions 自动构建工作流（push 标签时构建）
- `README.md` 重写：
  - 标注上游原项目来源
  - 添加 GD Studio API 说明（授权协议、使用要求、免责声明）
  - 重写"新增功能"部分
  - 移除废弃的下载入口（蓝奏云等）

---

### 2.3 `796f0e9` — ci: only upload Setup.exe, add auto Release on tag push
**日期**：2026-07-15 19:42

**影响文件**：`.github/workflows/build.yml`

- CI 工作流优化：仅上传 `Setup.exe` 安装包
- 自动在 tag push 时创建 GitHub Release

---

### 2.4 `5d5d1a0` — chore: bump to v1.1.666, CI use Node 24
**日期**：2026-07-15 19:45

**影响文件**：`package.json`, `.github/workflows/build.yml`

- `package.json`：版本号 `1.1.0` → `1.1.666`
- CI 升级到 Node 24

---

### 2.5 `6b8a509` — docs: add AI tools declaration and GD Studio privacy terms
**日期**：2026-07-15 19:48

**影响文件**：`PRIVACY.md`, `.github/workflows/build.yml`

- `PRIVACY.md`：新增 GD Studio API 隐私说明（请求内容、不存储个人信息、免责声明）
- 添加 AI 工具声明

---

### 2.6 `6fb4621` — fix: YAML syntax error in build workflow
**日期**：2026-07-15 19:52

**影响文件**：`.github/workflows/build.yml`

- 修复 YAML 格式错误

---

### 2.7 `4f69d6e` — fix: update publish/update owner from XxHuberrr to BA-Capple
**日期**：2026-07-15 20:15

**影响文件**：`package.json`

- 更新发布和更新检查的 GitHub owner：`XxHuberrr` → `BA-Capple`
- 更新 `build.publish` 配置

---

### 2.8 `a7285b8` — chore: remove CI/CD workflow and publish config
**日期**：2026-07-15 20:19

**影响文件**：`.github/workflows/build.yml`（删除）

- 删除 GitHub Actions 工作流文件
- 清理发布配置

---

### 2.9 `6924ae2` — docs: fix AI model name in README
**日期**：2026-07-15 20:25

**影响文件**：`README.md`

- 修正 README 中的 AI 模型名称

---

### 2.10 `2be2809` — v1.1.666: add GD Studio lyrics, fix package.json JSON error
**日期**：2026-07-16 11:11

**影响文件**：`server.js`, `public/index.html`, `package.json`, `CHANGELOG.md`, `RELEASE.md`

- 新增 `GET /api/gd/lyric` 路由：多源兜底获取歌词（优先使用 source+id，依次降级）
- `fetchLyric()` 集成 GD Studio 歌词 endpoint：传递 `gdInternalSource` 和 `lyric_id`
- `package.json`：修复 `build` 对象缺少闭合括号的 JSON 格式错误
- `CHANGELOG.md`：更新 v1.1.666 变更日志
- `RELEASE.md`：更新发布说明

---

## 3. 按文件变更总结

| 文件 | 变更类型 | 说明 |
|------|----------|------|
| `server.js` | ✅ 主要新增 | ~200 行：GD Studio 3 个 API 端点、音质映射、缓存、封面获取 |
| `public/index.html` | ✅ 主要新增 | ~140 行：搜索/播放/歌词/Fallback 支持 GD Studio |
| `package.json` | 🔧 修改 | 版本 1.1.0→1.1.666，owner 改为 BA-Capple，修复 JSON 格式 |
| `README.md` | 🔧 重写 | 标注上游、GD Studio 文档、移除废弃下载入口 |
| `AGENTS.md` | 🔧 重写 | 适配 D:\WorkWithDS 工作区，添加架构图、仓库布局 |
| `PRIVACY.md` | 🔧 新增 | GD Studio API 隐私说明 |
| `CHANGELOG.md` | 🔧 更新 | 添加 v1.1.666 条目 |
| `RELEASE.md` | 🔧 更新 | 适配 fork 发布流程 |
| `.gitignore` | 🔧 添加 | `.reasonix/` 条目 |
| `.github/workflows/build.yml` | ➕新增/➖删除 | 先添加后删除的 CI 工作流 |

---

## 4. 与上游 2.0.x 的核心差异

| 维度 | 上游 2.0.x | 我们的 fork 1.1.666 |
|------|-----------|---------------------|
| 架构 | 模块化（public/js/modules/*） | 单文件 public/index.html（~26k 行） |
| CSS | 独立 public/css/index.css（18k 行） | 内嵌在 index.html |
| 音乐源 | 网易云 + QQ + 酷狗 + Spotify + 汽水 | 网易云 + QQ + **GD Studio** |
| 桌面功能 | 壁纸引擎、桌面图标层、系统记忆 | 基础桌面歌词 + 壁纸模式 |
| DJ 系统 | cuefield 自动混音 | 基本 BPM 分析 |
| 测试 | 有独立 tests/ 目录（21 个测试文件） | 无 |
| 版本 | 2.0.2 | 1.1.666 |

---

## 5. 上游 2.0.x 移除的本 fork 独有功能

- **GD Studio 音源**：上游没有集成 GD Studio
- **3 源 fallback 链**：上游是新的多 API 架构，不包含我们的 netease→qq→gdstudio 链
- **简易工作区**：文档适配 D:\WorkWithDS 而非上游的开发环境

---

## 6. 增量差异文件

导出差分文件位置：`/tmp/mineradio-fork-changes.diff`（含完整代码差异）
