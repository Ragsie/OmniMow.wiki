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

* App: **Map lawn** on the dashboard, or `POST /api/zones/auto_map`
* Distance to the edge: `OMNIMOW_EDGE_DISTANCE` (0.28 m). Maximum time: `OMNIMOW_AUTO_MAP_MAX_MIN`

Place the mower on the grass with the edge to its right before you start.

### b) Record by driving the mower
1. `POST /api/zones/record/start`
2. Drive the mower along the lawn edge. The app has no joystick yet: use e.g. a ROS 2 teleop tool on
   another computer (`ROS_DOMAIN_ID=1`) that publishes on `cmd_vel_smoothed`, so the collision monitor
   still stops the mower in front of obstacles
3. `POST /api/zones/record/save_zone`, or `save_exclusion` for a bed inside a zone
4. `POST /api/zones/record/cancel` aborts

When you drive the mower along the edge, the recorded path is the mower's centre line. So leave
`OMNIMOW_MOW_EDGE_MARGIN=0.0`. If you draw the zone on the actual edge of the grass, set it to about 0.2.

### c) Edit `zones.json` / `POST /api/zones`
Zones can also be sent directly (at least 3 points per zone). They are used from the next mowing start.

## 3. Mowing mission

`mowing_control` runs the mission:

1. **Undock** from the charging station (when it charges, or stands where it saved the dock: a full
   battery may draw no charging current)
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
* **No AI vision** (no `/vision/hazard` for 3 s, e.g. `depth_fusion` is down or has no model): the
  blade stays off and the mower waits, as for a dog.
* **Low battery** (< `OMNIMOW_MOW_BATTERY_RETURN`): drive home and charge, and resume where it stopped
  once the battery is above `OMNIMOW_MOW_BATTERY_RESUME`.
* A **keepout costmap filter** keeps Nav2 inside the lawn and out of the beds.
* Progress is saved in `/opt/omnimow/mowing_progress.json`, so a stopped mission continues instead of
  starting over. The passes are always ordered from the map origin (the charging station), so the
  mission continues with the right pass even when it is started again somewhere else on the lawn.

Control: the app, `POST /api/mowing/start|stop|return_home` or ROS services. ROS 2 is only installed
in the containers, so call them from inside one:

```bash
ROS="docker exec omnimow_mowing_control bash -c"
$ROS 'source /opt/ros/jazzy/setup.bash && ros2 service call /omnimow/start_mowing std_srvs/srv/Trigger'
$ROS 'source /opt/ros/jazzy/setup.bash && ros2 service call /omnimow/stop_mowing std_srvs/srv/Trigger'
$ROS 'source /opt/ros/jazzy/setup.bash && ros2 service call /omnimow/return_home std_srvs/srv/Trigger'
```

**Stop** also stops the mower while it docks or leaves the dock, wherever it is. While a mission runs or
the mower drives home, **Start** and lawn mapping are refused: stop it first.

Status: the `/mower/mission` topic (JSON with state, progress, blade, hazard and more).

## 4. Docking

`docking_control` uses Nav2 to drive to a **staging pose** in front of the charging station, then
drives slowly (`OMNIMOW_DOCK_SPEED`) straight ahead until the BMS reports charging current. After
`OMNIMOW_DOCK_MAX_DISTANCE` metres without contact it stops, as a safety measure.

**The mower finds the charging station by itself.** Every time it leaves the dock (when the lawn is
mapped, when a mission starts) and every time it docks, it saves where the dock is on the map in
`/opt/omnimow/dock.json`. The staging pose is `OMNIMOW_DOCK_STAGING_DISTANCE` (1 m) in front of it,
facing the dock. Before anything is saved it uses the map origin, which is where the mower stood in the
dock when the map was started. So start the first mapping **from the dock**. To fix the staging pose
by hand instead, set all three of `OMNIMOW_DOCK_STAGING_X/_Y/_YAW` (map coordinates) in `robot.env`.

```bash
cat /opt/omnimow/dock.json    # where the mower thinks the dock is
```

Safety while docking and undocking:
* **Stop** in the app (or `/omnimow/stop_mowing`), an emergency stop or a stuck mower stop it at once.
* A dog (hazard) in view pauses the slow approach and the backing out until it is gone.
* The slow approach and the undocking drive `/cmd_vel` directly, not through the collision monitor,
  which would see the charging station itself as an obstacle.

Services: `/omnimow/dock`, `/omnimow/undock` and `/omnimow/dock_cancel`.

## 5. Schedule and rain

`app_backend` has a weekly schedule (`GET/POST /api/schedule`) that starts mowing by itself. When a slot
ends, a mission the schedule started is sent home (its progress is kept); a mission you started yourself
keeps running. When the rain sensor reports rain, it waits for a drying time
(`POST /api/schedule/rain_delay`), which can be skipped with `POST /api/schedule/skip_delay`.
