<p align="center">
  <img src="./resources/icon.png" alt="Modbus Studio" width="160" />
</p>

<h1 align="center">Modbus Studio</h1>

<p align="center">
  <strong>Modbus TCP, RTU &amp; RTU-over-TCP client, multi-unit simulator, field scanner, trend diagnostics, and OPC DA/UA gateway in one local Windows workbench.</strong>
</p>

<p align="center">
  <a href="https://startautomation.com.br/en/modbus-studio/"><img src="https://img.shields.io/badge/Version-v1.8.0-006f98?style=flat-square" alt="Version v1.8.0" /></a>
  <a href="https://startautomation.com.br/en/modbus-studio/#download"><img src="https://img.shields.io/badge/Platform-Windows%20x64-1f2937?style=flat-square" alt="Windows x64" /></a>
  <a href="LICENSE"><img src="https://img.shields.io/badge/License-MIT-16a34a?style=flat-square" alt="MIT License" /></a>
  <a href="https://startautomation.com.br/en/modbus-studio/#walkthroughs"><img src="https://img.shields.io/badge/Walkthroughs-9%20Video%20Guides-0284c7?style=flat-square" alt="9 Video Guides" /></a>
</p>

<p align="center">
  <a href="https://startautomation.com.br/en/modbus-studio/"><strong>Official Product Page (English)</strong></a> ·
  <a href="https://startautomation.com.br/modbus-studio/"><strong>Página Oficial (Português)</strong></a> ·
  <a href="https://startautomation.com.br/en/modbus-studio/#walkthroughs"><strong>Walkthrough Videos</strong></a> ·
  <a href="https://github.com/Codyte/Modbus-Studio/releases/latest"><strong>GitHub Releases</strong></a>
</p>

---

**100% Free, Local-First & MIT Open-Source** — no sign-up, no cloud dependency, and no telemetry.  
This repository publishes official installers and releases; the application source is maintained separately.

## Download (v1.8.0)

| Artifact | Platform | Link |
| --- | --- | --- |
| **Windows Installer** | Windows 10 / 11 (x64) | [`modbus-studio-1.8.0-x64-setup.exe`](https://startautomation.com.br/modbus-studio/downloads/modbus-studio-1.8.0-x64-setup.exe) |
| **Checksums** | SHA-256 | [`SHA256SUMS`](https://startautomation.com.br/modbus-studio/downloads/SHA256SUMS) |
| **All Releases** | GitHub | [Latest Release](https://github.com/Codyte/Modbus-Studio/releases/latest) · [Release History](https://github.com/Codyte/Modbus-Studio/releases) |

- **Expected SHA-256 (`modbus-studio-1.8.0-x64-setup.exe`):**  
  `deab1a8da3a3f39b6de7f3b4378447e86b93bec5eb7840d211b3659407fc7e6b`
- **Auto-Updates:** Installed Windows builds check the official START HTTPS feed (`https://startautomation.com.br/modbus-studio/downloads/latest.yml`) with no embedded tokens and display an update indicator on the Home screen when a new version is ready.

### Verify Integrity & SmartScreen

The public installer is currently **unsigned** (no commercial Authenticode code-signing certificate yet). Verify the SHA-256 hash in PowerShell before running:

```powershell
(Get-FileHash .\modbus-studio-1.8.0-x64-setup.exe -Algorithm SHA256).Hash
```

Compare the output with `deab1a8da3a3f39b6de7f3b4378447e86b93bec5eb7840d211b3659407fc7e6b` or the official [`SHA256SUMS`](https://startautomation.com.br/modbus-studio/downloads/SHA256SUMS) file.  
When Windows SmartScreen prompts, click **More info** → **Run anyway**.

## Highlights in v1.8.0

- **New in v1.8.0 — Smart IP Scanner, Deterministic Server Scenarios, RTU Timing & Binary Hardening:** Physical LAN NIC ranking with `.1–.254` defaults and automatic end-IP completion; deterministic server scenario JSON (`sine`/`ramp`/`random` generators + `responseRules`) via UI, IPC, and Local API/MCP; RTU timing metrics (`interFrameGapMs`, T3.5 violations, retries, timeouts) in the UI and `get_connection_health`; plus V8 bytecode (`.jsc`), Electron Fuses, and hardened `OpcDaBridge` sidecar.

- **Modbus TCP, RTU & RTU-over-TCP Client & Server:** Run up to 16 concurrent client device tabs alongside Multi-Unit servers (Unit IDs `0–255`), sine/ramp/clock generators, an interactive Bitmap panel, Excel/CSV paste (`Ctrl+V`), and Exception `02` toggling for empty addresses.
- **Split View & Safe Field Operations:** Place Client and Server side by side over `127.0.0.1` to validate register maps before going on-site, backed by 1.5 s Value Flash, Connection Health metrics, 5-minute **Safe Write** arming, and a filterable TX/RX frame log.
- **Full Data Decoding & Spreadsheet Grid:** Decode `int16/32/64`, `uint16/32/64`, `float`, `double`, UTF-8, Bitmap, Unix, and IEC 870-5 timestamps with per-register `ABCD`/`CDAB`/`BADC`/`DCBA` word order, unified All-Types view, Fill Handle, `Ctrl+G`/`Ctrl+F`, 100-step Undo/Redo, engineering units, and min/max limits.
- **Network/Unit Scanner & Industrial Device Profiles:** Sweep IPv4 ranges, serial COM ports, and Unit IDs (`1–247`) with tunable timeouts, query FC43 device identity, inspect traffic with Passive Monitor, and apply 6 shipped profiles (WEG CFW500/700, Schneider iEM3000, Siemens SINAMICS V20/G120, ABB ACS580/880, SunSpec, Eastron SDM630) or save your own portable `.mbsproj.json` projects.
- **Watchlist, Live Trend, Snapshot Compare & Commissioning Report:** Pin up to 8 signals to a 600-sample live Trend chart with out-of-range limit flagging and CSV export, compare up to 20 named before/after Snapshots, and export a Commissioning Report including full write history.
- **OPC DA (COM x86) & OPC UA Workspace + OPC → Modbus Gateway:** Browse local Windows OPC DA COM servers and cross-platform OPC UA endpoints in one unified workspace, monitor tags in a watchlist with Safe Write, and bridge live OPC values directly into built-in Modbus server registers.
- **Loopback Local API & MCP Bridge for AI Agents:** Opt-in local API on `127.0.0.1` (256-bit Bearer token) and zero-dependency MCP server (`stdio` and Streamable HTTP `/mcp`) for AI coding/engineering agents — **Read-Only by default**, with UI Safe Write gating any write.

## Walkthrough Video Guides

Watch the **35 s Feature Tour** and all **9 zero-to-hero workflows** on the product page (**[EN Walkthroughs](https://startautomation.com.br/en/modbus-studio/#walkthroughs)** · **[Vídeos em Português](https://startautomation.com.br/modbus-studio/#walkthroughs)**) or open each MP4 directly:

<p align="center">
  <a href="https://startautomation.com.br/modbus-studio/downloads/media/ep00-overview.mp4">
    <img src="https://startautomation.com.br/modbus-studio/downloads/media/ep00-overview-poster.png" alt="Modbus Studio Feature Tour (35s)" width="760" />
  </a>
</p>

| # | Episode | Duration | Video | What it covers |
| --- | --- | --- | --- | --- |
| 00 | **Feature Tour** | 35 s | [Watch MP4](https://startautomation.com.br/modbus-studio/downloads/media/ep00-overview.mp4) | Fast highlight tour across Server, Client, Discovery, Trends, OPC DA/UA & Local MCP. |
| 01 | **Server Quickstart** | 33 s | [Watch MP4](https://startautomation.com.br/modbus-studio/downloads/media/ep01-server-quickstart.mp4) | Launch a Modbus TCP Server on port 502 with Coils, DI, HR & IR, live FLOAT generators, and station naming. |
| 02 | **Multi-Unit & Excel** | 24 s | [Watch MP4](https://startautomation.com.br/modbus-studio/downloads/media/ep02-server-advanced.mp4) | Inline value edits, Unit IDs (`0–255`), Bitmap bit toggles, Excel/CSV paste (`Ctrl+V`), JSON save, and RTU serial mode. |
| 03 | **Client & Safe Write** | 26 s | [Watch MP4](https://startautomation.com.br/modbus-studio/downloads/media/ep03-client-splitview.mp4) | Connect TCP client to `127.0.0.1:502`, live polling with Value Flash, Connection Health, Safe Write arming, and TX/RX log. |
| 04 | **Types & Grid** | 20 s | [Watch MP4](https://startautomation.com.br/modbus-studio/downloads/media/ep04-client-grid-types.mp4) | Paste register maps with units & min/max limits, per-register endianness (`CDAB`), Fill Handle, `Ctrl+Z`/`Ctrl+F`, and All-Types view. |
| 05 | **Discovery & Profiles** | 22 s | [Watch MP4](https://startautomation.com.br/modbus-studio/downloads/media/ep05-discovery-profiles.mp4) | Register scan, Unit ID sweep (`1–247`), FC43 device identity, 1-click profile apply, and localhost IP Scanner. |
| 06 | **Trend & Report** | 28 s | [Watch MP4](https://startautomation.com.br/modbus-studio/downloads/media/ep06-watchlist-trend-report.mp4) | Pin signals to the live Trend chart, flag limit alarms, compare before/after Snapshots, and export HTML Commissioning Report. |
| 07 | **OPC DA/UA & Gateway** | 21 s | [Watch MP4](https://startautomation.com.br/modbus-studio/downloads/media/ep07-opc-da-ua-gateway.mp4) | Browse OPC DA (Windows COM x86) and OPC UA nodes lazily, watch tags with Safe Write, and mirror live values via the OPC → Modbus Gateway. |
| 08 | **Local API & MCP** | 14 s | [Watch MP4](https://startautomation.com.br/modbus-studio/downloads/media/ep08-local-api-mcp.mp4) | Enable the `127.0.0.1` Local API with 256-bit Bearer auth and connect AI agents over MCP (`stdio` / HTTP) with Read-Only default + Safe Write. |
| 09 | **Complete Field E2E** | 2m 42s | [Watch MP4](https://startautomation.com.br/modbus-studio/downloads/media/ep09-field-e2e-complete.mp4) | Full continuous workflow from zero (1440×900): Local API & MCP → Server simulator → Home → Client & all tools → IP Scanner → OPC DA/UA Gateway. |

## License & Ecosystem

Modbus Studio is 100% free and distributed under the **MIT License** — see [LICENSE](LICENSE). Based on the open-source [Modbux](https://github.com/ploxc/modbux) project by Jens De Ketelaere and maintained for industrial commissioning workflows by START Automação Industrial.

Automating PLC, HMI, CAD, or BIM engineering workflows with AI agents as well? Explore [START's engineering CLIs](https://startautomation.com.br/produtos/) and [awesome-plc-skills](https://github.com/Codyte/awesome-plc-skills) — a curated index of AI agent skills, deterministic CLIs, MCP bridges, and protocol gateways for PLC, HMI, and industrial automation engineering.
