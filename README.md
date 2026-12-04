# 🥛 Ayran-Network

[![CI](https://github.com/beratbesli/Ayran-Network/actions/workflows/ci.yml/badge.svg)](https://github.com/beratbesli/Ayran-Network/actions/workflows/ci.yml)
[![Python Version](https://img.shields.io/badge/python-3.10%2B-blue.svg)](https://www.python.org/)
[![License: MIT](https://img.shields.io/badge/License-MIT-yellow.svg)](https://opensource.org/licenses/MIT)
[![UI: Textual](https://img.shields.io/badge/TUI-Textual-00d2ff.svg)](https://textual.textualize.io/)
[![Platform](https://img.shields.io/badge/platform-Linux-lightgrey.svg)](https://www.kernel.org/)

**A responsive Linux terminal dashboard for real-time network observation, per-process connection tracking, and host bandwidth diagnostics.**

## Overview & Key Features

Built with **Python 3.10+**, **Textual**, **psutil**, and **asyncio**:

- **Real-Time Bandwidth Sparklines:** Host-wide upload/download meters and cumulative transfer counters.
- **Intelligent Focus Mode:** Separates interactive foreground applications from background system daemons.
- **Privacy-Conscious Geo-IP Resolution:** Opt-in (`G`); disabled by default and sends only public unicast IPs over HTTPS.
- **Live Search & Process Management:** Filter with `F` (`Esc` clears), inspect sockets (`D`), and guard-confirmed Suspend (`S`), Resume (`U`), or Kill (`K`).
- **Snapshot Export & Interface Filtering:** Export JSONL/CSV (`E`, 0600 files in 0700 `~/.ayran-network/exports/`) and exclude virtual/container interfaces (`no-virtual`).

## Installation & Usage

Requires **Linux** and **Python 3.10+**:

```bash
git clone https://github.com/beratbesli/Ayran-Network.git
cd Ayran-Network
python3 -m venv .venv
source .venv/bin/activate
pip install -e .

# Run via console entry point or module
ayranetwork
python3 -m ayran_network
```

## Keyboard Shortcuts

| Key | Action | Description |
| :--- | :--- | :--- |
| `F` / `Esc` | **Search / Clear** | Filter by process name or PID / restore full list |
| `D` | **Details** | Inspect socket endpoints, states, and connection history |
| `G` | **Geo-IP** | Toggle opt-in public-IP enrichment (shows privacy warning) |
| `K` / `S` / `U` | **Kill / Suspend / Resume** | Manage selected process (with confirmation) |
| `E` / `R` / `Q` | **Export / Refresh / Quit** | Export CSV & JSONL / refresh sample / exit |

## Configuration

Config files are checked in order: `AYRAN_NETWORK_CONFIG`, `~/.config/ayran-network/config.toml`, `~/.ayran-network/config.toml`, `./ayran-network.toml` (see `ayran-network.example.toml`). CLI flags (`--config`, `--poll-interval`, `--history-size`, `--geoip`/`--no-geoip`, `--interface-filter`, `--export-dir`) override environment variables, which override TOML.

| Variable | Type | Default | Description |
| :--- | :--- | :--- | :--- |
| `AYRAN_NETWORK_CONFIG` | `string` | `""` | Explicit path to TOML configuration file |
| `AYRAN_NETWORK_GEOIP_ENABLED` | `bool` | `false` | Toggle Geo-IP enrichment (`1`/`0`, `true`/`false`) |
| `AYRAN_NETWORK_GEOIP_ENDPOINT` | `string` | `https://ipwho.is/{encoded_ip}` | HTTPS endpoint template |
| `AYRAN_NETWORK_POLL_INTERVAL` | `float` | `1.0` | Sampling interval in seconds |
| `AYRAN_NETWORK_HISTORY_SIZE` | `int` | `60` | History points (minimum 2) |
| `AYRAN_NETWORK_FOCUS_APPS` | `string` | `""` | Comma-separated app names (prefix `+` to extend) |
| `AYRAN_NETWORK_INTERFACE_FILTER` | `string` | `""` | Filter mode (`no-virtual`, `exclude:...`, `include:...`) |
| `AYRAN_NETWORK_EXPORT_DIR` | `string` | `~/.ayran-network/exports` | Output directory for snapshot exports |

## Permissions & Visibility

Standard unprivileged users only see sockets for their own processes. Run unprivileged whenever possible; do not run the development environment as root or assign broad capabilities to a Python interpreter. Treat process actions and exported snapshots (PIDs, endpoints, timestamps) carefully.

## Development

```bash
pip install -e ".[dev]"
pytest
ruff check .
mypy ayran_network tests
```

## License

Licensed under the [MIT License](LICENSE).
