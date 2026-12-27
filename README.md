# Hub Metric Graphing for Hubitat Elevation

**Hub Metric Graphing** (`rcHubMetricGraph`) lets you monitor your **Hubitat Elevation** hub's health, memory, CPU, database growth, network quality, and system events over time—directly on your hub with no external servers required. Build customizable interactive or crisp `2x` HiDPI SVG graphs and embed them into any dashboard using a simple shortlink or custom URL parameters.

![Hub Metric Graphing Interactive Fullscreen Dashboard](docs/images/child-graph-fullscreen.png)

---

## Documentation & Page Guides

| Guide | What It Covers |
| :--- | :--- |
| **[Main Dashboard](docs/main-page.md)** | Top action bar (`?` Quick Guide, File Manager shortcut, Configure gear), 3 KPI cards with one-click gauge pause/resume toggle and weekly `KB` storage estimate, Graph Management (default `All metrics` + custom Graphs), A–Z sortable Live Values table, and File Management (JSON/CSV export & import with `°F → °C` normalization, `Import Events Retroactively`, and storage reset). |
| **[Child Graphs & Dashboard Embedding](docs/child-graphs.md)** | Child Graph editor & 6 live-pill accordions, all 12 General Settings, `⠿` drag-to-reorder in list or directly inside Preview, categorized Event Annotations (Backups, Hub Modes, Network, Radios, System), synchronized crosshairs, zoom/pan, and full Shortlink vs. URL-parameter reference (`annotation`, `annVis`, `annColors`, `annLabels`). |
| **[Configuration & Collection Settings](docs/configuration.md)** | UI2 back-arrow navigation and 5 collapsible accordions with live summary pills: Collection & Retention (up to `3,650` days), 12-metric UI2 picker (`5 min. CPU Average` through `Total Java`), Graph accordion memory, OAuth token rotation, and 30-minute auto-off debug logging. |

---

## Key Features

1. **Catching Hub Slowdowns & Memory Leaks Before Crashes**
   Hubitat shows instantaneous hub diagnostics (free OS memory, JVM heap, CPU load), but provides no built-in historical charts. Gradual Free OS memory decay, JVM heap pressure, H2 database growth, or thermal spikes often go unnoticed until automations lag or the hub becomes unresponsive.
2. **Correlating Performance Changes with Hub Events ("Why Did My Memory Drop?")**
   Raw numbers alone rarely explain *what* triggered a shift in CPU, memory, or latency. Hub Metric Graphing automatically embeds vertical event annotations onto your timelines whenever a hub reboot, firmware upgrade, cloud/local backup, network interface change, Zigbee/Z-Wave/Matter radio state change, or Location Mode transition occurs—and can even backfill past hub events retroactively.
3. **Zero External Servers & Zero Database Bloat**
   Traditional graphing setups require maintaining external hardware (Raspberry Pi, NAS, InfluxDB, or Grafana), while storing history inside hub app state or virtual devices bloats the hub database and slows down backups. Hub Metric Graphing runs 100% locally on your hub and stores up to **10 years (3,650 days)** of compact daily history (~10 KB/day) without touching your hub database.
4. **Drop-In Dashboard & Wall-Tablet Visualization**
   Starts ready out of the box with an automatic **`All metrics`** Graph and lets you build unlimited custom **Graphs**—each providing both an interactive **Fullscreen** page and a responsive **SVG** view, configurable via a permanent **Shortlink** or dynamic **URL query parameters** for Hubitat Dashboards, SharpTools, HD+, ActionTiles, or wall tablets.

---

## Tracked Hub Metrics & Event Annotations

### Tracked Hub Metrics (12 Built-In Telemetry Streams)

All 12 hub health and LAN quality metrics are enabled by default and can be toggled individually in **[Configuration & Collection Settings](docs/configuration.md)**:

- **Compute, Thermal & Uptime**: `5 min. CPU Average (%)`, `Hub Temperature (°C / °F)`, and `Hub Uptime (Seconds)`
- **OS & JVM Memory**: `Free OS (MB)`, `Free Java (MB)`, `Total Java (MB)`, and `Direct Java (MB)`
- **Database & Flash Storage**: `Database Size (MB)` and `Local Storage Utilization (MB)`
- **LAN Gateway Network Quality**: `Gateway Ping Latency (ms)`, `Gateway Ping Jitter (ms)`, and `Gateway Packet Loss (%)`

### Automatic System Event Annotations

The parent app subscribes to hub location events and monitors internal hub/radio state changes, embedding timestamped event markers directly into the metric stream (customizable per Graph across **5 alphabetical categories** in **[Child Graphs](docs/child-graphs.md#c-event-annotations-5-alphabetical-categories)**):

- **Backups**: Cloud Backups (`backup`), Cloud Backup Failures (`backup_fail`), and Local Backups (`local_backup`).
- **Hub Modes**: Dynamic annotations for all configured Hubitat Location Modes (`mode = Day`, `mode = Night`, `mode = Away`, etc., sorted `A–Z, æ, ø, å`).
- **Network**: Ethernet connected/disconnected (`eth_on`, `eth_off`) and Wi-Fi enabled/disabled (`wifi_on`, `wifi_off`).
- **Radios**: Matter online/offline (`matter_on`, `matter_off`), Zigbee radio on/off (`zigbee_on`, `zigbee_off`), and Z-Wave radio on/off (`zwave_on`, `zwave_off`).
- **System**: Firmware Updates with version number (`update`) and Hub Reboots (`reboot`).

---

## How It Works

### 1. Data Collection & RAM Write Buffer
- **1-Minute Sampling**: Every minute (`0 * * ? * *`), the parent app queries internal hub diagnostic endpoints (`127.0.0.1:8080`) and optional gateway ICMP ping statistics with short-lived in-memory response caching (`MEMORY_CACHE`) to avoid redundant loopback calls.
- **Batched Flash Writes**: Instead of rewriting a file on flash storage every 60 seconds, new JSON Lines samples are queued in a thread-safe in-memory buffer (`WRITE_BUFFER`) and flushed to today's active file (`rc_hub_metrics_YYYY-MM-DD.json`) every **5 minutes** (and immediately before configuration saves, exports, or nightly maintenance).
- **Live Pending Merge**: Whenever you open a preview, fullscreen chart, or SVG endpoint, buffered in-RAM samples from the current 5-minute window are merged seamlessly on the fly so graphs are always up to the latest minute.

### 2. Nightly Columnar Delta v2 + GZIP Compression & Retention
- At **00:02 local hub time** (`nightlyGzipCleanup`), any completed prior-day `.json` file is transformed into a compact **Columnar Delta v2** structure (scaled integer deltas per metric array) and compressed with `GZIPOutputStream` into `rc_hub_metrics_YYYY-MM-DD.json.gz`, after which the uncompressed daily file is removed.
- Files older than your configured **Data Retention** period (default **365 days**, configurable up to **3,650 days / 10 years**) are automatically purged.

### 3. Modular Architecture, O(N) Columnar Downsampling & Endpoint Security
- **Modular Apps & Libraries**: Split cleanly across 2 apps (`Hub Metric Graphing` and `Hub Metric Graphing Graph`) and 6 `#include` libraries (`DashboardUI`, `PageUI`, `Storage`, `ViewChartUI`, `ViewEditorHTML`, `ViewEditorInit`) for fast compilation, automatic first-open install persistence (including the default `All metrics` Graph), and prewarmed immutable CSS/JS asset bundles.
- **Direct `O(N)` Columnar Downsampling & Parallel `/api/filesBatch` Prefetch**: Multi-week and multi-month views launch a **parallel `/api/filesBatch` prefetch** during page boot while running **direct `O(N)` columnar downsampling** (`5m`/`15m`/`60m`) straight across Columnar Delta v2 metric arrays without inflating intermediate row Maps. Combined with 45-day raw and 90-entry pre-downsampled server RAM caches, immutable HTTP caching on versioned CSS/JS bundles and completed daily archives, a **browser IndexedDB day cache** (invalidated automatically via `dataRevision` on import, backfill, or clear), and progressive Chart.js canvas reuse, multi-month charts open and redraw almost instantaneously.
- **Parent & Child Graph Isolation**: Each saved Graph is an independent child app with its own isolated OAuth `access_token` and `editor_key`, interactive Chart.js editor/fullscreen endpoint, and `2x` HiDPI SVG export endpoint.
- **Hardened Security, Reverse-Proxy Support & Log Hygiene**: Enforces constant-time OAuth validation (`MessageDigest.isEqual`) with `403` `editor_key` privilege separation on mutating routes, origin/subpath-relative URL resolution for HTTPS and reverse proxies, Subresource Integrity (`SRI` SHA-384 hashes) on CDN scripts, `same-origin` referrer policy, CSV formula-injection escaping, strict filename/parameter allowlists, a 20 MB GZIP decompression ceiling, and automatic credential redaction in logs (with 30-minute debug log auto-shutoff).

---

## Hub Footprint, Memory & Storage

| Resource | Footprint & Bounds |
| :--- | :--- |
| **Code & HPM Bundle Size** | `2` Apps (Parent + Child Graph) + `6` `#include` Libraries — **`594 KB`** Groovy source (`10,647` lines; **`~106 KB`** compressed HPM library `.zip`) |
| **File Manager Disk Storage** | **`~8–12 KB/day` (`~50–80 KB/week`, `~3–4 MB/year`)** collecting all `12` hub metrics at full `1`-minute resolution in daily GZIP Columnar Delta v2 archives (`rc_hub_metrics_YYYY-MM-DD.json.gz`; today's live append file compresses nightly at `00:02`), with `365`-day default retention (`1–3,650` days) and a `20 MB` GZIP safety cap |
| **App `state` & Steady-State RAM** | **`~6–15 KB`** Parent `state` + **`~3–6 KB`** per Child Graph `state` (`0` virtual drivers required; zero time-series points in Hubitat's app database). *Platform compile note:* HPM install/update expands committed JVM memory (`freeOSMemory`) by `~18–28 MB` during `groovyc` compilation |
| **Background CPU & Flash Wear** | Non-blocking `asynchttpGet` diagnostic reads + **`5-minute` RAM write batching** (up to `288` flash writes/day instead of `1,440`) |

---

## Installation

### Via Hubitat Package Manager (Recommended)
1. Open **Hubitat Package Manager (HPM)** on your hub.
2. Search for **Hub Metric Graphing** (via **Search by Keywords** or **Browse by Tags**), or select **Install** -> **From a URL** and paste:
   ```text
   https://raw.githubusercontent.com/rcconsult-hubitat/Hub_Metric_Graphing/main/packageManifest.json
   ```
3. Follow the prompts. HPM will install the **6 required libraries** plus both **Hub Metric Graphing** and **Hub Metric Graphing Graph**, and enable **OAuth** on both apps automatically.
4. Go to **Apps** -> **Add User App** -> **Hub Metric Graphing** (installs immediately on open and creates a ready-to-use **All metrics** Graph), then explore **[Main Dashboard](docs/main-page.md)**, **[Child Graphs](docs/child-graphs.md)**, and **[Configuration & Collection Settings](docs/configuration.md)**.

### Manual Installation
1. In Hubitat **Developer Tools -> Libraries Code**, click **New Library** and save all **6 required libraries** first: `HubMetricGraphingDashboardUI.groovy`, `HubMetricGraphingPageUI.groovy`, `HubMetricGraphingStorage.groovy`, `HubMetricGraphingViewChartUI.groovy`, `HubMetricGraphingViewEditorHTML.groovy`, and `HubMetricGraphingViewEditorInit.groovy`.
2. In **Developer Tools -> Apps Code**, click **New App**, import or paste `Hub_Metric_Graphing.groovy`, click **Save**, then click **OAuth** -> **Enable OAuth in App** -> **Update**.
3. Click **New App** again, import or paste `Hub_Metric_Graphing_Graph.groovy`, click **Save**, then click **OAuth** -> **Enable OAuth in App** -> **Update**.
4. Go to **Apps** -> **Add User App** -> **Hub Metric Graphing**.

---

## Configuration Reference

See **[Configuration & Collection Settings](docs/configuration.md)** for full details on each collapsible section and live summary badge:

| Section | Setting | Default | Description |
| :--- | :--- | :--- | :--- |
| **1. Collection and Retention** | `Enable Data Collection` | `Enabled` | Master switch for background 1-minute hub diagnostic sampling and system/radio/mode event capture. |
| **1. Collection and Retention** | `Poll Interval` | `1 Minute` *(fixed)* | Fixed 1-minute resolution (~10 KB/day compressed), buffered in RAM and flushed to flash storage every 5 minutes. |
| **1. Collection and Retention** | `Data Retention (Days)` | `365` | Days (`1`–`3,650`, up to 10 years) of compressed `.json.gz` daily metric archives kept before nightly `00:02` cleanup. |
| **2. Metrics to Collect** | `12-Metric UI2 Picker` | All 12 `Enabled` | Toggle recording across all 12 alphabetical hub health, memory, storage, and LAN gateway ping metrics (skips ICMP ping when all 3 gateway metrics are off). |
| **3. Graphs** | `Remember Expanded/Collapsed Accordions` | `Enabled` | Remembers which settings accordions were left expanded or collapsed per child Graph (when off, opens with `Preview` only). |
| **4. Security & OAuth Token** | `Regenerate OAuth Token` | — | Revokes and rotates fresh OAuth `access_token`s and internal `editor_key`s across both the parent app and all child Graphs. |
| **5. Logging** | `Enable Debug Logging` | `Disabled` | Enables verbose diagnostic trace logging (with automatic credential redaction) that automatically turns off after 30 minutes. |

---

## Troubleshooting, Upgrades & Data Preservation

- **In-Place HPM Upgrades**: Updating via Hubitat Package Manager preserves all Child Metric Graphs, collection intervals, annotation preferences, OAuth dashboard shortlinks, and daily File Manager archives automatically. See [CHANGELOG.md](CHANGELOG.md) for release history.
- **Uninstallation & Data Preservation**: Removing the app tears down Child Graphs, unschedules polling/flush jobs, unsubscribes system events, and clears static caches and `state` while **intentionally leaving `rc_hub_metrics_*.json` / `.json.gz` archives intact in Hubitat File Manager** so historical hub telemetry is never lost (delete manually in **Settings → File Manager** only if you want to remove old archives).
- **Event Annotations & Hub Login Security / TLS**: System/mode/backup/radio event annotations are captured live from the moment collection is enabled (non-retroactive prior to first install). Standalone `/fullscreen` and `/svg` endpoints work seamlessly over both `http://` and `https://` and with Hub Login Security enabled or disabled.

---

## Repository Policy

This repository is a read-only release mirror maintained from the author's local workspace for **Hubitat Package Manager (HPM)** distribution. External Pull Requests and GitHub Issues are disabled.

## License

Released under the [MIT License](LICENSE).
