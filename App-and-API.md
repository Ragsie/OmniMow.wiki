# App and API

## The companion app

The **[OmniMow App](https://github.com/Ragsie/OmniMow_App)** (Flutter) shows status, battery, calibration,
zones and missions in real time, can start and stop mowing, shows the camera live with the AI
detections, and tells you about new mower software, which it can install on the mower. It connects to the mower's `app_backend` (port 9000) and `video_stream` (port 8889) on
your local network; `rosbridge` (port 8000) is there for your own tools. The app has its own
[wiki](https://github.com/Ragsie/OmniMow_App/wiki).

## Ports on the mower

| Port | Service | Contents |
|------|---------|----------|
| `9000` | `app_backend` | REST API + WebSocket `/ws` (FastAPI). Interactive docs at `http://<mower-ip>:9000/docs` |
| `8000` | `rosbridge_websocket` | The rosbridge v2 protocol (all ROS topics/services) |
| `8889` | `video_stream` | WebRTC live video for the app, signaling on `ws://<mower-ip>:8889/webrtc` |
| `9443` | Portainer | Web UI for Docker containers and logs |

> The API has no login. Only expose it on your own network.

## REST endpoints (`app_backend`)

| Method | Path | Description |
|--------|------|-------------|
| `POST` | `/api/mowing/{start\|stop\|return_home}` | Start, stop or send the mower home |
| `GET` | `/api/zones` | Get `zones.json` |
| `POST` | `/api/zones` | Save zones (at least 3 points per zone) |
| `POST` | `/api/zones/record/{start\|save_zone\|save_exclusion\|cancel}` | Record a zone by driving the mower |
| `POST` | `/api/zones/auto_map` | Automatic mapping along the lawn edge |
| `GET` | `/api/schedule` | Schedule and rain delay |
| `POST` | `/api/schedule` | Save the schedule |
| `POST` | `/api/schedule/rain_delay` | `{"duration_seconds": 7200}`: drying time after rain |
| `POST` | `/api/schedule/skip_delay` | Skip the rain delay |
| `GET` | `/api/calibration` | Stereo calibration status |
| `POST` | `/api/calibration/restart` | Start a new calibration (the old one is kept in `previous_<date>/`) |
| `GET` | `/api/software` | Software version and newest release (same as `software_update` in the status) |
| `POST` | `/api/software/check` | Look for a new release now instead of at the next hourly check |
| `POST` | `/api/software/update` | Install the newest release. Refused while the mower mows or drives, when no new version is available, or while an update runs |

Example:
```bash
curl -X POST http://<mower-ip>:9000/api/mowing/start
```

## WebSocket `/ws`

* The mower sends a **status JSON at least every 2 seconds** (also right after connecting and when
  telemetry changes, at most about twice a second): battery, state,
  mission, blade, power consumption, statistics, system (CPU temperature and load, RAM, WiFi RSSI, free
  disk, rain), calibration, `map` and `software_update` (below).
* `map`: where the robot and the charging station are on the SLAM map (metres, radians; `null` until
  known), and where the station is seen from the robot. The station's position is saved by the mower
  itself each time it docks or leaves the dock:
  ```json
  "map": {"frame": "map", "robot": [3.21, -1.05, 1.571], "dock": [0.0, 0.0, 0.0],
          "dock_from_robot": {"distance_m": 3.38, "bearing_rad": 1.254}}
  ```
  `bearing_rad` is measured from the robot's heading: 0 = straight ahead, positive = to the left.
* `system.schedule`: the saved weekly schedule. `system.rain_delay`: the drying timer after rain
  (`is_delayed`, `remaining_seconds`) and the drying time `duration_seconds`.
* `mission.active` is `true` while a mission or lawn mapping runs, and while the mower drives home on
  its own.
* The app can send commands:
  ```json
  {"command": "start"}      // also "stop", "home", "auto_map"
  ```

## Software updates

`software_update` in the status (and `GET /api/software`) comes from
`/opt/omnimow/software_update.json`, which `update_software.sh` writes on the host (see
[Installation](Installation#updating-the-software)):

```json
"software_update": {
  "state": "available",
  "available": true,
  "installed": "v1.1.0",
  "latest": "v1.2.0",
  "name": "OmniMow v1.2.0",
  "notes": "## What's Changed\n* ...",
  "published_at": "2026-10-23T08:00:00Z",
  "url": "https://github.com/Ragsie/OmniMow/releases/tag/v1.2.0",
  "message": "Version v1.2.0 can be installed",
  "updated_at": 1792742400
}
```

| `state` | Meaning |
|---------|---------|
| `up_to_date` | The newest release is installed (or the checkout is newer) |
| `available` | A newer release can be installed (`available` is `true`) |
| `requested` | The app asked for the update; the host starts it within seconds |
| `installing` | The release is being installed. At the end the mower reboots, so the app loses the connection for a while |
| `failed` | Installing failed; `message` says why (log: `/var/log/omnimow-update.log`) |
| `error` | The check failed (no network, no release, private repository without a token) |
| `unknown` | No check has run yet |

The backend container cannot run the update itself: `POST /api/software/update` writes
`/opt/omnimow/update_request` and `POST /api/software/check` writes `/opt/omnimow/check_request`, and
`omnimow-software-update.path` on the host runs `omnimow-update-software --request`.

## Live video (WebRTC)

The `video_stream` container sends the rectified left camera image with the AI detections drawn on top
to the app's **Live YOLO** view. It runs [aiortc](https://github.com/aiortc/aiortc) and listens on port
`OMNIMOW_STREAM_PORT` (8889).

```
/stereo/left/image_rect_color/compressed (JPEG) ─┐
/vision/detections (JSON)                        ├─▶ video_stream ──WebRTC──▶ app
                                                 ┘   (boxes drawn per frame)
```

**Signaling** over the WebSocket `ws://<mower-ip>:8889/webrtc`, JSON messages:

| Direction | Message |
|-----------|---------|
| app → mower | `{"type": "offer", "sdp": "..."}`. The offer **must contain a video section**: the app adds a receive-only video transceiver before `createOffer()` |
| mower → app | `{"type": "answer", "sdp": "..."}`. The answer already contains all of the mower's ICE candidates |
| app → mower | `{"candidate": "...", "sdpMid": "...", "sdpMLineIndex": 0}` (trickled ICE candidates; candidates that arrive before the offer is handled are kept until then) |
| mower → app | `{"type": "error", "message": "offer has no video section"}` if the offer cannot carry video |

Behaviour:
* JPEGs are only decoded and encoded while an app is watching. Each viewer gets its own connection, and
  the stream stops when the app closes the WebSocket.
* Box colours: **red** = hazard (`dog`), **orange** = obstacles (`poo`, `toy`, `tree`, `wall`), **green** =
  other classes. Detections older than 1 second are not drawn. `OMNIMOW_STREAM_OVERLAY=false` turns the
  overlay off.
* Without a camera image for 1 second, the viewer gets a black **"No camera image"** frame.

> **Local network or VPN only.** The mower uses **no STUN server**: its answer only holds its host
> candidates (its addresses on the local network), and the answer is not held up waiting for an
> unreachable STUN server. So the stream works when the phone is on the mower's network or on a VPN to
> it. From outside the network it needs more, e.g. a TURN server.

Check it:
```bash
docker compose -f ~/omnimow/system_setup/docker-compose.yml logs -f video_stream
# [video_stream] INFO WebRTC live video on ws://0.0.0.0:8889/webrtc (detections overlay on)
# [video_stream] INFO App connected from 192.168.1.42 (1 viewers)
# [video_stream] INFO WebRTC connection to 192.168.1.42: connected
```

## rosbridge

All topics can be read through rosbridge, for example the AI detections:

```js
const ros = new ROSLIB.Ros({ url: 'ws://<mower-ip>:8000' });
new ROSLIB.Topic({ ros, name: '/vision/detections', messageType: 'std_msgs/String' })
  .subscribe(m => console.log(JSON.parse(m.data)));
```
