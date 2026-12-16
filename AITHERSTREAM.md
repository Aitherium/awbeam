# AitherStream Client

**AitherStream Client** (`Aitherium/aither-stream-client`) is AitherOS's maintained GPLv3 fork of [Moonlight-Qt](https://github.com/moonlight-stream/moonlight-qt), tuned for crisp, low-latency remote desktop streaming over **AitherMesh** (`100.64.0.0/10` / `10.77.0.0/16` WireGuard) with native AitherOS DarkGlass UI.

## License & Provenance

- **License:** GNU General Public License v3.0 (GPL-3.0) — strictly preserved from upstream Moonlight-Qt (`LICENSE.txt`).
- **Upstream:** Forked from `moonlight-stream/moonlight-qt`.
- **Architecture Boundary:** Distributed exclusively as a standalone GPLv3 desktop client (AppImage / Flatpak / Windows / macOS). AitherOS launchers (`adk mesh stream`, `awnix-control-center`, `awnix-palette`) invoke it via CLI arguments and never link against GPLv3 libraries.

## Phase 1 Changes (AitherMesh + DarkGlass Baseline)

1. **Native AitherMesh / Tailscale Overlay Detection (`app/backend/nvcomputer.cpp`):**
   - Explicitly classifies RFC 6598 CGNAT (`100.64.0.0/10`) and AitherMesh WireGuard (`10.77.0.0/16`) peers as `RI_VPN`, guaranteeing 1024-byte MTU-safe UDP framing even inside Flatpak/container sandboxes where tunnel interface flags are hidden.
2. **Remote Desktop + WireGuard Defaults (`app/settings/streamingpreferences.cpp`, `app/cli/startstream.cpp`):**
   - `packetSize = 1024` (eliminates Tailscale 1280-MTU `WSASendMsg() 10022` drops).
   - `width = 2560`, `height = 1440`, `fps = 60`, `enableVsync = false`, `absoluteMouseMode = true`.
   - Increased `APP_SEEK_TIMEOUT` from `10s` to `30s` for resilient WAN / DERP handshakes.
3. **AitherOS DarkGlass UI (`app/main.cpp`, `app/gui/main.qml`, `app/gui/StreamSegue.qml`, `app/gui/CliStartStreamSegue.qml`):**
   - Deep `#0A0E14` DarkGlass canvas, `#111827` glass connection cards, `#00E5FF` cyan accent and `#10B981` emerald status badge replacing default grey/purple Material chrome.
   - Displays as **AitherStream** while preserving `QSettings` path compatibility so existing paired host certificates work with zero re-pairing.

## Roadmap (Phase 2–3)

- **Phase 2 (Automatic Seamless Reconnect):** Bounded exponential backoff reconnect on `ML_ERROR_NO_VIDEO_FRAME` / transient WireGuard roam without closing the desktop window.
- **Phase 3 (Native AitherMesh Peer Discovery):** Read live `tailscale status --json` / `adk mesh stream status` peers directly inside `PcView.qml` alongside zero-PIN `awseal` pairing.
