# Mapping and mowing

## 1. The SLAM map of the garden

OmniMow uses **RTAB-Map** (stereo) to recognise landmarks in the garden, so no GPS or boundary wire is
needed. The map is stored in `/opt/omnimow/maps/rtabmap.db` and reused at every start.

* **Always start from the charging station.** The map origin is where the first session started.
* `OMNIMOW_SLAM_MODE=mapping` (default): the map keeps growing, and new sessions are linked in with
  loop closures.
* `OMNIMOW_SLAM_MODE=localization`: once the garden is mapped. Only localizes against the existing map
  and is the most stable choice.

The first time: drive slowly around the whole garden (manually or with automatic mapping, below) and
come back to the start so RTAB-Map can close the loop.

Start over with a new map:
```bash
docker compose -f ~/omnimow/system_setup/docker-compose.yml stop slam
sudo mv /opt/omnimow/maps/rtabmap.db /opt/omnimow/maps/rtabmap.db.old
docker compose -f ~/omnimow/system_setup/docker-compose.yml start slam
```
> Zones are stored in map coordinates. A new map means the zones have to be recorded again.

## 2. Mowing zones

A zone has an **outer boundary** (the lawn edge) and any number of **exclusions** (flower beds, ponds,
trampolines). They are stored in `/opt/omnimow/zones.json` in map coordinates (metres):

```json
{
  "zones": [
    {
      "name": "Front lawn",
      "enabled": true,
      "boundary": [[0.0, 0.0], [8.5, 0.0], [8.5, 6.0], [0.0, 6.0]],
      "exclusions": [[[3.0, 2.0], [4.0, 2.0], [4.0, 3.0], [3.0, 3.0]]]
    }
  ]
}
```

There are three ways to create a zone:

### a) Automatic mapping (edge following)
The mower drives along the lawn edge by itself, **with the edge on its right** (where the Worx blade
sits), until it is back where it started. The driven loop is saved as a new zone. The edge comes from
the AI (`/vision/boundary_points`: everything that is not grass), AI obstacles and the stereo scan.

* App: "Auto map", or `POST /api/zones/auto_map`
* Distance to the edge: `OMNIMOW_EDGE_DISTANCE` (0.28 m). Maximum time: `OMNIMOW_AUTO_MAP_MAX_MIN`

Place the mower on the grass with the edge to its right before you start.

### b) Record by driving the mower
1. `POST /api/zones/record/start`
2. Drive the mower along the lawn edge (e.g. with the app's joystick)
3. `POST /api/zones/record/save_zone`, or `save_exclusion` for a bed inside a zone
4. `POST /api/zones/record/cancel` aborts

When you drive the mower along the edge, the recorded path is the mower's centre line. So leave
`OMNIMOW_MOW_EDGE_MARGIN=0.0`. If you draw the zone on the actual edge of the grass, set it to about 0.2.

### c) Edit `zones.json` / `POST /api/zones`
Zones can also be sent directly (at least 3 points per zone). They are used from the next mowing start.

## 3. Mowing mission

`mowing_control` runs the mission:

1. **Undock** from the charging station
2. For each enabled zone:
   * `OMNIMOW_MOW_PERIMETER_PASSES` **perimeter passes** along the lawn edge and around every exclusion
   * **Parallel stripes** (boustrophedon) over the rest, along the zone's longest side. Stripe width =
     `OMNIMOW_CUT_WIDTH − OMNIMOW_MOW_OVERLAP`
   * Passes are ordered greedily: always the nearest unmowed pass next
3. **Dock** again

Along the way:
* The blade runs **only** while the mower follows a pass, never while it drives between passes.
* **Dog in view** (`/vision/hazard`): the blade stops and the mower waits until the dog has been gone
  for `OMNIMOW_MOW_HAZARD_CLEAR_SEC` seconds.
* **Low battery** (< `OMNIMOW_MOW_BATTERY_RETURN`): drive home and charge, and resume where it stopped
  once the battery is above `OMNIMOW_MOW_BATTERY_RESUME`.
* A **keepout costmap filter** keeps Nav2 inside the lawn and out of the beds.
* Progress is saved in `/opt/omnimow/mowing_progress.json`, so a stopped mission continues instead of
  starting over.

Control: the app, `POST /api/mowing/start|stop|return_home` or ROS services:

```bash
ros2 service call /omnimow/start_mowing std_srvs/srv/Trigger
ros2 service call /omnimow/stop_mowing  std_srvs/srv/Trigger
ros2 service call /omnimow/return_home  std_srvs/srv/Trigger
```

Status: the `/mower/mission` topic (JSON with state, progress, blade, hazard and more).

## 4. Docking

`docking_control` uses Nav2 to drive to a **staging pose** in front of the charging station
(`OMNIMOW_DOCK_STAGING_X/Y/YAW` in map coordinates), then drives slowly (`OMNIMOW_DOCK_SPEED`) straight
ahead until the BMS reports charging current. After `OMNIMOW_DOCK_MAX_DISTANCE` metres without contact
it stops, as a safety measure.

Find the staging pose by placing the mower about one metre in front of the station, facing it, and
reading its position:

```bash
ros2 run tf2_ros tf2_echo map base_link
```

Services: `/omnimow/dock` and `/omnimow/undock`.

## 5. Schedule and rain

`app_backend` has a weekly schedule (`GET/POST /api/schedule`) that starts mowing by itself. When the
rain sensor reports rain, it waits for a drying time (`POST /api/schedule/rain_delay`), which can be
skipped with `POST /api/schedule/skip_delay`.
