<div align="center">

<img src="assets/agy-monitor-icon.png" alt="AGY Monitor 图标" width="112" height="112" />

# AGY Monitor

**Apple 液态玻璃风格的 Google Antigravity 本地实时遥测与 Token 用量监控插件**

纯中性高透磨砂玻璃 · 零外部依赖 · 零账号权限触碰 · 即装即用

[![Release](https://img.shields.io/github/v/release/oysterhyd/AGY-Monitor?style=flat-square&color=007AFF&label=release)](https://github.com/oysterhyd/AGY-Monitor/releases/latest)
[![Downloads](https://img.shields.io/github/downloads/oysterhyd/AGY-Monitor/total?style=flat-square&color=0ea5e9)](https://github.com/oysterhyd/AGY-Monitor/releases)
[![Stars](https://img.shields.io/github/stars/oysterhyd/AGY-Monitor?style=flat-square&color=f59e0b)](https://github.com/oysterhyd/AGY-Monitor/stargazers)
[![License](https://img.shields.io/github/license/oysterhyd/AGY-Monitor?style=flat-square&color=3b82f6)](LICENSE)
[![Zero Dependencies](https://img.shields.io/badge/dependencies-0%20npm-10b981?style=flat-square)](#本地开发)
[![Platforms](https://img.shields.io/badge/platforms-Windows%20%7C%20macOS%20%7C%20Linux-6366f1?style=flat-square)](#多端支持)
[![LINUX DO](https://img.shields.io/badge/Community-LINUX%20DO-1f2937?style=flat-square&logo=linux&logoColor=white)](https://linux.do)

简体中文 · [English](README.md)

[设计理念](#设计理念) · [实机效果](#实机效果) · [核心能力](#核心能力) · [安装与启用](#安装与启用) · [本地开发](#本地开发) · [致谢与许可](#致谢与许可)

<br />

<img src="assets/banner.png" alt="AGY Monitor — Apple Liquid Glass 宣传图" width="100%" />

<br />

[下载最新版本 (Releases)](https://github.com/oysterhyd/AGY-Monitor/releases/latest) · [直接下载 `usage-monitor.zip`](https://github.com/oysterhyd/AGY-Monitor/releases/latest/download/usage-monitor.zip) · [更新日志](CHANGELOG.md)

</div>

---

## 设计理念

日常使用 Antigravity 时，我们真正高频关注的其实就两件事：**这一步生成有多快（速度、首字、缓存、上下文还剩多少）**，以及**今天和近期到底消耗了多少 Token 与费用**。

**AGY Monitor** 在纯本地精简架构的基础上，全面引入克制、通透的 **Apple Liquid Glass（液态玻璃）** 视觉语言：

- **全新液态玻璃质感（`v1.1.0`）**：采用纯中性高透磨砂玻璃材质（无花哨极光杂色）、三向细微内折射高光边、鼠标跟随镜面光泽与弹性弹簧动效；核心 KPI 回归克制的深灰/纯白单色数字，仅在活跃脉冲、上下文通道与高水位预警处使用语义色。
- **聚焦三栏结构**：去掉账号登录/切号、订阅额度轮询、配额预占估算、跨端会话迁移和宿主文案注入，界面回归干净的 `实时监控` / `用量统计` / `偏好设置`。
- **零账号风险面**：无 OAuth 登录流程、无 PowerShell/DPAPI 本地凭证脚本，不读取、不存储任何账号令牌，所有数据严格来自本机 Antigravity 遥测与本地轨迹缓存。

---

## 实机效果

以下 4 张图均为 **AGY Monitor `v1.1.0`** 连接本机真实遥测数据的高分实机截图：

<table>
  <tr>
    <td align="center" width="50%">
      <img src="assets/screenshots/capsule-hover.png" alt="极简状态胶囊与液态玻璃悬浮速览" width="100%" />
      <br />
      <b>极简状态胶囊与悬浮速览</b>
      <br />
      <sub>静置无边框融入宿主栏，悬停浮现液态玻璃胶囊与 4 卡实时速览 + 10 通道上下文条</sub>
    </td>
    <td align="center" width="50%">
      <img src="assets/screenshots/popover-live.png" alt="实时监控液态玻璃悬浮窗" width="100%" />
      <br />
      <b>实时监控（液态玻璃悬浮窗）</b>
      <br />
      <sub>高透亮悬浮磨砂外壳，四张独立指标卡（等宽数字 + 单位降权）、上下文拆解与内嵌明细表</sub>
    </td>
  </tr>
  <tr>
    <td align="center" width="50%">
      <img src="assets/screenshots/popover-analytics.png" alt="用量统计液态玻璃悬浮窗" width="100%" />
      <br />
      <b>用量统计</b>
      <br />
      <sub>四项克制单色总览指标、四段进度条下方横向三色图例，搭配平滑 Apple 蓝趋势曲线</sub>
    </td>
    <td align="center" width="50%">
      <img src="assets/screenshots/sidebar-live.png" alt="右侧辅助栏与独立 Web 视图" width="100%" />
      <br />
      <b>右侧辅助栏 / 独立 Web 视图</b>
      <br />
      <sub>宽屏常驻监控布局，配备磨砂吸顶表头与逐步骤性能、缓存、费用明细</sub>
    </td>
  </tr>
</table>

---

## 核心能力

### 1. 极简状态胶囊与液态玻璃悬浮速览
- **无侵入轻量挂载**：通过本地 CDP + Shadow DOM 在内存层渲染，**绝不修改**宿主 `app.asar` 安装包。
- **克制单胶囊体验（方案 A）**：静置时无多余边框与 `0 运行中` 干扰项，自然融入顶栏或输入框工具栏；鼠标移入平滑浮现液态玻璃药丸与四卡速览（**实时速度、首字延迟、实时缓存、本次费用**）及上下文分布条，点击展开完整悬浮面板。

### 2. 「实时监控」：四卡总览 + macOS 存储式上下文条 + 内嵌明细
- **4 张独立液态玻璃指标卡**：直观呈现平均输出速度（`tok/s`）、平均首字延迟（`s`）、缓存命中率（`%`）与累计预估费用（`$`）；启用 `tabular-nums` 等宽数字、单位缩小基线对齐，并采用 `$` 等语义化极简矢量图标。
- **10 类上下文窗口构成条**：仿 macOS 存储空间进度条视觉，清晰拆分模型回复、工具结果、用户消息、子代理通知、压缩摘要、系统提示词、系统工具、MCP 工具、Skill 与用户规则；支持分段悬停聚焦高亮、内联读数胶囊、流动微光扫掠及主/子代理切换。
- **内嵌式调用明细表**：配备高透磨砂吸顶表头，无需切页即可按步序/速度/费用排序、按模型筛选、查看异常与压缩标注，或导出为多表 Excel（`.xlsx`）与 Markdown 报告。

### 3. 「用量统计」：时间趋势 + 半年热力图 + 多维排行
- **灵活周期切换**：内置 **周期、今天、24 小时、7 天、14 天、30 天、全部、自定义** 时间窗口。
- **横向总 Token 构成条与三色图例**：总 Token、预估费用、缓存命中率、输出速度横向排布，输入 / 缓存 / 输出三色图例整齐位于四段进度条正下方。
- **半年（26 周）自适应热力图与趋势曲线**：`全部` 周期下自动渲染近半年每日热力图，自适应宽度完整呈现；短周期下提供平滑三次贝塞尔趋势曲线与峰值气泡标注。
- **多维排行与报表导出**：对比不同模型、项目工作区与历史会话的消耗与性能表现，支持 `.xlsx` 与 Markdown 导出。

### 4. 「偏好设置」：单页轻量控制
- **界面与显示**：一键切换语言（跟随宿主 / 简体中文 / English）、主题强调色、字号缩放（`sm / md / lg / xl`）、版本前置精简模型代号（如 `4-neon-high`、`4-hydrogen-high`）与挂载方式（双栖挂载 / 输入框挂载 / 仅侧边栏）。
- **维护与同步**：支持检查插件更新、同步 [`pricing-catalog.json`](pricing-catalog.json) 公开定价目录，或按需重建本地轨迹缓存、恢复默认配置。

---

## 多端支持

| 运行环境 | 状态展示 | 监控面板 | 离线历史读取 | 修改 `app.asar` |
| :--- | :---: | :---: | :---: | :---: |
| **Antigravity 2.0 桌面端** | 顶栏 / 输入框胶囊 | 悬浮窗 + 右侧辅助栏 | 支持 | 否 |
| **Antigravity IDE** | 顶栏 / 输入框胶囊 | 点击胶囊展开 | 支持 | 否 |
| **Antigravity CLI (`agy`)** | 终端 `statusLine` | 独立 Web（`--port`） | 支持（SQLite + `.pbtxt`） | 否 |
| **SSH 远程 / 无头服务器** | 按远端窗口独立隔离 | 悬浮窗 / 带鉴权独立 Web | 支持 | 否 |

---

## 安装与启用

> [!IMPORTANT]
> 插件目录名**必须保持为 `usage-monitor`**，无需运行 `npm install`。

### 方式一：下载 Release 压缩包（推荐）

从 [Releases](https://github.com/oysterhyd/AGY-Monitor/releases/latest) 下载 [`usage-monitor.zip`](https://github.com/oysterhyd/AGY-Monitor/releases/latest/download/usage-monitor.zip)，解压到 `~/.gemini/config/plugins/` 下，使目录路径为 `~/.gemini/config/plugins/usage-monitor`。

<details>
<summary>Windows PowerShell 一键安装命令</summary>

```powershell
$pluginsDir = "$env:USERPROFILE\.gemini\config\plugins"
New-Item -ItemType Directory -Path $pluginsDir -Force | Out-Null
Invoke-WebRequest -Uri "https://github.com/oysterhyd/AGY-Monitor/releases/latest/download/usage-monitor.zip" -OutFile "$env:TEMP\usage-monitor.zip"
Expand-Archive -Path "$env:TEMP\usage-monitor.zip" -DestinationPath $pluginsDir -Force
```

</details>

### 方式二：Git 克隆

```powershell
# Windows (PowerShell)
git clone --filter=blob:none --single-branch https://github.com/oysterhyd/AGY-Monitor.git "$env:USERPROFILE\.gemini\config\plugins\usage-monitor"
```

```bash
# macOS / Linux
git clone --filter=blob:none --single-branch https://github.com/oysterhyd/AGY-Monitor.git ~/.gemini/config/plugins/usage-monitor
```

### 启用与进阶用法

1. 在 Antigravity 左侧边栏进入 **Customizations → Installed**，找到 **AGY Monitor**（`usage-monitor`）并启用。
2. 若使用 **Antigravity IDE**，首次启用后重启一次 IDE，保持默认「双栖挂载」即可在顶栏看到胶囊。
3. 如需在纯终端或服务器环境下访问面板，可运行独立 Web 服务（绑定非回环地址时强制要求 `--token` 或环境变量 `USAGE_MONITOR_STANDALONE_TOKEN`）：

```bash
node ~/.gemini/config/plugins/usage-monitor/sidecars/panel/standalone.mjs --port 8787
```

所有设置与解析缓存保存在 `~/.gemini/antigravity/sidecar_data/usage-monitor/`，升级版本不会丢失既有统计记录。

---

## 本地开发

前后端完全使用纯 Node.js ESM（推荐 Node.js 22.5+ 以使用内置 `node:sqlite`）及自研轻量响应式组件引擎（`defineComponent` + 增量 DOM 修补，宿主注入层使用 Shadow DOM 样式隔离），**零外部 npm 依赖**：

```bash
cd sidecars/panel

# 修改 src/ 后构建产物（生成 app.js 与 styles.css）
npm run build

# 运行全套单元测试与集成测试（241 项）
npm test

# 打包仅含运行时必需文件的纯净发行包（dist/usage-monitor.zip）
npm run pack:release
```

---

## 致谢与许可

- **上游项目**：本项目基于 [infinitex233/antigravity-usage-monitor](https://github.com/infinitex233/antigravity-usage-monitor) 与 [yuhuan-dev/antigravity-usage-monitor](https://github.com/yuhuan-dev/antigravity-usage-monitor) 二次开发，衷心感谢上游作者优秀的底层采集、协议解析与基础架构设计。
- **视觉灵感**：Apple Liquid Glass 液态玻璃风格参考自 [`oysterhyd/antigravity-monitor`](https://github.com/oysterhyd/antigravity-monitor)。
- **社区支持**：认可并感谢 [LINUX DO](https://linux.do) 社区提供开放、友善的技术交流平台，欢迎交流与反馈。
- **开源协议**：遵循 [GNU General Public License v3.0](LICENSE) 发布。
