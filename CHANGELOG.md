# Changelog

All notable changes to **AGY Monitor** are documented in this file.

## [1.1.0] - 2026-11

### Highlights
- **Apple Liquid Glass Redesign**: Introduced pure neutral high-translucency frosted glass material tokens and styling with meniscus refraction rims, cursor-tracking specular sheen, and spring-eased transitions across the side panel, floating popover, and hover cards.
- **Refined KPI & Context Visuals**: Separated subordinate units (`tok/s`, `s`) from primary tabular numerals on the 4 live KPI tiles, added a minimalist `$` icon for cost, and upgraded the context window bar with segment hover dimming, inline readout pill, and liquid shimmer sweep.
- **Cleaner Titlebar / Composer Capsule**: Adopted borderless-at-rest glass-on-hover capsule styling (Style A) and permanently hid the multi-session counter pill (`0 运行中`).
- **Pure Decode TPS (`MEASUREMENT_VERSION = 5`)**: Switched per-step and weighted-average speed calculations from end-to-end duration to pure decode duration (`max(totalDuration - TTFT, 50ms)`), excluding TTFT prefill/queue time so speed reflects true model output throughput and automatically recalculates cached trajectories.
- **2×2 Four-Metric Step Trend & 3-Way View Switch**: Added a compact **Dots / Curve / List** switcher in the step details header with synchronized 2×2 dot-matrix and smooth Bezier curves for Speed, TTFT, Cache %, and Cost, silent median-anchored P85 outlier soft-capping, dynamic cache scaling, and inline header scrub readout.
- **Crystal Glass Polish & Pixel-Symmetric Layout**: Tuned floating overlay backdrop blur and card translucency for crisp real-window refraction, kept secondary popovers/menus/tooltips high-opacity frosted for readability across all 3 tabs, made floating popover height adapt cleanly to content without bottom gaps, and aligned card gutters symmetrically with the top bar.
- **Layout & Layering Fixes**: Aligned the usage analytics token breakdown horizontally below the 4-segment bar, fixed dropdown/calendar/tooltip stacking contexts, prevented range header overlap, and added frosted sticky headers to the steps table.

## [1.0.0] - 2026-11

### Highlights
- **Focused 3-Tab Interface**: Streamlined navigation into **Live Monitor**, **Analytics**, and **Preferences**, embedding the call-details table directly beneath the session summary and context composition cards.
- **Topbar Capsule & Hover Quick Card**: Displays `Live Speed | TTFT | Live Cache Hit | Context %` in the titlebar capsule and `Live Speed | TTFT | Live Cache | Step Cost` on hover, with subscription quota widgets removed.
- **Refined Usage Analytics**: Added **24h** window preset, full-width adaptive **6-month (26-week)** calendar heatmap in **All** mode without horizontal clipping, color-coded token legend dots, and version-first compact model identifiers (e.g., `4-neon-high`, `4-hydrogen-high`).
- **Streamlined Security & Privacy Surface**: Removed OAuth account switching, PowerShell/DPAPI credential scripts, quota reservation heuristics, cross-client session migration, and host UI translation injection so runtime code stays strictly scoped to local telemetry.
- **Independent Versioning & Selective Pricing Sync**: Anchored releases and update checks to `infinitex233/antigravity-usage-monitor` starting at `v1.0.0`, paired with a manual GitHub Actions workflow to selectively pull upstream public pricing data.
