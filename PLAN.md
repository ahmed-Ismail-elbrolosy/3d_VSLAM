# 3D Stereo Scanning Plan (ZED 2i + RTAB-Map, No ZED SDK)

## Goals
- Build a ROS 2 repository/workspace for 3D scanning and SLAM using a **ZED 2i** in **pure stereo mode** (no ZED SDK).
- Use **RTAB-Map** for stereo visual odometry and mapping.
- Publish all camera/imu/slam topics under the namespace prefix: **`/rov/stereo/...`**.
- Acquire IMU data from ZED 2i directly over USB (without vendor SDK).

## Key constraints and assumptions
1. No ZED SDK usage at runtime.
2. Stereo video is consumed from Linux camera interfaces (V4L2/UVC or equivalent).
3. IMU must be obtained from a raw USB interface (e.g., HID/libusb/iio if exposed).
4. ROS 2 target baseline: Ubuntu 22.04 + ROS 2 Humble (recommended for stability).

## High-level architecture
- `rov_stereo_camera` node
  - Captures stereo frames from the camera interface.
  - Splits left/right streams if needed.
  - Publishes `/rov/stereo/left/image_raw` and `/rov/stereo/right/image_raw`.
  - Publishes calibrated camera info topics.
- `image_proc` / `stereo_image_proc`
  - Rectifies stereo pair.
  - Produces rectified images and disparity.
- `rov_stereo_imu_usb` node
  - Reads raw IMU packets from USB.
  - Converts to SI units and publishes `/rov/stereo/imu/data_raw`.
  - Optional orientation filtering -> `/rov/stereo/imu/data`.
- `rtabmap_ros`
  - Consumes stereo + camera_info (+ optional imu input).
  - Publishes odom/map/cloud topics under `/rov/stereo/rtabmap/...`.
- `rov_stereo_description`
  - URDF and static TFs for camera and imu frames.

## Repository/workspace layout
```text
rov_stereo_ws/
  src/
    rov_stereo_bringup/
      launch/
      config/
    rov_stereo_camera/
      src/
      include/
      config/
    rov_stereo_imu_usb/
      src/
      include/
      config/
    rov_stereo_description/
      urdf/
      rviz/
    rov_stereo_tools/
      scripts/
      calibration/
```

## Required topic contract (`/rov/stereo/...`)
### Camera topics
- `/rov/stereo/left/image_raw`
- `/rov/stereo/right/image_raw`
- `/rov/stereo/left/camera_info`
- `/rov/stereo/right/camera_info`
- `/rov/stereo/left/image_rect`
- `/rov/stereo/right/image_rect`

### IMU topics
- `/rov/stereo/imu/data_raw`
- `/rov/stereo/imu/data`

### RTAB-Map topics
- `/rov/stereo/rtabmap/odom`
- `/rov/stereo/rtabmap/mapData`
- `/rov/stereo/rtabmap/cloud_map`
- `/rov/stereo/rtabmap/grid_map`

## TF/frame conventions
- `rov_base_link`
- `rov_stereo_link`
- `rov_left_optical_frame`
- `rov_right_optical_frame`
- `rov_imu_link`

Static transforms must be versioned in config/URDF and validated in RViz.

## Step-by-step execution plan

### Phase 0 — Hardware interface feasibility (first milestone)
1. Verify stereo stream availability from ZED 2i without SDK.
2. Verify raw IMU USB interface presence and readable data path.
3. Document exact device nodes and USB interface IDs.

**Exit criteria:** camera stream and IMU endpoint are both discoverable.

### Phase 1 — Stereo capture package
1. Implement camera node using V4L2/OpenCV/GStreamer.
2. Publish synchronized left/right raw images with shared timestamp.
3. Add diagnostics: FPS, dropped frames, left-right timestamp skew.

**Exit criteria:** stable `/rov/stereo/left|right/image_raw` at target FPS.

### Phase 2 — Calibration and rectification
1. Capture calibration dataset (chessboard/charuco).
2. Compute intrinsics + stereo extrinsics.
3. Store calibration YAML files in repo.
4. Run rectification pipeline and verify epipolar alignment.

**Exit criteria:** reliable rectified stereo pair and valid camera_info.

### Phase 3 — USB IMU driver
1. Implement low-level packet reader (hidraw/libusb/iio as applicable).
2. Parse accel/gyro with correct scaling and units.
3. Publish `/rov/stereo/imu/data_raw`.
4. Add bias estimation and optional orientation filter.

**Exit criteria:** stable gravity axis at rest, low packet loss.

### Phase 4 — Time sync and TF integrity
1. Define timestamp policy between camera and IMU.
2. Publish and verify static TF chain.
3. Validate no TF extrapolation or frame mismatch errors.

**Exit criteria:** coherent synchronized data flow for SLAM.

### Phase 5 — RTAB-Map integration
1. Configure `rtabmap_ros` stereo odometry inputs.
2. Remap outputs to `/rov/stereo/rtabmap/...`.
3. Tune feature/odometry parameters for real-time performance.

**Exit criteria:** continuous odometry and growing 3D map.

### Phase 6 — Bringup, docs, and reproducibility
1. Provide launch files:
   - `stereo_camera.launch.py`
   - `imu_usb.launch.py`
   - `slam_rtabmap.launch.py`
   - `full_stack.launch.py`
2. Add README with exact startup sequence and troubleshooting.
3. Add rosbag recording script for validation runs.

**Exit criteria:** single-command bringup for full pipeline.

## Validation matrix
1. **Bench static test**: check IMU bias/noise + camera stability.
2. **Short trajectory test**: verify smooth odometry.
3. **Loop closure test**: return-to-start consistency.
4. **Stress test**: low texture / variable lighting robustness.

Each validation run should produce:
- rosbag
- parameter snapshot
- quick metrics (FPS, CPU, dropped frames, map growth)

## Risks and mitigations
1. **IMU not cleanly exposed without SDK**
   - Mitigation: prototype IMU extraction before SLAM integration.
2. **Factory calibration unavailable**
   - Mitigation: perform full custom stereo calibration and commit files.
3. **Clock drift/sync issues**
   - Mitigation: central timestamp strategy + diagnostics.
4. **Feature-poor scenes degrade VO**
   - Mitigation: parameter tuning + IMU fusion + exposure control.

## Concrete deliverables checklist
- [ ] ROS 2 packages scaffolded and buildable.
- [ ] Stereo raw + rectified topics under `/rov/stereo/...`.
- [ ] USB IMU node publishing `/rov/stereo/imu/data_raw`.
- [ ] TF tree validated in RViz.
- [ ] RTAB-Map online odometry + map outputs.
- [ ] Full bringup launch and README runbook.
- [ ] Validation bags and baseline metrics committed/referenced.

## Recommended implementation order
1. IMU feasibility spike (1–2 days).
2. Stereo capture + calibration (2–4 days).
3. Rectification + RTAB-Map first pass (1–2 days).
4. IMU integration and tuning (2–4 days).
5. Validation, documentation, and hardening (2–3 days).
