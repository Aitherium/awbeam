# awbeam

**awbeam** (`Aitherium/awbeam`) is the Aither World GPL-3.0 remote desktop client brick (forked from [Moonlight-Qt](https://github.com/moonlight-stream/moonlight-qt)), tuned for crisp low-latency desktop streaming over **AitherMesh** (`100.64.0.0/10` / `10.77.0.0/16` WireGuard) with native AitherOS DarkGlass UI and `awnboard` + `awiam` + `awshare` + `awseal` gated guest access.

## License & Provenance

- **License:** GNU General Public License v3.0 (GPL-3.0) — preserved verbatim from upstream Moonlight-Qt (`LICENSE`).
- **Moat-Guard Boundary:** Ships strictly as a standalone GPL-3.0 desktop binary. AitherOS launchers (`adk mesh stream`, `awnix-control-center`, `awnix-palette`) invoke `awbeam` via CLI process execution and never link GPL-3.0 code.

## Phase 1 Features

1. **Native AitherMesh / Tailscale CGNAT VPN Detection (`app/backend/nvcomputer.cpp`):**
   - Explicitly classifies `100.64.0.0/10` (RFC 6598 CGNAT), `10.77.0.0/16` (AitherMesh WireGuard) — including IPv4-mapped IPv6 (`::ffff:...`) dual-stack sockets — and `fd7a:115c:a1e0::/48` (Tailscale IPv6 ULA) peers as `RI_VPN`, guaranteeing 1024-byte MTU-safe UDP framing even inside Flatpak/container sandboxes.
2. **Remote Desktop + WireGuard Defaults (`app/settings/streamingpreferences.cpp`, `app/cli/startstream.cpp`):**
   - `2560x1440@60`, `packetSize = 1024`, `enableVsync = false`, `absoluteMouseMode = true`, `APP_SEEK_TIMEOUT = 30000`.
3. **AitherOS DarkGlass UI (`app/main.cpp`, `app/gui/{main,StreamSegue,CliStartStreamSegue}.qml`):**
   - Deep `#0A0E14` canvas, `#111827` glass connection cards, `#00E5FF` cyan accent, `#10B981` emerald `AWBEAM // AITHERMESH` status badge, and zero-re-pair `QSettings` migration compatibility.

## Pairs With
`awcast` · `awnboard` · `awiam` · `awbac` · `awdit` · `awshare` · `awseal` · `awdecide` · `awwall` · `awnet` · `awdk` · `awnix`
