# Camera Overlay for Samsung TVs

[![License: GPL v3](https://img.shields.io/badge/License-GPLv3-blue.svg)](LICENSE)
[![MBS Integrations](https://img.shields.io/badge/MBS_Integrations-mbsintegrations.ie-73dbe2)](https://mbsintegrations.ie)

Show a live camera as a small picture-in-picture over what you're watching on a **Samsung Tizen TV**, such as Sky or another media box on HDMI. Home Assistant decides when it appears. It closes after your chosen time or when you press BACK, and the HDMI programme carries on underneath, sound included.

> **This is the Samsung Tizen branch** of [LG Camera Overlay](https://github.com/mbsintegrations/LG-Camera-Overlay) by MBS Integrations. The LG webOS version, with its setup wizard, release downloads and test record, lives on that project's `main` branch. This branch shares its relay, Home Assistant blueprints and 1.2.0 features, and adds a Samsung TV app.

## What it does

- Shows a live camera in a picture-in-picture over the HDMI input, with the seconds remaining in its corner. The TV stays on that input, and its sound carries on.
- Lets Home Assistant show the camera from a dashboard button or an automation, such as a person detection or doorbell press.
- Closes after the chosen time, counted from when the picture appears, or when you press BACK on the Samsung remote.
- Lets you set the picture's position (any corner or the centre), size, distance from the edge, border and colour, and an optional camera label, all from Home Assistant without rebuilding anything.
- Works with the project's alert automation (cooldown, doorbell priority) and its shared **Pause camera overlays** switch, including pausing on a schedule.

## What you need

- **A Samsung Tizen TV - Older Orsay models will not work** with your box on an HDMI input. Apps built into the TV (Netflix on the Samsung itself) can't be overlaid. See [compatibility](#compatibility).
- **Home Assistant**, with its built-in **Samsung Smart TV** integration. No HACS integration is needed.
- **A camera or recorder with an RTSP/RTSPS stream**, and its username and password. For automatic alerts, a detection or doorbell signal must also reach Home Assistant. See [how detections work](docs/DETECTION-FLOW.md).
- **An always-on computer for the relay,** which converts the camera stream for the TV. A Raspberry Pi works, and it can be the one running Home Assistant. See [hosting](docs/HOSTING.md).
- **A Mac or PC with Tizen Studio** and a **Samsung account**, to build and install the TV app. You need them to build the app or renew the certificate.

**[Start here: Samsung installation guide](docs/SAMSUNG-TIZEN.md)** · [Choose your setup](docs/START-HERE.md) · [Installation reference](docs/INSTALL.md) · [Home Assistant setup](docs/HOME-ASSISTANT.md) · [Troubleshooting](docs/TROUBLESHOOTING.md) · [Test results](docs/VALIDATION.md)

## How it works

Samsung doesn't let apps draw over other apps. Instead, the overlay app runs full-screen and uses Samsung's TVWindow API to keep the HDMI input playing **behind** a transparent page, with the camera drawn on top.

- **The app stays open between alerts.** When the time is up, the camera disappears and the HDMI picture carries on. Later alerts appear without the TV's app loading screen.
- **Video never goes through Home Assistant.** The relay pulls the camera stream and converts it for the TV. Home Assistant only sends "show this camera" and, if needed, opens the app.
- **The relay starts the camera feed as soon as Home Assistant asks**, and stops it when no TV is watching.

### System architecture

Every box below is a real component of the Samsung setup, and every arrow is a real network call, API call or cable. Solid arrows are used on every alert; dotted arrows are used only at install time, at startup or for monitoring. The numbers match the [connection table](#connections-and-why-each-one-exists).

```mermaid
flowchart LR
  subgraph SRC["Cameras and detection"]
    CAM["IP camera or NVR<br/>RTSP / RTSPS stream"]
    DET["Detection source<br/>camera AI, NVR, doorbell or sensor"]
  end

  subgraph HA["Home Assistant"]
    INT["Camera / NVR integration<br/>e.g. UniFi Protect"]
    AUTO["Alert automation<br/>camera-alert.yaml<br/>cooldown timer, doorbell priority"]
    PAUSE["Pause camera overlays<br/>input_boolean, optional schedule<br/>pause-overlays.yaml"]
    SCRIPT["Samsung camera script<br/>samsung-camera-overlay.yaml<br/>switch on? TV on?"]
    REST["rest_command<br/>camera_overlay_show<br/>camera_overlay_launch"]
    STV["Samsung Smart TV integration<br/>media_player entity"]
  end

  subgraph HOST["Relay host: Raspberry Pi, Docker or other always-on computer"]
    RELAY["Node relay: relay/relay.cjs<br/>HTTP + WebSocket on 0.0.0.0:8766<br/>token check, pending request per TV"]
    FF["FFmpeg<br/>RTSP to MPEG-1 video in MPEG-TS<br/>768x432, 25 fps, no audio"]
    CONF[("private/config.json<br/>token, sources, tvs")]
  end

  subgraph TV["Samsung Tizen TV"]
    LAUNCH["TV app launcher<br/>REST API on port 8001"]
    subgraph APP["Overlay app MbsCamOvly.CameraOverlay (tizen/)"]
      LOOP["app.js<br/>request check every 1 s,<br/>countdown, BACK key"]
      PLAYER["JSMpeg player<br/>canvas picture-in-picture,<br/>top layer"]
      TVW["TVWindow API<br/>tv.window privilege"]
    end
    HDMIIN["HDMI input<br/>full-screen, behind the page"]
  end

  BOX["Set-top box<br/>Sky, Apple TV, SHIELD"]
  REMOTE["Samsung remote"]
  BUILD["Build computer<br/>Tizen Studio + scripts/build-tizen.cjs"]

  DET -->|"① vendor event or sensor change"| INT
  INT -->|"② trigger: off to on, or ring event"| AUTO
  PAUSE -.->|"③ blocks alerts while on"| AUTO
  AUTO -->|"④ runs the chosen camera's script"| SCRIPT
  STV -.->|"⑤ TV state: on / off"| SCRIPT
  SCRIPT -->|"⑥ show, then launch"| REST
  REST -->|"⑦ HTTP POST /show/TOKEN/tv_id<br/>JSON camera, label, duration, width,<br/>hdmi, position, margin, border, detectedAt"| RELAY
  REST -->|"⑧ HTTP POST :8001/api/v2/applications/<br/>MbsCamOvly.CameraOverlay"| LAUNCH
  LAUNCH -->|"⑨ launch, or appcontrol event if already open"| LOOP
  RELAY -->|"⑩ spawn on /show (20 s prewarm)<br/>or on WebSocket connect"| FF
  CAM -->|"⑪ RTSP over TCP, usually port 554"| FF
  FF -->|"⑫ MPEG-TS on stdout"| RELAY
  LOOP -->|"⑬ HTTP GET /pending/TOKEN/tv_id<br/>every second, answer 200 JSON or 204"| RELAY
  RELAY -->|"⑭ WebSocket /live/TOKEN/camera/tv_id<br/>binary MPEG-TS"| PLAYER
  PLAYER -->|"⑮ JSON started + metrics<br/>on the same WebSocket"| RELAY
  LOOP -->|"⑯ setSource HDMI n, show BEHIND"| TVW
  TVW -->|"⑰ scales HDMI to full screen<br/>under the transparent page"| HDMIIN
  BOX -->|"⑱ HDMI cable, picture + sound"| HDMIIN
  REMOTE -->|"⑲ BACK key 10009"| LOOP
  CONF -.->|"⑳ token, relay URL, tv_id, hdmi<br/>baked into overlay-config.js"| BUILD
  BUILD -.->|"㉑ sdb on TCP 26101, Developer mode:<br/>Samsung-signed .wgt"| APP
  STV <-.->|"㉒ the integration's own TV connection"| TV
```

### Connections and why each one exists

| # | From → To | Protocol / port | What travels | Why it's needed |
|---|---|---|---|---|
| ① | Detection source → HA integration | Vendor-specific | Person, vehicle, motion or doorbell event | RTSP carries only video. Something else must decide that an alert is worth showing; see [how detections work](docs/DETECTION-FLOW.md). Not needed for a dashboard button. |
| ② | Integration → alert automation | Inside HA | A trigger (`off` → `on`, or a `ring` event) | Lets one automation map each sensor to a camera and apply the cooldown and doorbell priority. |
| ③ | Pause switch → alert automation | Inside HA | `input_boolean` state, optionally driven by a schedule | Pauses automatic alerts (at night, say) without editing automations. Manual scripts still work. |
| ④ | Alert automation → Samsung script | Inside HA | `script.turn_on` / script call | Keeps per-camera settings (label, size, position, HDMI input) in one script, shared by automations and buttons. |
| ⑤ | Samsung Smart TV integration → script | Inside HA | `media_player` state | The script stops unless the TV is on, so nothing is queued for, or launched on, a TV in standby. |
| ⑥ | Script → `rest_command` | Inside HA | Two actions, `show` first | `show` goes first so the relay can start FFmpeg while the app is still opening. |
| ⑦ | HA → relay `/show` | HTTP POST, TCP 8766, unencrypted | JSON request; token and TV ID in the path | Tells the relay which camera and appearance this TV should show. The relay checks the token, drops unknown cameras, clamps values (duration 15–90 s, width 10–55%, HDMI 0–4, margin 0–10), keeps the request for that TV for up to 60 s, starts FFmpeg straight away and answers `204`. |
| ⑧ | HA → TV launcher | HTTP POST, TCP 8001 | App ID only, no payload | Opens the app if it's closed (for example after the TV was switched on). If it's already open nothing visible happens, so it's safe to send on every alert. The blueprint can use the integration's `media_player.play_media` instead. |
| ⑨ | TV launcher → app | Tizen app control | Launch or `appcontrol` event | On launch the app shows the HDMI input at once, then checks for a waiting request. A relaunch of the open app triggers an immediate check and never interrupts a picture that is showing. |
| ⑩ | Relay → FFmpeg | Child process | FFmpeg arguments for one camera | One encoder per camera, shared by every TV watching it. Prewarming on `/show` hides most of the camera's start-up delay. |
| ⑪ | FFmpeg → camera / NVR | RTSP over TCP or RTSPS, usually 554 | Camera's native H.264/H.265 stream | TCP avoids UDP loss and NAT problems. `nobuffer` and a 0.5 s probe shorten startup. |
| ⑫ | FFmpeg → relay | stdout pipe | MPEG-1 video in MPEG-TS | A web page, on the TV or anywhere else, can't play RTSP. JSMpeg decodes MPEG-1 in JavaScript onto a canvas drawn above the HDMI picture, so the relay converts to that. Each encode stops after 95 s at most. |
| ⑬ | App → relay `/pending` | HTTP GET, TCP 8766, every second | `200` with the request JSON (removed once read), or `204` | The only way to hand a request to an app that's already open. The launcher call ⑧ carries no data, and relaunching would flash the screen black. The TV starts the connection, so the relay needs no route into the TV. Skipped while a picture is showing. |
| ⑭ | Relay → app `/live` | WebSocket, TCP 8766, unencrypted | Binary MPEG-TS | Delivers the video to JSMpeg. A new connection from the same TV replaces its old one. A TV more than 1 MB behind is disconnected so it can't stall the others. |
| ⑮ | App → relay | Same WebSocket | `started` (once, at the first frame) and `metrics` (every second) | Gives `/health` and `logs/timing.json` real detection-to-picture timings, frame rate and stalls, for troubleshooting without access to the TV. |
| ⑯ ⑰ | App → TVWindow → HDMI input | Tizen `tv.window` API | Source selection and window placement | This is what keeps the box's picture and sound playing behind the page. Exiting the app would drop the TV back to its default source (usually the tuner), which is why the app stays open between alerts. HDMI `0` keeps the current source. |
| ⑱ | Set-top box → TV | HDMI cable | Programme picture and sound | The programme being watched. Apps built into the TV can't be overlaid, because opening the overlay app sends them to the background. |
| ⑲ | Remote → app | Key event 10009 (BACK) | Key press | BACK hides a showing picture. BACK with nothing showing closes the app. |
| ⑳ | `private/config.json` → build | File read at build time | Token, relay address, TV ID, default HDMI input | The app has no settings screen, so these are built into `overlay-config.js` in the `.wgt`. Changing the token, relay address or TV ID needs a rebuild; appearance settings don't. |
| ㉑ | Build computer → TV | `sdb`, TCP 26101 | Package signed with a **Samsung** certificate listing the TV's DUID | The only way to install an unpublished app. Needed again to update the app or renew the certificate. |
| ㉒ | HA ↔ TV | The integration's own ports | Power state and control | Provides the `media_player` state used by ⑤, and the alternative launch method. |

The relay also serves `GET /health` on port 8766 without a token, for the Docker health check and for troubleshooting. It returns stream, client and timing data, but no stream addresses.

### One alert, step by step

```mermaid
sequenceDiagram
  autonumber
  participant D as Detection source
  participant HA as Home Assistant
  participant R as Relay
  participant F as FFmpeg
  participant C as Camera
  participant L as TV launcher (8001)
  participant A as Overlay app
  participant W as TVWindow + HDMI

  D->>HA: Person, vehicle or doorbell event
  Note over HA: Automation: pause off, cooldown idle (doorbell bypasses it)<br/>Script: switch on, TV media_player on
  HA->>R: POST /show/TOKEN/tv_id with camera and appearance
  R->>R: Validate, clamp, keep as pending for this TV (60 s)
  R->>F: Start encoder (20 s prewarm)
  F->>C: RTSP over TCP
  R-->>HA: 204 No Content
  HA->>L: POST /api/v2/applications/MbsCamOvly.CameraOverlay
  alt App closed
    L->>A: Launch (TV loading screen, once)
    A->>W: Show HDMI input behind the page
  else App already open
    L->>A: appcontrol event, no visible change
  end
  Note over HA: Script waits duration + 10 s, ignoring repeat triggers
  A->>R: GET /pending/TOKEN/tv_id (within 1 s)
  R-->>A: 200 with the request JSON (removed from pending)
  par Picture
    A->>R: WebSocket /live/TOKEN/camera/tv_id
    C-->>F: Camera stream
    F-->>R: MPEG-1 in MPEG-TS
    R-->>A: Binary video
  and Background
    A->>W: Make sure the requested HDMI input is behind the page
  end
  A->>A: First frame decoded: show picture, start countdown
  A->>R: started (timings)
  loop Every second while showing
    A->>R: metrics (frames, fps, age)
  end
  A->>A: Countdown ends or BACK: destroy player, hide picture
  A--)R: WebSocket closes
  R->>F: Stop encoder once no TV is watching and the prewarm has ended
  Note over A,W: App stays open, HDMI programme carries on full-screen,<br/>request checks resume every second
```

If no picture arrives within 20 seconds, the app gives up so it's ready for the next alert. If frames stop for more than 3 seconds after the first 8, the camera image is blanked (the countdown carries on) until frames return.

### Why it's built this way

- **Why a relay at all?** The overlay app is a web page, and web pages can't play RTSP. The relay turns it into MPEG-1, which JSMpeg can decode in JavaScript, and lets several TVs share one camera connection. It runs on an always-on computer because the TV can't run FFmpeg.
- **Why not stream through Home Assistant?** Home Assistant only decides *when* and *what*. Keeping the video out of it keeps latency down, and a slow automation or restart can't affect a picture that's already playing.
- **Why does the app poll instead of being told?** The launch API (⑧) can open an app but can't hand data to one that's already open, and closing and reopening it would flash black and lose the HDMI picture. Polling the relay once a second costs almost nothing and needs no inbound connection to the TV.
- **Why two requests from Home Assistant?** `/show` gives the relay the request and a head start on FFmpeg. The launch call is only insurance for when the app isn't open.
- **Why the token in every URL?** Samsung TVs have no SSH, so unlike the LG version there's no encrypted tunnel. The relay listens on the LAN, and the 64-character token, compared in constant time, is the only access control. See [Security in brief](#security-in-brief).
- **What's unused on Samsung?** The relay is shared with the LG version. For TVs with `"platform": "tizen"` it opens no SSH tunnel and skips the LG Developer Mode renewal (`relay/devmode.cjs`). `source/`, `setup/`, `tooling/` and `packaging/` are LG-only.

## Tested Compatibility

| Samsung TV | Year | Result |
|---|---|---|
| QE55QN94AATXXU (Neo QLED, `21_NIKEM2_QTV`) | 2021 | Working (user-confirmed), with Sky on HDMI 1, the relay on a Raspberry Pi Zero 2 W and Home Assistant in Docker |

Other models are untested. The TVWindow HDMI-behind-the-page method depends on the model and firmware. Please report your results; the [installation guide](docs/SAMSUNG-TIZEN.md#8-test-without-home-assistant) lists the four checks to run. See [test results](docs/VALIDATION.md) for exactly what has and hasn't been tested.

The relay accepts RTSP/RTSPS camera URLs. Other cameras depend on FFmpeg's support and aren't individually certified. There's no cloud relay or recording. Startup takes a couple of seconds and varies with the camera, network and relay computer. The countdown starts only when the picture appears.

## Security in brief

The TV app talks to the relay over your home network without encryption. The 64-character token in the app and in Home Assistant is the only protection. Keep the relay off the Internet, and keep the token, the built `.wgt` file and the `private/` folder private. See [Privacy and network protection](docs/PRIVACY-AND-NETWORK.md).

## Next steps

See the [Samsung TODO list](TODO.md).

## Project contents

| Path | Purpose |
|---|---|
| `tizen/` | Samsung TV app and the pinned MIT-licensed JSMpeg player |
| `relay/` | Node relay, shared with the LG version |
| `scripts/build-tizen.cjs` | Builds and signs the TV app (`npm run build:tizen`) |
| `blueprints/script/samsung-camera-overlay.yaml` | Home Assistant script blueprint for Samsung TVs |
| `blueprints/automation/` | Alert and pause/resume blueprints, shared with the LG version |
| `config.tizen.example.json`, `compose.tizen.yaml` | Relay configuration example and Docker port override |
| `tests/` | Automated tests, including `tizen-overlay.cjs` and `tizen-relay.cjs` |
| `source/`, `setup/`, `tooling/`, `packaging/` | LG webOS app, setup wizard and packaging, kept from upstream; not used for Samsung |

Own code is **GPL-3.0-only**. Third-party notices remain under their original licences; see [NOTICE](NOTICE) and [licensing](docs/LICENSING.md). Samsung, Tizen, LG, webOS, Sky and Home Assistant are their respective owners' names; this project is independently maintained and not affiliated with them.
