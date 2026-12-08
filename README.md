# ACI-CannaAI-System

**A complete AC Infinity automation system — controllers, cameras, a live
data feed, and AI-agent access — reverse-engineered and open.**

This is the whole stack that runs a real home grow room, published so anyone
with AC Infinity gear can build the same thing:

- **Monitor everything.** Controllers (temperature, humidity, VPD, every
  port and device) *and* the Spectron camera's own sensors — including
  **leaf temperature and leaf VPD** from its thermal sensor, numbers the
  official app barely surfaces.
- **Control the room.** Port modes and values and the controller AI program through the CLI.
- **See the plants.** Pull the Spectron's cloud photos programmatically
  (timed shots included), on a schedule, into your own pipeline.
- **Feed your software.** A 10-minute collector keeps a local JSON feed
  fresh for dashboards and automations.
- **Let an agent run it.** An MCP server plus ready-made agent skills (the
  exact playbooks two different AI agents operate this system with) — the
  "CannaAI" half: twice-daily automated grow checks that combine probe
  readings, leaf readings, and camera photos, and flag disease or pests.

## Best used in conjunction with CannaAI

This repo is the hardware and data layer. It is **best used in conjunction
with [CannaAI](https://github.com/Franzferdinan51/CannaAI)** — the grow
assistant that consumes this system's feed, sensors, and camera photos to
do computer-vision plant diagnosis, grow journaling, tent monitoring, and
breeding tracking. The ACI system keeps CannaAI's eyes and hands in the
tent; CannaAI is the brain that turns the readings into decisions. Each
works alone, but they were built for each other and run together in
production.

## Latest updates — December 2026

- **On-demand snapshot rig reliability fix (2026-12-02, commit
  4359b0d6).** The emulator recreates the harness activity mid-boot; the
  duplicate instance's worker failed its credential-port bind and wrote
  FATAL + DONE into the shared status file, and the client's wait loop
  tore the rig down while the primary worker was mid-session. Fixed with
  a WORKER_STARTED guard + SO_REUSEADDR in the harness and by only
  treating DONE/FATAL as terminal after "CREDS received" in
  `mcp/p2p_client.py`. Live-verified: snapshot succeeds end-to-end,
  connect 0 in 1.2 s, ~75 s total. Full write-up: the final section of
  [docs/SPECTRON-IPC.md](docs/SPECTRON-IPC.md) and the Juno skill.
- **Snapshot main-still drop fixed (2026-12-05 evening).** A live
  attempt acked 200, then a RECONNECT callback killed the main still's
  transfer lane (sub still arrived fine; manual retry succeeded). The
  harness now re-issues the snapshot once in-session when no main
  photoData arrives, `mcp/p2p_client.py` reads the last status match,
  and `mcp/server.py` retries the whole rig once for exactly this
  failure. Write-up: the final section of
  [docs/SPECTRON-IPC.md](docs/SPECTRON-IPC.md).
- **CannaAI companion app — current production state (through
  2026-12-05).** The CannaAI repo this system feeds is at Wave 34. The
  changes that matter to this side of the stack: the vision prompt was
  de-primed (a healthy worked example replaces the magnesium one that
  every model kept copying) with a JSON-only retry on unstructured
  responses (Wave 32); the pinned vision model now self-loads when it
  is catalogued but unloaded (2026-12-03), and the pin itself is the
  locally tuned `minicpm-v-4.7-1b-hemp-agri-v3`; native browser
  confirm/prompt dialogs were replaced with in-app dialogs (Wave 34).
- **Grow-check stage sync (2026-12-05).** The twice-daily grow checks
  that run on this system's data now sync each plant's growth-stage
  record in CannaAI against the stage actually observed, verify by
  read-back, and state the recorded stages in the log — added after an
  audit found stage records still reading "seedling" four weeks after
  seeding while the plants had moved on.

The cameras were the undocumented part. Every public AC Infinity project
covers controllers; the Spectron 3/7 had **zero** public API documentation
— no endpoints, no photo access, nothing. The camera half of this repo
(cloud IPC API + CS2 P2P reverse engineering) was built from a jadx
decompile of the official Android app and live protocol work. See
[docs/SPECTRON-IPC.md](docs/SPECTRON-IPC.md).

## What works today

| Capability | How |
|---|---|
| Controller status (temp / RH / VPD / ports / devices) | `tools/aci.py status` |
| Controller writes (port mode/value, AI program) | `tools/aci.py` — see the safety note |
| Camera sensors — **leaf temp, leaf VPD**, thermal min/avg/max | the `ipc` object in the raw device list, or MCP `spectron_sensors` |
| **Pull camera photos from the cloud** | `tools/aci-photos.py` (read the day-window warning below) |
| Timed photos | arm Auto Photo in the official app once; pull results with `aci-photos` |
| **On-demand photos — SOLVED** | MCP `spectron_snapshot`: the vendor's own SDK library runs in an ephemeral Android emulator on the host Mac and captures main (4K) + sub (1080p) stills — no phone (see below) |
| On-demand photos — legacy fallback | drive the official app over ADB (requires a phone connected): screencap the live view; tap the picture-in-picture preview to swap to the side camera, Refresh, screencap again |
| Always-fresh local data feed | `tools/acinfinity-apifeed.py` + `macos/com.example.acinfinity-collect.plist` (every 10 min) |
| Legacy app-scrape fallback | `tools/acinfinity-collect.sh` (ADB, manual use) |
| Agent access (MCP, stdio, zero dependencies) | `mcp/server.py` — `aci_status`, `spectron_sensors`, `spectron_photos`, `spectron_snapshot` |
| Agent playbooks | `skills/juno/SKILL.md`, `skills/hermes/SKILL.md` |

## What's settled — and what's still open

- **On-demand snapshots: SOLVED (2026-11-16) — run the vendor's own
  SDK library; don't reimplement its protocol.** A full dig first
  established what does *not* exist: there is no cloud capture
  endpoint (the app's Take Photo button is a local grab of the
  rendered stream frame — no cloud call, no camera command), live
  view starts with no session-authorization cloud call, the
  controller exposes no camera trigger surface, and Bluetooth
  reaches only the controller's climate loads. The camera's true
  still capture sends `JSON_CMD_SNAPSHOT_IMG` (48) over its P2P
  session — so the session is the only door. Our reimplemented P2P
  client reproduced every packet byte-for-byte and was still refused
  at the data phase. The genuine `libgqipcsdk.so` from the app,
  hosted in an Android emulator (arm64, on a RAM disk) and driven by
  a small harness that re-declares the app's JNI facade classes,
  connects in ~0.1–1 s: the missing piece was session orchestration
  inside the library — above all the composite connect credential
  `intstr + ":" + key` with flags 122, exactly what the app passes.
  Credentials come from `getP2PInfo` and are fed in-process only.
  Result: main still 3840×2160 and sub-camera still 1920×1080 on
  demand, delivered to the session (they do not appear in the cloud
  photo log). Wired up as the MCP `spectron_snapshot` tool; harness
  sources + the full recipe are in `p2p-research/harness/`, evidence
  in the "Genuine-SDK session" section of
  [docs/SPECTRON-IPC.md](docs/SPECTRON-IPC.md). The ADB/app route
  above is now a legacy fallback. The timed cadence still runs.
- **Native P2P snapshots.** The camera speaks a CS2-networks P2P
  protocol with a proprietary TCP rendezvous. The login handshake is
  **cracked and reproduced byte-for-byte** (see `p2p-research/`), and the
  relay-session-start packet (`TCPRSStart`) has since been reconstructed
  byte-for-byte too, along with every variant the vendor SDK can emit —
  all of them live-tested, including during a co-test with the official
  app's live view streaming. The data phase after the handshake still
  refuses every one of them; the blocker is provably not any client
  packet. `JSON_CMD_SNAPSHOT_IMG` (command 48) is identified. The
  protocol work stands as the map of *why* the reimplementation
  fails — but the working route is the genuine library itself (see
  the on-demand bullet above and `p2p-research/harness/`), and the
  MCP `spectron_snapshot` tool is implemented on top of it.
- **Cloud settings writes** (`/api/ipc/setting`) are auxiliary/legacy:
  the write repository is wired only into the app's plant-AI screens,
  and the real settings UI executes over the P2P channel. Live-tested:
  camera-executed settings fail downstream (500) or fail validation
  (999999); the one write that returns 200 is a server-owned display
  preference. Root cause and the full probe matrix are in the dossier.

## ⚠️ The one trap that will waste your evening

`POST /api/ipc/photoLogs` **only answers day-aligned windows** — one
calendar day per query (`startTime` = local midnight in epoch seconds,
`endTime = startTime + 86399`). Ask for a wider window and it silently
returns `[]` even when photos exist. Categories are overlapping filters,
not partitions — dedupe by `photoTime`. Full contract:
[docs/SPECTRON-IPC.md](docs/SPECTRON-IPC.md).

## Setup

You need: Python 3.9+, an AC Infinity account, and your own gear.

```bash
# 1. Log in — prompts for your account email + password, stores ONLY the
#    resulting token at ~/.config/aci/token.json (mode 600).
python3 tools/aci-login.py

# 2. Find your device IDs.
python3 tools/aci.py controllers     # controllers
python3 tools/aci.py raw             # the camera is the `ipc` object inside
                                     # your tent controller — copy its devId

# 3. Point the camera tools at YOUR camera.
export ACI_CAMERA_DEV_ID="YOUR_CAMERA_DEV_ID"
export ACI_TENT_DEV_ID="YOUR_CONTROLLER_DEV_ID"   # only for tools/ml-pause.py

# 4. Use it.
python3 tools/aci.py status
python3 tools/aci-photos.py --days 2 --download ~/spectron-photos

# 5. (Optional, macOS) keep the data feed fresh: edit the paths in
#    macos/com.example.acinfinity-collect.plist to your install, copy it to
#    ~/Library/LaunchAgents/, and `launchctl load` it.
```

**Your token is full account access.** It lives in
`~/.config/aci/token.json` — never commit it, never share it. (It's in
`.gitignore` here on purpose.) Every ID in this repo is a placeholder for
the same reason: the published code was scrubbed of the original system's
real device IDs, and yours stay yours.

## MCP server

Pure-stdlib stdio MCP server — point any MCP client at it:

```json
{
  "mcpServers": {
    "ac-infinity": {
      "command": "python3",
      "args": ["/path/to/ACI-CannaAI-System/mcp/server.py"],
      "env": { "ACI_CAMERA_DEV_ID": "<your camera devId>" }
    }
  }
}
```

See [mcp/README.md](mcp/README.md) for the tool list and protocol notes.
For deferred agent calls, discover the action with `tool_search` and use
the exact result name with `tool_call`. The table uses raw MCP IDs.

## Layout

- `tools/` — `aci.py` (controllers + raw API), `aci-photos.py` (photo log
  pulls), `aci-login.py` (token setup), `acinfinity-apifeed.py` (the local
  data feed), `acinfinity-collect.sh` (legacy ADB scrape fallback),
  `ml-pause.py` (pause helper for the grow dashboard).
- `mcp/` — the MCP server (`server.py`; `p2p_client.py` is the snapshot
  client's drop-in slot).
- `skills/` — the agent playbooks this system is actually operated with:
  the full operations skill (`juno/`) and a second agent's variant
  (`hermes/`). Start with these if you want an AI running your room.
- `macos/` — the LaunchAgent that runs the data feed every 10 minutes.
- `docs/SPECTRON-IPC.md` — the full camera dossier: endpoints, auth, traps,
  settings command codes, P2P state.
- `docs/spectron-research-report.md` — the research pass behind the camera
  work: what exists publicly (nothing), the Spectron 3/7 platform identity,
  and how the P2P stack was identified.
- `p2p-research/` — the P2P reverse-engineering trail: notes, the DevLgn/relay
  spec, extracted crypto tables, SDK emulation scripts (`emu*.py`), and the
  live probe stages (`stage*.py`). Research code — it hardcodes nothing of
  yours; set `ACI_CAMERA_DEV_ID` and it fetches your own P2P info at runtime.

## Safety

The read paths are safe to run anytime. The controller **write** commands
change real grow equipment (lights, fans, humidifiers) — a wrong change
costs plants, not tokens. Use them deliberately.

## Credits

Built by **Franzferdinan51** and **Juno** (his AI agent), 2026, against
their own gear and account. Protocol facts about the vendor SDK
(init-string table, session S-box, directory servers) were extracted from
the official Android app.

This project also stands on earlier community work on AC Infinity's
unofficial cloud API — all of it controller-focused, and all of it worth
your time if you run these controllers:

- **[dalinicus/homeassistant-acinfinity](https://github.com/dalinicus/homeassistant-acinfinity)**
  — the Home Assistant integration; its API client was the reference this
  project's `aci` tooling was first built against. (Its issue #156 is an
  open request for Spectron video support — the camera work in this repo
  is, as far as we can tell, the first public answer to it.)
- **[ober37/ac-infinity-mcp](https://github.com/ober37/ac-infinity-mcp)**
  — an MCP server for the controllers with the most complete public
  write-up of the cloud API (`docs/API.md`).
- **joshuaseidel's fork** of the Home Assistant integration — its AI+
  controller data reference (100+ data points) helped map the AI-program
  settings.

The Spectron camera half — the `/api/ipc/` cloud endpoints, the photo
pulls, and the CS2 P2P reverse engineering — had no public prior work to
build on and is original to this repo.

## License

MIT — see [LICENSE](LICENSE).
