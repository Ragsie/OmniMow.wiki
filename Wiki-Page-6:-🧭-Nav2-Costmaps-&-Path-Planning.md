### 6.1 Regulated Pure Pursuit (RPP) Controller Tuning
OmniMow implements the **Regulated Pure Pursuit (RPP)** controller within Nav2. It is fine-tuned to handle the asymmetrical weight distribution of the Worx Landroid chassis, mitigating drift during outdoor slopes.

```yaml
FollowPath:
  plugin: "nav2_regulated_pure_pursuit_controller::RegulatedPurePursuitController"
  desired_linear_vel: 0.38               # Dampened forward speed for high-precision cutting
  lookahead_dist: 0.5                    # Quick, responsive path snapping
  min_lookahead_dist: 0.25               # Narrow lookahead to maintain tight boundaries around flower beds
  max_lookahead_dist: 0.8
  lookahead_time: 1.5
  rotate_to_heading_angular_vel: 0.30
  transform_tolerance: 0.1
  use_velocity_scaled_lookahead_dist: True
  use_regulated_linear_velocity_scaling: True
  regulated_linear_scaling_min_radius: 0.8
  regulated_linear_scaling_min_speed: 0.12 # Prevent skid/drift in tight corners
  use_cost_regulated_linear_velocity_scaling: True
  cost_scaling_dist: 0.5                 # Start slowing down 0.5m ahead of high-cost boundaries
  cost_scaling_factor: 12.0              # Highly sensitive and cognitive braking near obstacles
```

### 6.2 Global and Local Costmap Layer Configurations
To prevent the robot from colliding with garden structures or cutting through flower beds, both costmaps utilize a multi-layer setup subscribing to the Virtual 2D LiDAR:

```yaml
global_costmap:
  global_costmap:
    ros__parameters:
      update_frequency: 1.0
      publish_frequency: 1.0
      global_frame: map
      robot_base_frame: base_link
      robot_radius: 0.28                 # Worx Landroid physical frame boundary (28 cm)
      resolution: 0.05                   # High-resolution 5cm occupancy grid
      plugins: ["static_layer", "obstacle_layer", "inflation_layer"]
      
      obstacle_layer:
        plugin: "nav2_costmap_2d::ObstacleLayer"
        observation_sources: scan
        scan:
          topic: /scan
          max_obstacle_height: 1.5
          min_obstacle_height: 0.05
          clearing: True
          marking: True
          data_type: "LaserScan"
          obstacle_max_range: 2.2        # Focus local tracking on immediate front area
          obstacle_min_range: 0.1
      
      inflation_layer:
        plugin: "nav2_costmap_2d::InflationLayer"
        cost_scaling_factor: 8.0
        inflation_radius: 0.35           # Total 35cm inflation: guarantees a 7cm safety buffer
```

The `local_costmap` uses an identical `obstacle_layer` and `inflation_layer` but operates in a rolling window of **4.0m x 4.0m** relative to the `odom` frame at a high frequency of **5.0 Hz** for fast obstacle dodging.

---