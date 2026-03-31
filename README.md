# Hitron CODA-56 Web UI Monitor

## Design Docs, Not Code

In the age of AI-assisted development, the bottleneck is no longer writing code — it's describing the problem. A well-written design document, fed to an AI, will produce working software. A vague one will produce garbage, no matter how capable the model.

This repository contains **design documents only**. There is no application code here. Give these docs to your AI of choice and it will build a fully functional modem monitoring dashboard — complete with DOCSIS 3.0/3.1 channel tracking, FEC error rate monitoring, historical trend charts, and modem health alerting.

The documents capture weeks of reverse-engineering, endpoint discovery, field-name mapping, failure mode analysis, and hard-won operational knowledge about a device with essentially zero public API documentation. That knowledge is the actual value. The code is a commodity.


## What's In This Repository

| Document | Purpose |
|----------|---------|
| [HitronModemPrep.md](HitronModemPrep.md) | Modem setup guide: network topology, router NAT configuration, complete API reference with every verified endpoint, sample responses, field mappings, and troubleshooting |
| [NewHitronCodaProject.md](NewHitronCodaProject.md) | Project architecture: application design, component responsibilities, database schema, polling strategy, operational constraints, and lessons learned |


## What Gets Built From These Docs

A Streamlit dashboard running in Docker that monitors a Hitron CODA cable modem:

- **34 downstream channels** tracked across DOCSIS 3.0 SC-QAM (32 channels) and DOCSIS 3.1 OFDM (2 channels)
- **3 upstream channels** tracked across DOCSIS 3.0 ATDMA (2 channels) and DOCSIS 3.1 OFDMA (1 channel)
- **FEC error counters** on all downstream channels — corrected and uncorrectable codeword counts with trend charts and per-channel alerting
- **Signal health trends** — power levels and SNR over hours/days/weeks stored in SQLite
- **Modem crash protection** — the Hitron CODA's web server locks up under load, so the polling strategy is carefully designed with sequential requests, inter-request delays, and two-tier backoff
- **Self-diagnosing** — the dashboard warns you when the modem stops responding and tells you to power-cycle it


## Why Design Docs Matter More Than Code

The Hitron CODA series has no published API documentation. The modem's web interface uses undocumented JSON endpoints that return data with inconsistent field naming, numeric codes instead of strings, leading whitespace in values, and unimplemented stub fields that return "TODO." Some endpoints that appear in the firmware's JavaScript source simply don't exist. The modem crashes if you poll it too aggressively.

None of this is discoverable from the code. It's discoverable from the docs — because the docs capture what was tested, what failed, what the actual response payloads look like, and what operational constraints exist. Hand an AI the code and ask it to modify something, and it will break the polling strategy or hit a dead endpoint. Hand it the docs and ask it to rebuild from scratch, and it will get it right.


## Compatibility

These docs were developed against a **Hitron CODA-4589** on firmware **7.3.5.3.2b1**, but the API endpoints are shared across the Hitron CODA platform. They should work with the CODA-45, CODA-46, CODA-47, CODA-4582, CODA-4589, CODA-4680, CODA-4682, and CODA-56 series — with possible variations in which endpoints are available and which fields are populated.


## How to Use

1. Give both `.md` files to your AI assistant
2. Tell it to build the project
3. Follow the modem prep guide to set up network access
4. `docker compose up -d --build`
5. Open `http://localhost:8501`


## License

MIT
