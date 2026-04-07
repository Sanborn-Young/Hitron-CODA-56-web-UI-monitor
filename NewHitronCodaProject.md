# Hitron CODA Modem Monitor — Project Architecture


## Project Overview

A Streamlit-based dashboard to monitor a Hitron CODA-4589 cable modem's DOCSIS 3.0 and 3.1 channels, signal levels, FEC error rates, and system health. Runs as a Docker container, polls the modem's JSON API on a safe interval, stores history in SQLite, and provides trend charts and alerting.

This replaces a failed attempt to use the `csmarshall/netdata-plugin-hitron-coda56-cable-modem` Netdata plugin, which had persistent chart-creation bugs in its python.d framework integration.


## Network Topology

```
[Docker Host PC]                    [Asus RT-AC88U Router]              [Hitron CODA Modem]
 192.168.1.x (WiFi/LAN)             LAN: 192.168.1.1                   192.168.100.1:443
 Docker: 172.19.0.x                  WAN: <public-ip>                    (HTTPS only)
                                     Virtual: 192.168.100.2 (eth0:1)

 Container → 192.168.1.1:8443 ──DNAT──→ 192.168.100.1:443
                                SNAT (source rewritten to 192.168.100.2)
```

No `extra_hosts` mapping is needed — `192.168.1.1` is the router's LAN IP, directly reachable from any container on the default bridge network via Docker Desktop's NAT.


## Modem API Summary

All endpoints are at `https://192.168.1.1:8443/data/<endpoint>` from the container's perspective. All return JSON via unauthenticated HTTPS GET. The modem uses a self-signed certificate — TLS verification must be disabled (`verify=False`).

### 8 Verified Working Endpoints

**Core endpoints** (determine modem health for backoff logic):

| Endpoint | Returns |
|----------|---------|
| `getSysInfo.asp` | System info: `hwVersion`, `swVersion`, `rfMac`, `systemUptime` |
| `usinfo.asp` | DOCSIS 3.0 SC-QAM upstream: ATDMA channels with frequency, power, modulation (channel count is ISP-provisioned; was 2, increased to 4 after Xfinity tech visit 2026-04) |
| `dsinfo.asp` | DOCSIS 3.0 SC-QAM downstream: 32 channels with power, SNR, FEC counters (`correcteds`, `uncorrect`, `dsoctets`) |
| `usofdminfo.asp` | DOCSIS 3.1 OFDMA upstream: 1 active channel (OPERATE) + 1 disabled, with power, bandwidth, attenuation. **Fields have leading whitespace.** |
| `dsofdminfo.asp` | DOCSIS 3.1 OFDM downstream: 2 channels with power, SNR, lock status, FEC counters. **`Subcarr0freqFreq` has leading spaces.** |

**Supplemental endpoints** (failures here do not trigger backoff):

| Endpoint | Returns |
|----------|---------|
| `getCMInit.asp` | CM initialization steps, all should show "Success" |
| `getLinkStatus.asp` | Ethernet link: Up/Down, speed, duplex |
| `getCmDocsisWan.asp` | DOCSIS config file name, network access status, CM IPv6 address |

### Endpoints NOT Available

These were tested and confirmed non-functional on firmware 7.3.5.3.2b1. Do not include them:

- `getRouterStatus.asp` — vestigial from gateway mode; modem runs as bridge behind external router
- `getNetworkType.asp` — same; router functions not active on this firmware
- `getEventLog.asp` / `getDocsisLog.asp` — not exposed via unauthenticated API; event logs require authenticated GUI access
- `getLanPortStatus.asp`, `getMulticastFilter.asp`, `getWanInfo.asp` — return 404
- `getConnectInfo.asp` — returns empty array

### Key Data Parsing Notes

- **SC-QAM downstream `modulation` field**: returns a numeric code string, not a name. Map: `"2"` → QAM64, `"3"` → QAM256, `"4"` → QAM1024.
- **SC-QAM upstream `modtype` field**: returns a human-readable string like `"64QAM"`. No mapping needed.
- **OFDMA upstream fields** (`state`, `digAtten`, `repPower`, etc.): contain leading whitespace. Must `.strip()` before parsing.
- **OFDM downstream `Subcarr0freqFreq`**: contains a leading space. Must `.strip()` before parsing.
- **All frequency fields**: values in Hz as strings. Divide by 1,000,000 for MHz display.
- **FEC counters** (`correcteds`, `uncorrect`, `dsoctets`): cumulative integers as strings. Track deltas over time to compute error rates. Nonzero `uncorrect` indicates actual data loss.
- **System info fields**: the modem uses `hwVersion`/`swVersion`/`rfMac`/`systemUptime` — NOT `modelName`/`firmwareVersion`/`macAddr`/`sysUptime`. Several fields (`wanIp`, `WRecPkt`, `WSendPkt`, `lanIp`, `LRecPkt`, `LSendPkt`) return `"TODO"`.


## Critical Operational Constraint: Modem Fragility

The Hitron CODA modem's web server is easily overwhelmed by HTTPS requests. When overwhelmed, it stops responding entirely and requires a **physical power cycle** (unplug, wait 10 seconds, replug, wait 3–5 minutes).

### Polling Rules

- **Minimum 300-second (5-minute) poll interval**
- Poll endpoints **sequentially**, never in parallel
- Add a **2-second delay between individual endpoint requests**
- A full cycle of 8 endpoints takes ~16 seconds of active requests within a 300-second cycle
- **Backoff on failure**: only trigger backoff when ALL core endpoints fail (modem truly down). Non-critical endpoint failures are logged but do not change the poll interval.
- Use exponential backoff: `min(60 * consecutive_failures, 600)` seconds
- **Never retry immediately** after a failure


## Architecture

```
hitron-monitor/
├── docker-compose.yml
├── Dockerfile              # python:3.11-slim, healthcheck uses urllib (no curl in slim)
├── app.py                  # Streamlit dashboard
├── modem_poller.py         # Background daemon thread polling modem endpoints
├── database.py             # SQLite read/write helpers, schema migrations
├── requirements.txt        # streamlit, requests, pandas, urllib3
├── .dockerignore
└── data/                   # Docker volume mount for SQLite persistence
    └── modem_history.db
```

### Component Responsibilities

**`modem_poller.py`** — Background daemon thread that:
- Polls all 8 endpoints sequentially with 2-second inter-request delays
- Stores results via `database.py`
- Tracks poll timing: last poll time, next poll time, consecutive failures, last success/fail
- Exposes getters for dashboard to read: `get_last_poll_time()`, `get_next_poll_time()`, `get_consecutive_failures()`, `get_last_poll_success()`
- Uses a two-tier health model: core endpoints (signal data) vs supplemental endpoints. Only core failures trigger backoff.

**`database.py`** — SQLite with WAL mode for concurrent read/write. Tables:
- `poll_log` — timestamp, success, error_message
- `sys_info` — raw JSON
- `upstream_channels` — DOCSIS 3.0 SC-QAM upstream per-channel readings
- `downstream_channels` — DOCSIS 3.0 SC-QAM downstream per-channel readings **with FEC counters** (`ds_octets`, `correcteds`, `uncorrectables`)
- `ds_ofdm_channels` — DOCSIS 3.1 OFDM downstream per-channel readings with FEC counters
- `us_ofdma_channels` — DOCSIS 3.1 OFDMA upstream per-channel readings
- `link_status` — Ethernet link state
- `cm_docsis_wan` — DOCSIS WAN config info
- `cm_init` — CM initialization status (raw JSON)
- Includes `_safe_float()` and `_safe_int()` helpers for whitespace-padded modem values
- Includes `map_modulation()` for numeric code → human-readable string
- Schema migrations via `ALTER TABLE` with try/except for adding columns to existing tables

**`app.py`** — Streamlit dashboard with:
- **Modem health warning banner** at top of page: yellow after 1–2 poll failures, red after 3+ with power-cycle instructions. Also triggers on stale data (no poll in 3× interval).
- **Sidebar**: poller status, poll interval, endpoint count, countdown timer (refreshes with 60s page cycle), last poll success/fail, ethernet link status, DOCSIS WAN info, database stats.
- **System Information**: metric cards for HW version, firmware, MAC, uptime (maps actual API field names).
- **DOCSIS 3.1 OFDM Downstream**: table with lock status, power, SNR, FEC corrected/uncorrectable counts. Trend charts for power, SNR, and FEC over time. Uncorrectable chart only appears when errors exist.
- **DOCSIS 3.1 OFDMA Upstream**: table showing OPERATE vs DISABLED channels, power trend for active channels.
- **DOCSIS 3.0 SC-QAM Upstream (ATDMA)**: channel table and signal strength trends.
- **DOCSIS 3.0 SC-QAM Downstream**: channel table with mapped modulation codes, FEC columns. Warning banner listing specific channels with uncorrectable errors. Power/SNR bar charts and trend lines. FEC uncorrectable trend chart when errors exist.
- **CM Init status**, DOCSIS WAN details, Link Status in expanders.
- **Poll log** in expander showing recent poll results.
- Auto-refresh every 60 seconds (toggleable).


### Docker Compose

```yaml
services:
  hitron-monitor:
    build: .
    container_name: hitron-monitor
    restart: unless-stopped
    ports:
      - "8501:8501"
    volumes:
      - ./data:/app/data
    environment:
      - MODEM_URL=https://192.168.1.1:8443
      - POLL_INTERVAL=300
```


### Dockerfile Notes

- Base image: `python:3.11-slim` — does NOT include `curl`
- Healthcheck must use Python urllib, not curl: `python -c "import urllib.request; urllib.request.urlopen('http://localhost:8501/_stcore/health')"`
- Streamlit runs headless on port 8501 with usage stats disabled


### Connection Configuration

```python
MODEM_BASE_URL = "https://192.168.1.1:8443"
VERIFY_SSL = False
POLL_INTERVAL_SECONDS = 300        # minimum enforced
REQUEST_TIMEOUT_SECONDS = 30
INTER_REQUEST_DELAY = 2            # seconds between sequential endpoint requests
RETRY_BACKOFF_SECONDS = 60         # base backoff on modem-down failure
```


## What Is NOT Available via Unauthenticated API

The following data is visible in the modem's authenticated web GUI (login with `cusadmin` + your WiFi password at `https://192.168.1.1:8443`) but is NOT accessible via the unauthenticated `/data/` endpoints:

- **DOCSIS Event Log** — T3/T4 timeouts, CMTS registration events, ranging failures. This would require implementing authenticated session handling (login, cookie management).
- **Router status / Network type** — only relevant when modem is in gateway mode with routing enabled.

### Indirect Detection via FEC Counters

While T3/T4 timeout events aren't directly available, the FEC error counters on both SC-QAM and OFDM downstream channels provide a continuous proxy for line quality. Uncorrectable error counts climbing over time indicate the same cable plant issues that produce T3/T4 events — and are arguably more useful as a continuous metric than discrete log entries.


## Lessons Learned / Design Decisions

1. **Modem fragility drives everything.** The 300-second minimum, sequential polling, inter-request delays, and two-tier backoff are all required to avoid crashing the modem's web server.

2. **Two-tier endpoint classification matters.** Early versions treated any endpoint failure as a modem-down event, causing aggressive 60-second backoff when `getRouterStatus` and `getNetworkType` (dead endpoints) failed every cycle. The fix: only core signal endpoints determine modem health.

3. **Field names are inconsistent across endpoints.** Upstream uses `modtype` (string: "64QAM"), downstream uses `modulation` (numeric code: "2"). System info uses `hwVersion`/`swVersion`, not `modelName`/`firmwareVersion`. OFDMA fields have leading whitespace. Always strip and try multiple field name variants.

4. **FEC counters are the most valuable data.** The SC-QAM downstream FEC counters (`correcteds`, `uncorrect`) were not in the original design but turned out to be present in `dsinfo.asp`. Uncorrectable errors directly indicate data loss — more actionable than power levels.

5. **Streamlit limitations.** `st.fragment(run_every=N)` doesn't work reliably in the sidebar. `st.markdown` with `unsafe_allow_html=True` strips `<script>` tags. Real-time client-side timers are not feasible — use static values with a "Updated on 60s interval" label.

6. **The `python:3.11-slim` image has no `curl`.** Healthcheck must use Python's `urllib.request` instead.

7. **Dead endpoints should be removed, not left in.** `getRouterStatus` and `getNetworkType` are vestiges of gateway mode that will never be implemented on this firmware. They waste 4 seconds per poll cycle and produce confusing log noise.

8. **ISP tech visits can silently break the DNAT/SNAT proxy.** The `eth0:1` virtual interface may survive a firewall flush, but the iptables rules will not. This produces "Connection refused" errors from the poller even though the modem is reachable directly from the router. The cron-based watchdog (`modem-proxy-check.sh`) is the reliable backstop; `firewall-start` and `nat-start` hooks are belt-and-suspenders but unreliable on some Merlin versions. After any ISP visit, verify with `iptables -t nat -L PREROUTING -n` from the router.
