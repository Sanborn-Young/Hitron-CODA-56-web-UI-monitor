# Hitron CODA Modem Monitor — Modem Preparation & Setup Guide


## Project Overview

A Streamlit-based dashboard to monitor a Hitron CODA-4589 cable modem's upstream/downstream channels (both DOCSIS 3.0 SC-QAM and DOCSIS 3.1 OFDM/OFDMA), signal levels, FEC error rates, and system info. Runs as a Docker container and polls the modem's built-in JSON API endpoints.

The modem exposes JSON data via HTTPS on its management interface at `192.168.100.1:443`. Due to firmware restrictions, management traffic must originate from the `192.168.100.0/24` subnet. If you're running Docker on a machine behind a router (the typical setup), the Docker container cannot reach the modem directly. This guide covers the full network path from container to modem.


## Network Topology

```
[Docker Host PC]                    [Router]                             [Hitron CODA Modem]
 LAN: 192.168.1.x                   LAN: 192.168.1.1                    WAN-facing: 192.168.100.1
 Docker: 172.19.0.x                  WAN: DHCP from modem                HTTPS only (port 443)
                                     Virtual: 192.168.100.2 (eth0:1)     Self-signed certificate

 Container → router:8443 ──DNAT──→ 192.168.100.1:443
                            SNAT (source rewritten to 192.168.100.2)
```


## The Modem Access Problem

### Why You Can't Just Connect Directly

The Hitron CODA-4589 (and other Hitron CODA models) has a critical restriction in its firmware: it only accepts management connections from devices on its own subnet (`192.168.100.0/24`). In a typical home network:

- The modem's management IP is `192.168.100.1`
- Your router's WAN port gets a public IP from the modem via DHCP
- Your PC and Docker containers are on the router's LAN subnet (e.g., `192.168.1.x` or `172.19.0.x`)
- None of those IPs are in `192.168.100.0/24`, so the modem silently rejects management connections from all of them

This means you cannot simply browse to `https://192.168.100.1` from your PC or curl from a Docker container — the modem won't respond.


### The Solution: Router as NAT Gateway

The fix requires your router to act as a middleman. The router has a physical connection to the modem (its WAN port), so we:

1. Create a virtual interface on the router in the modem's subnet (`192.168.100.2`)
2. Set up DNAT to redirect traffic from a custom port (8443) to the modem's port 443
3. Set up SNAT to rewrite the source IP so the modem sees traffic from `192.168.100.2` (its own subnet)

After this, any device on your LAN (including Docker containers) can reach the modem at `https://<router-LAN-IP>:8443`.


## Router Setup Guide

### Prerequisites

- A router running firmware that supports `iptables` and persistent scripts
- SSH access to the router
- This guide uses an Asus RT-AC88U running Merlin firmware (386.14.2), but the iptables commands are standard Linux and should work on any router with shell access (OpenWrt, DD-WRT, Tomato, etc.)
- For Merlin firmware: JFFS custom scripts must be enabled (Administration → System → Enable JFFS custom scripts and configs: Yes)


### Step 1: Determine Your Network Addresses

| Address | What It Is | How to Find It |
|---------|-----------|----------------|
| Router LAN IP | Your router's internal IP | Usually `192.168.1.1` — check your PC's default gateway |
| Modem management IP | Almost always `192.168.100.1` | Standard for Hitron CODA models |
| Virtual interface IP | An unused IP on modem's subnet | Use `192.168.100.2` (must not conflict with any other device) |
| Proxy port | Port you'll use to reach the modem from LAN | Use `8443` (any unused port works) |


### Step 2: SSH Into Your Router

```bash
ssh admin@192.168.1.1
```

For Merlin firmware, SSH must be enabled under Administration → System → SSH Daemon: Yes.


### Step 3: Test Direct Modem Access (Expected to Fail)

```bash
curl -k -s -o /dev/null -w "%{http_code}" https://192.168.100.1/data/getSysInfo.asp
```

This will likely return `000` (connection refused/timeout) because the router's WAN interface doesn't have a `192.168.100.x` address.


### Step 4: Create the Virtual Interface

```bash
ifconfig eth0:1 192.168.100.2 netmask 255.255.255.0
```

This gives the router an IP on the modem's subnet. Verify:

```bash
ifconfig eth0:1
# Should show: inet addr:192.168.100.2
```

Now test again:

```bash
curl -k -s -o /dev/null -w "%{http_code}" https://192.168.100.1/data/getSysInfo.asp
```

This should now return `200`. If it doesn't, the modem may need a power cycle (see Troubleshooting below).


### Step 5: Add iptables Rules

These rules allow LAN devices (and Docker containers) to reach the modem through the router:

```bash
# Allow router to communicate with modem
iptables -I OUTPUT -d 192.168.100.1 -p tcp --dport 443 -j ACCEPT
iptables -I INPUT -s 192.168.100.1 -p tcp --sport 443 -j ACCEPT

# DNAT: Redirect router:8443 to modem:443
iptables -t nat -A PREROUTING -d 192.168.1.1 -p tcp --dport 8443 -j DNAT --to-destination 192.168.100.1:443

# SNAT: Rewrite source IP so modem sees traffic from its own subnet
iptables -t nat -A POSTROUTING -d 192.168.100.1 -p tcp --dport 443 -j SNAT --to-source 192.168.100.2

# FORWARD: Allow traffic to pass through the router to the modem and back
iptables -A FORWARD -d 192.168.100.1 -p tcp --dport 443 -j ACCEPT
iptables -A FORWARD -s 192.168.100.1 -p tcp --sport 443 -j ACCEPT
```


### Step 6: Verify From the Router

```bash
curl -k -s -o /dev/null -w "%{http_code}" https://192.168.100.1/data/getSysInfo.asp
```

Should return `200`.


### Step 7: Verify From Your PC (LAN)

From your PC, open a browser and go to `https://192.168.1.1:8443`. You should see the modem's web interface (accept the self-signed certificate warning). If using PowerShell:

```powershell
[System.Net.ServicePointManager]::ServerCertificateValidationCallback = {$true}
(Invoke-WebRequest -Uri "https://192.168.1.1:8443/data/getSysInfo.asp" -UseBasicParsing).StatusCode
# Should return 200
```


### Step 8: Make It Persistent (Survive Router Reboot)

On Merlin firmware, create or edit `/jffs/scripts/init-start`:

```bash
cat > /jffs/scripts/init-start << 'EOF'
#!/bin/sh
ifconfig eth0:1 192.168.100.2 netmask 255.255.255.0
iptables -I OUTPUT -d 192.168.100.1 -p tcp --dport 443 -j ACCEPT
iptables -I INPUT -s 192.168.100.1 -p tcp --sport 443 -j ACCEPT
iptables -t nat -A PREROUTING -d 192.168.1.1 -p tcp --dport 8443 -j DNAT --to-destination 192.168.100.1:443
iptables -t nat -A POSTROUTING -d 192.168.100.1 -p tcp --dport 443 -j SNAT --to-source 192.168.100.2
iptables -A FORWARD -d 192.168.100.1 -p tcp --dport 443 -j ACCEPT
iptables -A FORWARD -s 192.168.100.1 -p tcp --sport 443 -j ACCEPT
cru a modem-proxy "*/5 * * * * /jffs/scripts/modem-proxy-check.sh"
EOF
chmod +x /jffs/scripts/init-start
```

For OpenWrt, add the rules to `/etc/firewall.user` or use UCI commands. For DD-WRT, use the Administration → Commands → Startup Script field.


### Step 9: Set Up iptables Watchdog (Critical)

Merlin firmware periodically restarts its firewall service, which flushes all custom iptables rules. The `init-start` and `firewall-start` hooks do not reliably re-apply them. The solution is a cron-based watchdog that checks every 5 minutes and re-applies rules if missing.

> **⚠️ Lesson learned (2026-04-13):** The poller had been silently failing since 2026-03-31 because the `modem-proxy-check.sh` script file was never actually created during initial setup — even though `init-start` registered the cron job referencing it. The watchdog was a no-op for weeks. When an Xfinity tech visit triggered a firewall flush, there was no backstop to restore the rules. **Do not skip creating this file, and verify it exists after setup (see Step 11).**

Create the watchdog script:

```bash
cat > /jffs/scripts/modem-proxy-check.sh << 'EOF'
#!/bin/sh
# Check if DNAT rule for modem proxy exists; re-apply all rules if missing
if ! iptables -t nat -C PREROUTING -d 192.168.1.1 -p tcp --dport 8443 -j DNAT --to-destination 192.168.100.1:443 2>/dev/null; then
    logger "modem-proxy: DNAT rule missing, re-applying"
    ifconfig eth0:1 192.168.100.2 netmask 255.255.255.0
    iptables -I OUTPUT -d 192.168.100.1 -p tcp --dport 443 -j ACCEPT
    iptables -I INPUT -s 192.168.100.1 -p tcp --sport 443 -j ACCEPT
    iptables -t nat -A PREROUTING -d 192.168.1.1 -p tcp --dport 8443 -j DNAT --to-destination 192.168.100.1:443
    iptables -t nat -A POSTROUTING -d 192.168.100.1 -p tcp --dport 443 -j SNAT --to-source 192.168.100.2
    iptables -A FORWARD -d 192.168.100.1 -p tcp --dport 443 -j ACCEPT
    iptables -A FORWARD -s 192.168.100.1 -p tcp --sport 443 -j ACCEPT
fi
EOF
chmod +x /jffs/scripts/modem-proxy-check.sh
```

Register the cron job (this runs immediately; `init-start` re-registers it on reboot):

```bash
cru a modem-proxy "*/5 * * * * /jffs/scripts/modem-proxy-check.sh"
```

Also create copies at the other Merlin hook points for belt-and-suspenders:

```bash
cp /jffs/scripts/firewall-start /jffs/scripts/nat-start 2>/dev/null
cat > /jffs/scripts/firewall-start << 'EOF'
#!/bin/sh
ifconfig eth0:1 192.168.100.2 netmask 255.255.255.0
iptables -I OUTPUT -d 192.168.100.1 -p tcp --dport 443 -j ACCEPT
iptables -I INPUT -s 192.168.100.1 -p tcp --sport 443 -j ACCEPT
iptables -t nat -A PREROUTING -d 192.168.1.1 -p tcp --dport 8443 -j DNAT --to-destination 192.168.100.1:443
iptables -t nat -A POSTROUTING -d 192.168.100.1 -p tcp --dport 443 -j SNAT --to-source 192.168.100.2
iptables -A FORWARD -d 192.168.100.1 -p tcp --dport 443 -j ACCEPT
iptables -A FORWARD -s 192.168.100.1 -p tcp --sport 443 -j ACCEPT
EOF
chmod +x /jffs/scripts/firewall-start
cp /jffs/scripts/firewall-start /jffs/scripts/nat-start
chmod +x /jffs/scripts/nat-start
```

This gives three layers of protection:
1. **`init-start`** — applies rules on router boot + registers the cron job
2. **`firewall-start` / `nat-start`** — attempts to apply rules on firewall service restart (unreliable on some Merlin versions)
3. **`modem-proxy-check.sh` via cron** — checks every 5 minutes, re-applies only if missing (the reliable backstop)


### Step 10: Verify All Four Scripts Exist (Critical Post-Setup Check)

**Do this immediately after initial setup — before walking away.** The cron registration in `init-start` is useless if the script file it references doesn't exist. All four scripts must be present and executable:

```bash
ls -l /jffs/scripts/init-start /jffs/scripts/firewall-start /jffs/scripts/nat-start /jffs/scripts/modem-proxy-check.sh
```

Expected: four files, each with `-rwx` permissions. If any are missing, go back and re-run the setup for that script. Specifically watch for `modem-proxy-check.sh` — this was missing for weeks on one production setup (discovered 2026-04-13) because the cron job referenced a script that was never created.

Also confirm the cron job is registered and actually runs the script successfully:

```bash
cru l                                           # Should show: */5 * * * * /jffs/scripts/modem-proxy-check.sh #modem-proxy#
sh /jffs/scripts/modem-proxy-check.sh           # Should complete silently (exit 0)
echo $?                                         # Should print 0
```


### Step 11: Verify After a Router Reboot

After rebooting the router, SSH back in and run:

```bash
ifconfig eth0:1                                    # Should show 192.168.100.2
iptables -t nat -L PREROUTING -n --line-numbers    # Should show DNAT rule for 8443
iptables -t nat -L POSTROUTING -n --line-numbers   # Should show SNAT rule
cru l                                              # Should show modem-proxy cron entry
curl -k -s -o /dev/null -w "%{http_code}" https://192.168.100.1/data/getSysInfo.asp  # Should return 200
```

If the DNAT rule is missing immediately after reboot but `cru l` shows the cron job, just wait 5 minutes — the watchdog will restore it automatically.


## Modem API Reference

### Connection Details

```
Base URL (from Docker container or LAN): https://192.168.1.1:8443
Base URL (from router itself):           https://192.168.100.1
TLS:                                     Self-signed certificate — verification must be disabled
Authentication:                          None required for /data/ endpoints
```


### Verified Working Endpoints (8 total)

All endpoints are GET requests returning JSON. Verified on CODA-4589 firmware 7.3.5.3.2b1.

| Endpoint | Category | Description |
|----------|----------|-------------|
| `/data/getSysInfo.asp` | Core | System info: hardware version, firmware, MAC, uptime |
| `/data/usinfo.asp` | Core | DOCSIS 3.0 SC-QAM upstream channels (ATDMA) |
| `/data/dsinfo.asp` | Core | DOCSIS 3.0 SC-QAM downstream channels with FEC counters |
| `/data/usofdminfo.asp` | Core | DOCSIS 3.1 OFDMA upstream channels |
| `/data/dsofdminfo.asp` | Core | DOCSIS 3.1 OFDM downstream channels with FEC counters |
| `/data/getCMInit.asp` | Supplemental | Cable modem initialization/provisioning status |
| `/data/getLinkStatus.asp` | Supplemental | Ethernet link status (up/down, speed, duplex) |
| `/data/getCmDocsisWan.asp` | Supplemental | DOCSIS WAN info: config file, network access, CM IP |


### Verified Non-Working Endpoints

These were tested and return 404 on this firmware. Do not poll them.

| Endpoint | Notes |
|----------|-------|
| `/data/getRouterStatus.asp` | Vestigial from gateway mode — modem is bridge-only behind external router |
| `/data/getNetworkType.asp` | Same — router functions not active |
| `/data/getLanPortStatus.asp` | Not implemented |
| `/data/getEventLog.asp` | Not exposed via unauthenticated API |
| `/data/getDocsisLog.asp` | Not exposed via unauthenticated API |
| `/data/getMulticastFilter.asp` | Not implemented |
| `/data/getWanInfo.asp` | Not implemented |
| `/data/getConnectInfo.asp` | Returns empty array `[]` |


### Sample Response: System Info (`getSysInfo.asp`)

Returns a JSON object (or single-element array). Key fields:

| API Field | Description | Example Value |
|-----------|-------------|---------------|
| `hwVersion` | Hardware version | `"1A"` |
| `swVersion` | Firmware version | `"7.3.5.3.2b1"` |
| `rfMac` | RF MAC address | `"AA:BB:CC:DD:EE:FF"` |
| `systemUptime` | System uptime | `"02h:30m:05s"` |
| `wanIp` | WAN IP (often "TODO") | `"TODO"` |

Note: Several fields return `"TODO"` — these are unimplemented in the firmware: `wanIp`, `WRecPkt`, `WSendPkt`, `lanIp`, `LRecPkt`, `LSendPkt`.


### Sample Response: SC-QAM Upstream (`usinfo.asp`)

Returns a JSON array. 2 active ATDMA channels observed.

```json
[
  {
    "portId": "2",
    "frequency": "35600000",
    "bandwidth": "6400000",
    "modtype": "64QAM",
    "scdmaMode": "ATDMA",
    "signalStrength": "35.021",
    "channelId": "4"
  }
]
```

| Field | Type | Unit/Notes |
|-------|------|------------|
| `frequency` | String | Hz (divide by 1,000,000 for MHz) |
| `bandwidth` | String | Hz (6,400,000 = 6.4 MHz standard DOCSIS channel) |
| `signalStrength` | String | dBmV |
| `modtype` | String | Human-readable: "64QAM" |
| `scdmaMode` | String | Access mode: "ATDMA" |


### Sample Response: SC-QAM Downstream (`dsinfo.asp`)

Returns a JSON array. 32 channels observed. Includes FEC error counters.

```json
[
  {
    "portId": "1",
    "frequency": "495000000",
    "modulation": "2",
    "signalStrength": "7.500",
    "snr": "40.366",
    "dsoctets": "435663646",
    "correcteds": "7",
    "uncorrect": "27",
    "channelId": "20"
  }
]
```

| Field | Type | Unit/Notes |
|-------|------|------------|
| `frequency` | String | Hz (divide by 1,000,000 for MHz) |
| `modulation` | String | **Numeric code** — not a human-readable string |
| `signalStrength` | String | dBmV (power level) |
| `snr` | String | dB (signal-to-noise ratio) |
| `dsoctets` | String | Cumulative bytes received on this channel |
| `correcteds` | String | Cumulative FEC-corrected codewords |
| `uncorrect` | String | Cumulative uncorrectable codewords — **nonzero = data loss** |

**Modulation code mapping** (DOCSIS MIB numeric values used by Hitron firmware):

| Code | Modulation |
|------|------------|
| `"2"` | QAM64 |
| `"3"` | QAM256 |
| `"4"` | QAM1024 |


### Sample Response: OFDM Downstream (`dsofdminfo.asp`)

Returns a JSON array. 2 OFDM channels observed. Also has FEC counters.

```json
[
  {
    "receive": "0",
    "ffttype": "4K",
    "Subcarr0freqFreq": " 623600000",
    "plclock": "YES",
    "ncplock": "YES",
    "mdc1lock": "YES",
    "plcpower": "6.699997",
    "SNR": "43",
    "dsoctets": "38305653",
    "correcteds": "26510611",
    "uncorrect": "0"
  }
]
```

| Field | Type | Unit/Notes |
|-------|------|------------|
| `receive` | String | Channel index (0, 1, …) |
| `ffttype` | String | FFT size: "4K" |
| `Subcarr0freqFreq` | String | Hz, **has leading spaces** — must strip |
| `plclock` / `ncplock` / `mdc1lock` | String | Lock status: "YES" or "NO" |
| `plcpower` | String | dBmV |
| `SNR` | String | dB (note: uppercase key) |
| `dsoctets` | String | Cumulative bytes received |
| `correcteds` | String | Cumulative FEC-corrected codewords |
| `uncorrect` | String | Cumulative uncorrectable codewords |


### Sample Response: OFDMA Upstream (`usofdminfo.asp`)

Returns a JSON array. 2 entries observed: 1 active (OPERATE), 1 disabled.

```json
[
  {
    "uschindex": "0",
    "state": "   OPERATE",
    "frequency": "36200000",
    "digAtten": "    0.1969",
    "digAttenBo": "    4.5529",
    "channelBw": "   44.4000",
    "repPower": "   46.1826",
    "repPower1_6": "   31.7500",
    "fftVal": "4K"
  }
]
```

| Field | Type | Unit/Notes |
|-------|------|------------|
| `uschindex` | String | Channel index |
| `state` | String | **Has leading spaces** — must strip. Values: "OPERATE", "DISABLED" |
| `frequency` | String | Hz |
| `channelBw` | String | MHz (has leading spaces) |
| `repPower` | String | dBmV reported power (has leading spaces) |
| `digAtten` | String | Digital attenuation (has leading spaces) |
| `fftVal` | String | FFT size: "4K" |

**Important:** Many fields in this endpoint have leading whitespace that must be stripped before parsing as float.


### Sample Response: Link Status (`getLinkStatus.asp`)

```json
[{"LinkStatus": "Up", "LinkDuplex": "Full", "LinkSpeed": "1000Mbps"}]
```


### Sample Response: CM DOCSIS WAN (`getCmDocsisWan.asp`)

```json
[
  {
    "Configname": "d11_m_coda56_ultrafastgenlld_c01.cm",
    "ConfignameDisplay": "0",
    "NetworkAccess": "Permitted",
    "CmIpAddress": "2001:db8::1",
    "CmNetMask": "",
    "CmGateway": "",
    "CmIpLeaseDuration": "D: -- H: -- M: -- S: --"
  }
]
```


### Upstream Channel Summary

The number of upstream channels is ISP-provisioned and can change during tech visits. Originally 2 ATDMA + 1 OFDMA; increased to 4 ATDMA + 1 OFDMA after an Xfinity tech visit in April 2026. Do not hardcode channel counts.

| Channel Type | Endpoint | Notes |
|-------------|----------|-------|
| DOCSIS 3.0 SC-QAM (ATDMA) | `usinfo.asp` | 64QAM, power ~35–37 dBmV |
| DOCSIS 3.1 OFDMA | `usofdminfo.asp` | 4K FFT, power ~46 dBmV |


## Troubleshooting

### Modem Stops Responding (Most Common Issue)

**Symptom**: Curl returns `000`, browser says "can't reach this page", even the router can't reach `192.168.100.1`.

**Cause**: The Hitron CODA's web server is easily overwhelmed by rapid or repeated HTTPS requests. During development, polling faster than every few minutes or running retry loops will crash its management interface.

**Fix**: Physically power-cycle the modem (unplug power, wait 10 seconds, plug back in). Wait 3–5 minutes for it to fully boot and re-establish the cable connection. Then verify from the router:

```bash
curl -k -s -o /dev/null -w "%{http_code}" https://192.168.100.1/data/getSysInfo.asp
```

**Prevention**:
- Never poll more frequently than every 300 seconds (5 minutes)
- Implement exponential backoff on failures — do not retry immediately
- Limit concurrent requests — poll endpoints sequentially, not in parallel
- Add 2-second delays between sequential endpoint requests
- During development, test with single manual curl commands, not loops
- Distinguish between "modem down" (all core endpoints fail) and "non-critical endpoint failure" — only backoff for modem-down scenarios


### iptables Rules Disappear (Merlin Firewall Flush)

**Symptom**: Modem was accessible via `router:8443` but stopped working. The router can still curl the modem directly at `192.168.100.1`, but LAN/container traffic through port 8443 fails.

**Cause**: Merlin firmware periodically restarts its firewall service, which flushes all custom iptables rules. Known triggers include: Merlin firmware auto-updates, manual router reboots, ISP tech visits (Xfinity technicians may power-cycle or reset the router), and the router's built-in firewall service restarting on its own. The `firewall-start` and `nat-start` hooks do not reliably re-trigger on all Merlin versions (confirmed on 386.14.2). The `init-start` script only runs on boot — not on firewall restarts.

**Fix**: The cron-based watchdog (Step 9) is the reliable solution. Verify it's running:

```bash
cru l    # Should show: */5 * * * * /jffs/scripts/modem-proxy-check.sh #modem-proxy#
```

If missing, re-register it:

```bash
cru a modem-proxy "*/5 * * * * /jffs/scripts/modem-proxy-check.sh"
```

For immediate recovery, run the script manually:

```bash
sh /jffs/scripts/modem-proxy-check.sh
```


### TLS/SSL Errors

**Context**: Encountered when using Windows `netsh interface portproxy` to forward traffic. Does not occur with router iptables DNAT/SNAT.

**Root cause**: The modem's TLS implementation is old/weak. Application-layer proxies break the handshake. Raw iptables NAT operates at the network layer and doesn't interfere.

**Fix**: Use the router iptables DNAT/SNAT approach. Do not use application-layer proxies or Windows port forwarding.

Note: PowerShell 5.1's `Invoke-WebRequest` may also fail with TLS errors when talking to the modem through the proxy. This does not affect Python `requests` in Docker — test from the container, not from PowerShell.


## Nightly Modem Reboot (Recommended)

The Hitron CODA's web server degrades over time and eventually locks up, requiring a physical power cycle. A scheduled nightly reboot prevents this.

### Recommended: Smart Plug (Most Reliable)

Use a WiFi smart plug (TP-Link Kasa, Wemo, etc.) with a scheduled power cycle:
- **Off** at 3:00 AM
- **On** at 3:01 AM

This costs ~$10–15 and works even when the modem's web server is completely unresponsive — which is exactly the failure mode you're protecting against. A software reboot depends on the modem's web server being functional, which is the thing that fails.

The monitoring dashboard will show the reboot as a brief gap in data collection, then resume automatically when the modem comes back online (3–5 minutes). The iptables watchdog cron ensures the proxy rules are re-applied if the router's firewall service restarts during this time.

### Alternative: Software Reboot via Authenticated API

The modem GUI has a reboot function that requires authenticated session access (login with `cusadmin` + password, manage session cookies). This could be automated with a scheduled `requests.post()` from the container, but:

- Requires implementing authentication (login flow, CSRF tokens, cookie management)
- Fails when the modem's web server is locked up — which is the primary failure mode
- Adds complexity and another source of HTTP requests to a fragile device

The smart plug is the better solution for this use case.


## Modem Details

| Field | Value |
|-------|-------|
| Model | Hitron CODA-4589 |
| Firmware | 7.3.5.3.2b1 |
| Management IP | 192.168.100.1 |
| Management Port | 443 (HTTPS only) |
| Certificate | Self-signed |
| Authentication | None for `/data/` endpoints |
| DOCSIS 3.0 upstream channels | ISP-provisioned (originally 2; increased to 4 after Xfinity tech visit 2026-04) |
| DOCSIS 3.1 upstream channels | 1 (OFDMA, 44.4 MHz wide) |
| DOCSIS 3.0 downstream channels | 32 (SC-QAM) |
| DOCSIS 3.1 downstream channels | 2 (OFDM, 4K FFT) |
| Upstream power range | 35.0–46.2 dBmV across all channel types |
| Downstream SNR range | ~40–43 dB |
| FEC counters | Available on both SC-QAM and OFDM downstream channels |
| Event log | Not available via unauthenticated API; visible only in authenticated GUI |


## Docker Host Environment

- **OS**: Windows with Docker Desktop
- **Shell**: PowerShell 5.1
- **Container management**: Portainer CE at `https://localhost:9443`
- **Docker Compose files**: `C:\Users\<username>\SynologyDrive\bin\docker\`
- **Docker networking**: Containers get IPs in `172.19.0.x` range
