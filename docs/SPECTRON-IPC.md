# Spectron IPC — AC Infinity camera API dossier

Reverse-engineered 2026-11-16 by Juno (jadx decompile of the official Android
app v2.1.1 + live probing against the author' own account/camera). No public
documentation of this API exists anywhere as of this writing — every community
AC Infinity project covers controllers only. This file is the reference.

## The device

- Spectron 7 (AC-APM7), a UIS child of the 3x3 Tent Controller AI+.
- In `devInfoListAll` it appears as the tent device's `ipc` object:
  devType 10001, devId YOUR_CAMERA_DEV_ID, devCode YOUR_CAMERA_CODE,
  devMacAddr YOUR_CAMERA_MAC_ID, hardwareVersion 1.0.0, fw 1.3.5 at setup
  (the author updated the firmware 2026-11-16 evening).
- FCC: Spectron 3 (AC-APC7) and Spectron 7 are one electrically identical
  platform (AC Infinity's own model-confirmation letter, FCC 2AXMF-APC /
  2AXMF-APM; ODM Guangdong Seneasy; FCC test SW V1.3.2 / HW V1.1). Anything
  learned here applies to both.
- The camera announces NOTHING on the LAN: no mDNS/SSDP/ONVIF/RTSP (Home Link
  discovery + app decompile both confirm). Live view is P2P only.

## Cloud API contract (verified live)

Host: `https://www.acinfinityserver.com`
Auth: header `token` = the **`user_id`** value in `~/.config/aci/token.json`
(the file's keys are `user_id` and `email` — there is NO key named `token` or
`appId`; probes that read a guessed key sent an empty token and got 403s).
Shape for all IPC reads: **POST, parameters in the QUERY STRING, empty body.**
Do NOT send the `minversion` header to /api/ipc/* (it reroutes to a gateway
that 404s them).

| Endpoint | Params | Returns |
|---|---|---|
| POST /api/ipc/photoLogs | devId, startTime, endTime (epoch **seconds**), category 0–5 | photo records (see below) |
| POST /api/ipc/photoLogsDate | same | list of date strings that have logs ("2026-11-16") |
| POST /api/ipc/getSettingInfo | devId | full 51-field settings record |
| POST /api/ipc/getP2PInfo | devId | P2P DID + license + key + init string + crcKey — **credentials; never log or print them** |
| POST /api/ipc/getServerIp | devId | IPC socket gateway (serverDomain gwipc-us.acinfinityserver.com, socket port 6667) |
| GET /api/ipc/alerts | devId | alert list (empty so far) |
| POST /api/ipc/querySdCardInfo | devId | **500 even with correct auth** (unresolved, non-critical) |

### photoLogs semantics — the traps that cost hours

1. **Day-aligned windows ONLY.** The server answers one calendar day per
   query: startTime = local midnight, endTime = startTime + 86399 (this is
   exactly how the app's album queries — AlbumPopup.queryTimedPhotoLogs).
   A wide multi-day window silently returns `[]` even when photos exist.
   The date-index endpoint (photoLogsDate) contradicts an empty wide-window
   result — if the dates list is non-empty, photos exist; re-query per-day.
2. **Categories are overlapping filters, not partitions.** The same photo
   appears under several categories (0,2,3,5 returned identical records;
   category seems to be the app's "photo type" filter). Query all of 0–5
   and dedupe by `photoTime`.
3. Record fields: `photoTime` (epoch seconds), `downloadUrl` (signed S3 URL,
   bucket aci-ipc-prod, 7-day expiry — download promptly), `thumbsUrl`,
   `rid`, `temp`.
4. **Manual captures from the app DO upload** (verified 2026-11-16: three
   shots from one app session — main-cam 4K + under-canopy — all pulled).
   Both cameras (main + UVC under-canopy) land in the same log.
5. Photos carry a burned-in "AC INFINITY" watermark + timestamp (main cam).

Tool: `aci-photos` (Mac ~/bin/aci-photos; master in this directory) —
iterates day windows, dedupes, lists and `--download DIR`.

### Sensor data (no IPC call needed)

The camera's sensors ride inside the `ipc` object of `aci raw`
(devInfoListAll), ×100 ints: thermalImagingSensorOnline, thermalCenter
(= leaf temp, °C×100; mirrored in insideTemp/insideTempF), thermalAvg/Min/Max,
climateSensorOnline, temperatureF, humidity, vpdnums (leaf-aware VPD).
First read 2026-11-16: leaf 63.0°F vs 71.7°F air; cam VPD 0.70 vs probe 0.82.

### Settings — read works; writes root-caused (cloud write path is auxiliary — see the resolved matrix below)

- getSettingInfo fields of note at setup: autoPhotoStatus 0,
  autoPhotoInterval null, timeInterval null, timeLapseStatus 0,
  uvcAutoPhotoStatus null, uvcAutoPhotoInterval 60, uvcAutoPhotoUpload 1,
  videoResolution 5, timeZone "GMT+5" (stored value — do not "fix").
  Backup of the original record: Mac ~/cannaqwen-v3/ipc-settings-orig.json.
- Write endpoint: POST /api/ipc/setting, form-encoded map
  {fields…, devId, cmd}. cmd codes (from IpcSettingRepository):
  51 timelapse, 59 auto-photo status, 516 side-cam auto-photo, 58 timezone,
  510 resolution, 512 plant AI, 514 temperature display, 515 sensor readings.
- **WRITE MATRIX — RESOLVED 2026-11-16 late (phone-free trigger dig).**
  Exact app construction (IpcSettingRepository): form map = ONLY the
  setting field(s), then devId, then cmd appended last; POST
  /api/ipc/setting @FormUrlEncoded. cmd 512 routes to the service's
  updateCamareAI method (15 s timeouts); all other cmds → updateSettingInfo
  (60 s). Full cmd table: 51 timelapse, 52 videoMode, 53 mirrorMode,
  54 watermark, 55 displayDataRate, 56 fillLight, 57 indicatorLight,
  58 timeZone, 59 autoPhotoStatus, 510 videoResolution, 511 eject SD,
  512 plant-AI {plantAi, aiVisionOverlay, tentDoorOpen}, 514 unit,
  515 sensorReadings, 516 uvcAutoPhotoStatus, 517 sideCamera.
  Live no-op probes (values = current getSettingInfo values), classic
  token header: **cmd 515 → code 200 "success"** (the ONLY success — a
  server-owned display preference); **cmds 54, 59, 516 → code 500**
  (server attempts and fails downstream); **cmds 52, 53, 55, 56, 57, 58,
  510, 514 → code 999999** (validation rejection). Extra form field
  (appId) poisons any write → 999999. Params in query string + empty
  body → 500. Mode-A headers (minversion:"", devType:"") change nothing.
  Trigger test: cmd 59 {autoPhotoStatus=1} and cmd 516
  {uvcAutoPhotoStatus=1} writes + photoLogs polling ×3 each — **no
  off-cadence photo**; full-day audit confirms every 2026-11-16 photo
  after 19:20 sits exactly on the :20/:52 timed cadence. Root cause:
  the cloud write path is auxiliary/legacy — in app v2.1.1 the settings
  UI executes via IpcSettingViewModel → P2P CmdSync callbacks, and
  IpcSettingRepository is injected ONLY into the plant-AI Knowledge
  ViewModels. Camera-executed settings are P2P-only by design.
- The signed refresh-token mode (RefreshTokenInterceptor Mode B) is
  **unreachable in practice**: um7.fetchNewTokenIfNeeded has NO callers
  in the decompile; POST /api/auth/newToken → 404 (Spring "No message
  available"), POST /auth/newToken → nginx 405. Not the missing piece.
- The app syncs settings to the camera over its P2P channel
  (GqClient.setTakePhotosRegularly(0, interval, …) fires when auto-photo
  is enabled) — a cloud write alone was never going to arm the camera.
- State 2026-11-16 evening (updated): the author enabled timed photos in the
  app; cloud settings still read autoPhotoStatus 0, BUT unattended photos
  DID land (~1 h spacing, verified visually) — the app arms the camera
  over its P2P channel and the cloud record simply doesn't reflect it.
  Timer arming is proven only by a photo arriving while nobody is in the
  app — which is now the observed state.

## P2P (phases 1–2: rendezvous CRACKED, hand-rolled data phase refused — SOLVED in phase 3 via the genuine library; see the final section of this file)

- **Confirmed: CS2 PPCS.** Both app native libs (libgqipcsdk.so,
  libgqipcsdk_v1.so) embed the CS2 SDK (internal cs2p2p_* symbols, full
  PPCS_* error table). Java layer: GqSdk.init(SY, APP_ID, intstr) +
  GqClient.nativeConnect(did, keyStr, enableLanSearch, byServerString) —
  this fork authenticates connects with the per-device **key (DSK)** from
  getP2PInfo. TUTK ruled out.
- Extracted + validated (in ~/workspace/spectron-pppp/tables.json): the
  54-byte InitString LUT (brute-forced from the .so; the account init string
  decodes to 3 AWS directory servers us-east-2/us-east-1/us-west-1) and the
  256-byte session S-box (byte-identical to aiopppp's published XOR1 table).
- The classic UDP path is vestigial in this fork — directory servers answer
  NOTHING on UDP. All 3 directory IPs serve **TCP 443**.

### Wire format (all byte-verified against the SDK via Unicorn emulation)

- **TCP envelope** (every TCP packet): head = `{len u16BE, 0x68, 0x00,
  keyA[2] random, CheckCRC[2]}` + payload, where payload =
  RelayEnc(PropEnc(inner)). PropEnc = the session S-box cipher (tables.json
  @0x26d75) keyed by a string; layer 1 key = the **DSK** (getP2PInfo `key`,
  copied into the session at Connect_Do from the after-`:` part of the
  `intstr + ":" + key` string Java passes). RelayEnc = PropEnc keyed by
  `"%02X%02X" % keyA`. CheckCRC = dual-ended rolling XOR seeded "CS"
  (verified against the raw listing over 300 random inputs).
- A **NoEncrypt envelope** variant exists (head keyA/CRC zeroed, payload =
  PropEnc only) — used by a parallel send family; the live servers reject
  it for the data phase too (tested).
- **CRCEnc** (DevLgn bodies): the client path runs it with an **EMPTY**
  key (the (1,3,5,7) stride schedule) — `cs2p2p_gCRCKey` is only installed
  device-side by the license check. getP2PInfo's `crcKey` field is never
  passed to the SDK by the app.

### The rendezvous handshake — SOLVED and reproduced live

The client uses the **plain (non-DSK) RlyReq**, not the DSK variants and
not DevLgn (DevLgn is the *device-side* login; the directory kills it from
a client). On one TCP connection to any directory server:

1. **TCPRlyPreReq** then **TCPRlyReq** — inner type **0x53**, 52-byte body:
   header `F1 53 00 34`; UID (prefix strncpy 7 @+0, serial u32BE @+8,
   check strncpy 7 @+12); my sockaddr (wire form: family u16BE, port
   u16LE, IPv4 octets reversed) @+0x14; flag byte (gNetInfo[3], 0 works)
   @+0x1C; bytes {05 06 01} @+0x2D; flag2 @+0x30 (PreReq=0, RlyReq=1).
   My reconstruction is **byte-identical** to the SDK's own
   Proto_TCPSend_TCPRlyReq output (golden emulation).
2. Server replies **RlyReqAck** (type 0x55, result=0) twice (sub=0, sub=1),
   then **RlyRdy** (type 0x52, 52 B). RlyRdy body: device UID (20 B), a
   **4-byte per-session token @+0x14**, and a sockaddr @+0x18 naming a
   **relay node** (two alternating AWS IPs seen, port 443).
3. The directory connection is a **pure rendezvous service**: it answers
   repeated RlyReq pairs indefinitely, stays open ≥24 s in silence — and
   **instantly closes (clean FIN) on ANY other packet type**.

### The data phase — precise blocker (phase 2, 2026-11-17)

Everything after RlyRdy was reconstructed from the SDK and golden-verified
(DC Req 76 B type 0xDC/D1 01; DC Cmd type 0xDC/D1 11 with 76-byte header;
DRW type 0xD0; Alive F1 E0; TCPRSLgn type 0x50 with token + relay-IP quad
+ sockaddr; JSON envelope `{"version":"1.0","ack":false,"seq":%u,
"cmd":%d,"def":"…"}`; **command numbers: AUTOPHOTO_SET=47 (two int args:
enable, interval), SNAPSHOT_IMG=48 (no args)**) — and every live variant
was refused:

- Directory connection, post-RlyRdy: DC Req, DC Cmd, DRW (bare JSON /
  DC-wrapped / bare DC), Alive, TCPRSLgn, DevLgn — in full **and**
  NoEncrypt envelopes, on one server, on all 3 simultaneously → FIN.
- Relay node (from RlyRdy): bare TCP connect holds silently, but any
  first packet (TCPRSLgn in 5 envelope/key variants, RlyReq) → **RST**.
- UDP datagrams (6 forms) to relay + directory :443 → silence.

Two untested explanations remain, in order of likelihood:
1. **The camera's relay data binding is only live while/recently after
   the app holds a session.** Every probe ran hours after the last app
   use; RlyRdy may be served from a stale registration. Test: probe
   while the author holds the app's live view open.
2. An extra client→relay binding packet sent via function-pointer
   dispatch not yet identified (the one unresolved sender is
   TCPRSStart, whose argument layout is struct-based).

**Superseded 2026-11-16 late:** both explanations were overtaken by
testing — co-tests run while the app held a live session (explanation
1) were still refused, and TCPRSStart was fully reconstructed and
live-tested in every form the SDK can emit (explanation 2) without
opening the phase. The actual answer was neither: it was the session
orchestration only the genuine library performs. See "Genuine-SDK
session" at the end of this file.

The SDK's documented data path is PPCS_Write → thread_send_DRW with the
session key (= DSK) — so when the binding is live, DRW/DC as built here
is the expected shape. Full evidence trail: stage4–stage27 scripts +
emu*.py harnesses in ~/workspace/spectron-pppp/ and Mac ~/pppp-dig/.

### Command surface

61 JSON_CMD_* names; the JSON command template and the 62-entry command
table (in the .so) give: SNAPSHOT_IMG = cmd **48**, AUTOPHOTO_SET = cmd
**47** (args: enable, interval), plus SETTINGS_GET, SDCARD_GET,
VPD_DATA_GET, VIDEO_START, TIMELAPSE_SET, etc.

### Timed photos — WORKING (via the app's own P2P sync)

the author enabled timed photos in the app; the app syncs the setting to the
camera over its P2P channel (the cloud record still reads
autoPhotoStatus 0 — it does not reflect P2P-side arming). Verified
2026-11-16: unattended shots landed in the cloud log at ~1 h spacing
(19:20 ET main cam, 19:52 ET under-canopy; the 19:52 frame was downloaded
and visually verified — the current crop seedlings in the tent). Pull them with
`aci-photos` like any other cloud photo.

## Decompile workspace

Mac ~/aci-re/: jadx 1.5.6 (~/aci-re/jadx/), dexes (~/aci-re/dex/), outputs
out5–out10. Key sources:
- out7 …/common/data/api/IpcApiService.java — the retrofit IPC interface
- out7 …/common/data/repository/IpcRepository.java — call wrappers
- out9 …/ipc/data/repository/IpcSettingRepository.java — setting writes + cmd codes
- out9 …/ipc/popup/AlbumPopup.java — album query shape (day windows)
- out9 …/ipc/domain/vm/IpcSettingViewModel.java — P2P sync side-effects
- out6 …/acinfinity/HeaderInterceptor.java — app header set
- out5 defpackage/ou5.java — RefreshTokenInterceptor (minversion/devType)
APK banked at ~/workspace/aci-apk/com.eternal.acinfinity.apk.

## Research (2026-11-16, sourced)

Full report: ~/workspace/research_notes/spectron-camera-api-research-20261116-2354/report.md
Headlines: zero public IPC documentation; controllers-only community projects
(dalinicus HA, ober37 MCP — API.md has no camera endpoints); Spectron 3 = 7
hardware per FCC; PPPP/CS2 attribution from DID + license fingerprints;
one reviewer runs Spectron 7 timed photos at 6 h intervals; no public reports
of toggles not sticking or firmware resetting camera settings.

## Phone-free trigger dig — 2026-11-16 late (routes 1–4, ALL NEGATIVE)

Requirement: an on-demand trigger with no phone dependency (Mac/Robin/
Home Link hosting all approved). Verdict: **NOT FOUND.** Detail per route;
full log in the goal progress.md.

- **Route 1 — live-start cloud trace: no missing call exists.** The full
  IpcApiService surface was enumerated. Live-view startup's cloud calls
  are ONLY: GET /api/ipc/intstr (SDK-init, account-level; verified live
  200 — same init-string data getP2PInfo already provides), getP2PInfo,
  getServerIp, getSettingInfo. No session-authorization / live-token /
  open-stream endpoint exists anywhere in the app. IpcDeviceSession
  makes zero cloud calls. A missing REST call does NOT explain the
  standalone-P2P data-phase refusal.
- **TAKE PHOTO button — traced end-to-end (the author' ask).** Chain:
  IPCPlayerCover.rtvTakePhoto → clickWithTrigger (synthetic vx2) →
  IPCPlayerCover.initView$lambda$10 → player view resetToDefault() →
  SmartCameraViewModel.onTakePhotoClicked(View) →
  requestPermissionAndCreateFile(ctx, "Image/Snapshot", …) →
  C01001: ViewHardwareRecorder.captureSingleFrame(videoView, path) →
  onTakePhotoClicked$1$1$1: PhotoAnimation effect + toast "photo saved
  to your phone's gallery". **It is (c): a purely local grab of the
  currently rendered stream frame, saved phone-locally. No cloud REST
  call, no P2P command.** The camera's true still capture is a SEPARATE
  path (HD photo mode): PhotoRequestCoordinator (MANUAL lane) →
  HDPhotoManager.capturePhoto/captureMainPhoto/captureSubPhoto →
  GqClient.snapshotImg/subSnapshotImg → JNI nativeSnapshotImg →
  JSON_CMD_SNAPSHOT_IMG (48) over the P2P session; frame returns over
  P2P. Also zero cloud REST. **There is NO photo upload endpoint in the
  app** — the only /api/ipc/upload* route is upload/deletePhotos
  (delete). App-triggered captures appear in cloud photoLogs because
  the CAMERA uploads its own captures device→cloud.
- **Route 2 — setting writes:** see the resolved write matrix in the
  Settings section above. No cloud write arms or fires a capture.
- **Route 3 — controller surface: nothing.** Live `aci raw`: no
  `ipcSetting` key anywhere in the account device data (ober37's
  "always-null" = absent here); no photo/snap keys at all. The tent
  controller's record embeds the camera's descriptive device-info
  object (flags: cameraSeries, ipcPro, mqttIPC, pauseCamera state) —
  no settings or trigger surface. All decompiled camera actions
  (pauseCamera, lockUnlockIpc, rebootIpc, modIpcName, formattedSdCard)
  are camera-devId-addressed via /api/ipc/*. Home Link in-home
  discovery corroborates: no local advertisement from camera or
  controller (cloud-only by design); Home Link cannot do BLE control
  or UDP/multicast control traffic in any case.
- **Route 4 — BLE: not plausible as a trigger.** hunterjm's
  ac-infinity-ble (v1.0.0) + HACS integration speak BLE to the
  CONTROLLER: per-port climate loads (fan/light/number/output/switch
  entities), telemetry, modes. No camera entity or capture function
  exists in that stack; the README explicitly excludes "secondary
  device functions". The camera is not a BLE peripheral — it is a
  Wi-Fi/UIS device driven via cloud/P2P. Reaching it via BLE would
  require undocumented protocol RE in the APK's base.protocol with no
  supporting evidence, a BLE host within ~30 ft of the tent (the Mac
  is not), and winning the controller's single-BLE-client slot from
  the phone app. Scoped and closed.
- **USB lead: CLOSED by the author** — the camera's USB plug is power
  only; no plug-in test will happen.
- **What remains:** the timed-photo cadence (:20 main / :52 side ET)
  is the only phone-free capture mechanism that exists in this
  system's design; the ADB/app route stays a fallback only. Any
  future on-demand path would have to come from the native-P2P data
  phase opening (blocked vendor-side, protocol space exhausted) or a
  future app/firmware change adding a cloud capture endpoint.

## Genuine-SDK session — 2026-11-16 late (PHASE 3: SOLVED, phone-free on-demand WORKS)

The one angle phases 1–2 never tried: run the vendor's own library
instead of a reimplementation. Hosted on the Mac in an Android emulator
(arm64 API-34 google_apis image on a 14 GB RAM disk — Mac disks are
near-full; AVD + SDK on RAM, detached after, zero footprint), a minimal
harness APK re-declares the app's JNI facade classes
(com.eternal.media.client.{GqSdk, GqClient, GqProtocolHead}, identical
signatures) so the genuine libgqipcsdk.so binds unchanged. Credentials
(did/intstr/key from getP2PInfo) are fetched in-process by a host feeder
and handed to the app over an adb-forwarded loopback socket — never on
disk, never logged.

App call sequence reconstructed from the decompile (v2.1.1):
GqSdk.openLog(5) → nativeInit(0, "Android_"+android_id, intstr, false)
→ nativeCreate (+ setAutoReconnect(true,-1), setCmdTimeout(10000)) →
setCallbackEnabled(0,1,4,5) → nativeConnect(handle, did,
intstr + ":" + key, 122, null) — the composite credential and flags
122 are what every app call site passes (configureConnection);
byServerString is null. Then nativeLiveStart / nativeSnapshotImg /
nativeSubSnapshotImg(handle, 0, cb).

LIVE RESULTS (6/6 sessions, 2026-11-16 23:44–23:54 ET): init 0,
connect 0 in 108–1132 ms, checkConnection 0, heartbeat 0.
- Live stream: _onNativeData type 1, HEVC 1920x1080 ~15 fps (I ~130 KB,
  P ~1-2 KB); concatenated payloads decode directly in ffmpeg. Frame
  extracted + verified: in-frame overlay 11/16/2026 11:44:25 PM ==
  wall clock at capture.
- Main still: snapshotImg → cmd ack {"cmd":786, code 200} ~0.2 s →
  type-4 callback ~3 s later: single JPEG 3840x2160, ~2.0–2.1 MB.
  Verified fresh (overlay 11:47:18 PM). Works before live start and
  while live runs.
- Sub still: subSnapshotImg(handle, 0, cb) → ack {"cmd":804, code 200}
  → type-5 callback: JPEG 1920x1080, 237,840 B (soil-level view,
  verified). With int=1 the camera answers {cmd 804, code 408 TIMEOUT}
  and the call returns -408 — the app passes 0.
- Teardown clean every run (liveStop/disconnect/cleanup all 0).
- SDK-triggered stills are delivered to the session only; they did NOT
  appear in the cloud photo log (checked ~23:52; last entry 23:20
  timed shot).

Why it works: our packets were already byte-identical; the blocker was
session orchestration that only the genuine library performs. Full
recipe + harness sources + evidence frames:
~/workspace/spectron-pppp/harness/ (README.md is the MCP-wiring
recipe). spectron_snapshot is IMPLEMENTED on exactly that recipe
(mcp/server.py v1.1.0 + p2p_client.py) and live-tested end-to-end
through the MCP tool on 2026-11-17 ~00:05 ET: 71.5 s total, connect 0
in 172 ms, main still overlay-verified 00:05:05 AM, sub still
delivered (near-black at night — the sub cam has no IR). One earlier
test attempt stalled at connect inside the SDK's auto-reconnect; the
tool now saves status + logcat diagnostics on failure.

## Snapshot rig reliability fix — 2026-12-02

The rig later died with `FATAL BindException EADDRINUSE` on the harness
credential port 18777. Root cause was NOT a port conflict: the emulator
recreates the harness activity mid-boot (configuration change), the
duplicate instance's worker failed its bind and wrote FATAL + DONE into
the shared status.txt, and p2p_client's wait loop broke on those lines
within ~1 s — tearing down the rig while the PRIMARY worker was
mid-session (one run died pre-INIT, the other mid-connect). Fixes,
live-verified 2026-12-02 (snapshot success, connect 0 in 1.2 s, 75 s
total): (1) harness MainActivity has a static AtomicBoolean
WORKER_STARTED guard — a duplicate activity instance starts no worker
and writes nothing — plus SO_REUSEADDR on the bind; (2) p2p_client's
capture loop only treats DONE/FATAL as terminal when they appear AFTER
"CREDS received" in the status text. If the bind error ever returns,
check for duplicate-activity status lines before hunting for a process
holding the port — nothing on the host ever held 18777. The code fix
shipped in commit 4359b0d6; this section and the agent skill now carry
the write-up that commit was missing.

## Main-still drop + automatic retries — 2026-12-05

Observed live (Hermes, via the cannaai-system plugin): a snapshot
attempt connected fine, the main snapshot command acked 200, then a
RECONNECT callback (a=-12) fired ~13 s in and the main still's data
never arrived — `SNAPSHOT photoData count=0` after the full 45 s wait —
while the sub still, requested afterwards, arrived normally. A manual
retry succeeded. The transfer lane for the large main still can drop
mid-capture even when the session and the sub lane are healthy.

Fixes (all live-verified the same evening; a clean run now completes
in ~72 s with connect 0 in ~130 ms):
1. Harness (snapshot-only mode): if the main photoData count is still
   0 after the first wait, the snapshot command is re-issued once in
   the same session (SNAPSHOT_RETRY lines in the status log), and the
   canonical `SNAPSHOT photoData count=` line is printed again last.
2. `mcp/p2p_client.py`: `_parse_status` now takes the LAST match for
   each code, so a retry's outcome supersedes the failed first
   attempt's lines.
3. `mcp/server.py`: `spectron_snapshot` automatically retries the
   whole rig once when — and only when — the failure is
   "no main still arrived"; the result carries an `attempts` count.
   Deterministic failures (setup, credentials, connect) are not
   retried.
