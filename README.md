<div align="center">

<img src="assets/agy-monitor-icon.png" alt="AGY Monitor icon" width="112" height="112" />

# AGY Monitor

**Apple Liquid Glass local telemetry & token analytics plugin for Google Antigravity**

Pure neutral frosted glass · Zero external dependencies · Zero credential access · Built for clarity

[![Release](https://img.shields.io/github/v/release/oysterhyd/AGY-Monitor?style=flat-square&color=007AFF&label=release)](https://github.com/oysterhyd/AGY-Monitor/releases/latest)
[![Downloads](https://img.shields.io/github/downloads/oysterhyd/AGY-Monitor/total?style=flat-square&color=0ea5e9)](https://github.com/oysterhyd/AGY-Monitor/releases)
[![Stars](https://img.shields.io/github/stars/oysterhyd/AGY-Monitor?style=flat-square&color=f59e0b)](https://github.com/oysterhyd/AGY-Monitor/stargazers)
[![License](https://img.shields.io/github/license/oysterhyd/AGY-Monitor?style=flat-square&color=3b82f6)](LICENSE)
[![Zero Dependencies](https://img.shields.io/badge/dependencies-0%20npm-10b981?style=flat-square)](#local-development)
[![Platforms](https://img.shields.io/badge/platforms-Windows%20%7C%20macOS%20%7C%20Linux-6366f1?style=flat-square)](#client-support)
[![LINUX DO](https://img.shields.io/badge/Community-LINUX%20DO-1f2937?style=flat-square&logo=linux&logoColor=white)](https://linux.do)

[简体中文](README.zh-CN.md) · English

[Why AGY Monitor](#why-agy-monitor) · [Live Screenshots](#live-screenshots) · [Features](#features) · [Installation](#installation) · [Local Development](#local-development) · [License](#acknowledgments--license)

<br />

<img src="assets/banner.png" alt="AGY Monitor — Apple Liquid Glass Telemetry for Antigravity" width="100%" />

<br />

[Latest Release](https://github.com/oysterhyd/AGY-Monitor/releases/latest) · [Download `usage-monitor.zip`](https://github.com/oysterhyd/AGY-Monitor/releases/latest/download/usage-monitor.zip) · [Changelog](CHANGELOG.md)

</div>

---

## Why AGY Monitor

When working inside Antigravity, two questions matter most: **how fast is the current turn performing** (throughput, TTFT, live cache hit, context pressure), and **how many tokens and estimated dollars have been spent today and over recent weeks**.

**AGY Monitor** combines pure local telemetry with a restrained **Apple Liquid Glass** visual system:

- **Apple Liquid Glass Craftsmanship (`v1.1.0`)**: Pure neutral high-translucency frosted glass surfaces with subtle meniscus refraction rims, cursor-tracking specular sheen, spring-eased segmented gliders, and calm monochrome KPI typography — semantic color is reserved strictly for live pulses, context channels, and threshold alerts.
- **Focused 3-Tab Interface**: Consolidated into **Live Monitor**, **Analytics**, and **Preferences** — removing subscription quota polling, account switching, quota reservation heuristics, cross-client session migration, and host UI translation injection.
- **Zero Account & Credential Surface**: Ships with no OAuth login flows and no PowerShell/DPAPI credential scripts. All metrics are read strictly from local Antigravity telemetry and trajectory caches.

---

## Live Screenshots

All four views below are real high-DPI captures of **AGY Monitor `v1.1.0`** running against live local Antigravity telemetry:

<table>
  <tr>
    <td align="center" width="50%">
      <img src="assets/screenshots/capsule-hover.png" alt="Style A Capsule and Liquid Glass Hover Card" width="100%" />
      <br />
      <b>Minimalist Capsule &amp; Hover Quick Card</b>
      <br />
      <sub>Borderless at rest, materializing a Liquid Glass pill on hover — instant 4-card snapshot &amp; 10-channel context bar</sub>
    </td>
    <td align="center" width="50%">
      <img src="assets/screenshots/popover-live.png" alt="Live Monitor Liquid Glass Popover" width="100%" />
      <br />
      <b>Live Monitor (Liquid Glass Popover)</b>
      <br />
      <sub>High-translucency floating glass shell with tabular KPI tiles, subordinate units, 10-channel context bar, and step details</sub>
    </td>
  </tr>
  <tr>
    <td align="center" width="50%">
      <img src="assets/screenshots/popover-analytics.png" alt="Usage Analytics Liquid Glass Popover" width="100%" />
      <br />
      <b>Usage Analytics</b>
      <br />
      <sub>4 calm monochrome KPIs, horizontal token composition legend below the 4-segment bar, and smooth Apple blue trend curve</sub>
    </td>
    <td align="center" width="50%">
      <img src="assets/screenshots/sidebar-live.png" alt="Auxiliary Sidebar and Standalone View" width="100%" />
      <br />
      <b>Auxiliary Sidebar / Standalone View</b>
      <br />
      <sub>Full-width live telemetry layout with crisp frosted sticky table headers and per-step diagnostics</sub>
    </td>
  </tr>
</table>

---

## Features

### 1. Style A Capsule & Liquid Glass Hover Preview
- **Non-Invasive Mounting**: Injects Shadow DOM overlays cleanly in memory over local CDP — **never modifies** the host `app.asar` bundle.
- **Uncluttered Single Capsule**: Borderless and native at rest, gliding into a frosted glass pill on hover (`Live Speed | TTFT | Live Cache Hit | Context Ring %`) with the noisy multi-session counter hidden. Hover for a 4-card snapshot (**Live Speed, TTFT, Live Cache, Step Cost**) and context bar; click to toggle the floating popover.

### 2. Live Monitor: Tabular KPI Tiles, 10-Channel Context & Step Table
- **4 Independent Glass KPI Tiles**: Displays generation speed (`tok/s`), first-token latency (`s`), cache hit rate (`%`), and cumulative session cost (`$`) with tabular numerals, subordinate baseline units, and minimalist vector icons.
- **macOS Storage-Style 10-Channel Context Bar**: Visualizes how context capacity is divided across model replies, tool outputs, user turns, subagent notices, compaction summaries, system prompts, system tools, MCP tools, skills, and user rules — with segment hover dimming, inline readout pill, subtle liquid shimmer sweep, and main/subagent switching.
- **Embedded Call Details**: Browse, sort, and filter per-step timing, latency waterfalls, anomaly tags, and compaction events beneath a frosted sticky table header, or export reports as multi-sheet `.xlsx` workbooks or Markdown.

### 3. Analytics: Trends, Full-Fit 6-Month Heatmap & Leaderboards
- **Preset & Custom Windows**: Inspect **Cycle**, **Today**, **24h**, **7d**, **14d**, **30d**, **All**, or custom date spans.
- **Horizontal Token Breakdown & 4-Segment Bar**: Input, cache read, and output totals sit horizontally below the proportional segment bar alongside 4 calm monochrome summary KPIs.
- **Full-Fit 6-Month Calendar Heatmap & Trend Curve**: Selecting **All** renders a 26-week daily activity heatmap scaled cleanly to the panel width with zero edge clipping; shorter windows display smooth cubic Bezier trend curves with peak callouts.
- **Multi-Dimensional Rankings**: Compare usage, estimated USD cost, cache hit %, speed, and TTFT across models, project workspaces, and sessions, with `.xlsx` and Markdown export support.

### 4. Streamlined Single-Page Preferences
- Configure language (`Auto` / `简体中文` / `English`), accent theme, font scale (`sm / md / lg / xl`), model name formatting (`4-neon-high`, `4-hydrogen-high`), mount mode (`Dual` / `Composer` / `Sidebar`), pricing catalog sync, update checks, and local cache rebuild on a single clean page.

---

## Client Support

| Client / Environment | Status Bar / Capsule | Monitor Panel | Offline Logs & SQLite | Modifies `app.asar` |
| :--- | :---: | :---: | :---: | :---: |
| **Antigravity 2.0 Desktop** | Titlebar / Composer | Hover Popover + Auxiliary Pane | Yes | No |
| **Antigravity IDE** | Titlebar / Composer | Capsule Popover | Yes | No |
| **Antigravity CLI (`agy`)** | Terminal `statusLine` | Standalone Web (`--port`) | Yes (SQLite + `.pbtxt`) | No |
| **SSH Remote / Headless** | Isolated per endpoint | Popover / `--token` Web UI | Yes | No |

---

## Installation

> [!IMPORTANT]
> Keep the installed directory named **`usage-monitor`**. No `npm install` step is needed.

### Option 1: Download Release Archive (Recommended)

Download [`usage-monitor.zip`](https://github.com/oysterhyd/AGY-Monitor/releases/latest/download/usage-monitor.zip) from [Releases](https://github.com/oysterhyd/AGY-Monitor/releases/latest) and extract it into `~/.gemini/config/plugins/` so the resulting directory is `~/.gemini/config/plugins/usage-monitor`.

<details>
<summary>Windows PowerShell one-liner</summary>

```powershell
$pluginsDir = "$env:USERPROFILE\.gemini\config\plugins"
New-Item -ItemType Directory -Path $pluginsDir -Force | Out-Null
Invoke-WebRequest -Uri "https://github.com/oysterhyd/AGY-Monitor/releases/latest/download/usage-monitor.zip" -OutFile "$env:TEMP\usage-monitor.zip"
Expand-Archive -Path "$env:TEMP\usage-monitor.zip" -DestinationPath $pluginsDir -Force
```

</details>

### Option 2: Git Clone

```powershell
# Windows (PowerShell)
git clone --filter=blob:none --single-branch https://github.com/oysterhyd/AGY-Monitor.git "$env:USERPROFILE\.gemini\config\plugins\usage-monitor"
```

```bash
# macOS / Linux
git clone --filter=blob:none --single-branch https://github.com/oysterhyd/AGY-Monitor.git ~/.gemini/config/plugins/usage-monitor
```

### Enable & Standalone Web Mode

1. Open **Customizations → Installed** in Antigravity and enable **AGY Monitor** (`usage-monitor`).
2. For **Antigravity IDE**, restart the IDE once after enabling to mount the titlebar capsule.
3. For headless/remote environments, launch the built-in standalone server (non-loopback bindings require `--token <secret>` or `USAGE_MONITOR_STANDALONE_TOKEN`):

```bash
node ~/.gemini/config/plugins/usage-monitor/sidecars/panel/standalone.mjs --port 8787
```

Settings and local trajectory caches persist under `~/.gemini/antigravity/sidecar_data/usage-monitor/`.

---

## Local Development

Both backend and frontend use pure Node.js ESM (Node.js 22.5+ recommended for built-in `node:sqlite`) and a lightweight custom reactive UI runtime (`defineComponent` + incremental DOM patching with Shadow DOM isolation) — **zero external npm dependencies**:

```bash
cd sidecars/panel

# Rebuild app.js and styles.css after editing src/
npm run build

# Run full unit & integration test suite (241 tests)
npm test

# Package clean runtime archive (dist/usage-monitor.zip)
npm run pack:release
```

---

## Acknowledgments & License

- **Upstream Attribution**: Built upon [infinitex233/antigravity-usage-monitor](https://github.com/infinitex233/antigravity-usage-monitor) and [yuhuan-dev/antigravity-usage-monitor](https://github.com/yuhuan-dev/antigravity-usage-monitor). Huge thanks to the upstream authors for the foundational telemetry collector, protobuf/SQLite readers, and overlay bridge architecture.
- **Visual Inspiration**: Apple Liquid Glass visual language inspired by [`oysterhyd/antigravity-monitor`](https://github.com/oysterhyd/antigravity-monitor).
- **Community**: Thanks to the [LINUX DO](https://linux.do) community for providing an open and welcoming space for technical discussion and feedback.
- **License**: Distributed under the [GNU General Public License v3.0](LICENSE).
