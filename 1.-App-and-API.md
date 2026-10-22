# App and API

## The companion app

The **[OmniMow App](https://github.com/Ragsie/OmniMow_App)** (Flutter) shows status, battery, calibration,
zones and missions in real time and can start and stop mowing. It connects to the mower's `app_backend`
(port 9000) and `rosbridge` (port 8000) on your local network.

## Ports on the mower

| Port | Service | Contents |
|------|---------|----------|
| `9000` | `app_backend` | REST API + WebSocket `/ws` (FastAPI). Interactive docs at `http://<mower-ip>:9000/docs` |
| `8000` | `rosbridge_websocket` | The rosbridge v2 protocol (all ROS topics/services) |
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

Example:
```bash
curl -X POST http://<mower-ip>:9000/api/mowing/start
```

## WebSocket `/ws`

* The mower sends a **status JSON every 2 seconds** (and right after connecting): battery, state,
  mission, blade, power consumption, statistics, system (CPU temperature and load, RAM, WiFi RSSI, free
  disk, rain) and calibration.
* The app can send commands:
  ```json
  {"command": "start"}      // also "stop", "home", "auto_map"
  ```

## rosbridge

All topics can be read through rosbridge, for example the AI detections:

```js
const ros = new ROSLIB.Ros({ url: 'ws://<mower-ip>:8000' });
new ROSLIB.Topic({ ros, name: '/vision/detections', messageType: 'std_msgs/String' })
  .subscribe(m => console.log(JSON.parse(m.data)));
```
