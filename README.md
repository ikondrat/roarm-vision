# roarm-vision

A desktop robot arm that sees an object with a camera and picks it up.
Built with ROS 2 and C++ on a Jetson Orin Nano.

**Status: work in progress — Stage 0.** Nothing here works yet. This page is updated as each stage is finished.

## Goal

A WaveShare RoArm-M2-S arm finds an object on the table with a camera, moves to it and picks it up. Everything the robot sees and does is recorded to MCAP, so the recordings can be reviewed and curated afterwards.

I am building this to learn robotics and computer vision by doing: C++, ROS 2, camera calibration, coordinate transforms and on-device inference.

## Hardware

| Part | Model |
|---|---|
| Arm | WaveShare RoArm-M2-S (4-DOF, ESP32, serial bus servos) |
| Computer | NVIDIA Jetson Orin Nano 8GB on a carrier board, NVMe SSD |
| Camera | USB camera to start; WaveShare IMX219-160 (162° FOV) later |

## Roadmap

Each stage has one "done when" check. Stages have no dates. Progress is tracked in [milestones](../../milestones) and logged in [JOURNAL.md](JOURNAL.md).

| # | Stage | Done when | Status |
|---|---|---|---|
| 0 | Arm moves from a script | A 20-second video shows the arm moving from my own script | In progress |
| 1 | Jetson, camera, ROS 2 | An MCAP recording with camera images and joint states opens in a viewer | Not started |
| 2 | C++ arm driver | The arm is controlled from MoveIt 2 through my own C++ ROS 2 node | Not started |
| 3 | Camera calibration | Straight lines are straight in the undistorted image; reprojection error is measured | Not started |
| 4 | Camera-to-arm calibration | The arm touches a point picked in the camera image; error is measured in mm | Not started |
| 5 | Vision-guided pick and place | A video shows 10 attempts in a row with the success rate counted | Not started |
| 6 | Write-up | This README has a diagram, numbers and a demo video | Not started |

## Results

Nothing measured yet. Numbers and videos will be added here stage by stage.

## References

- [RoArm-M2-S wiki](https://www.waveshare.com/wiki/RoArm-M2-S)
- [RoArm-M2-S ROS 2 Humble + MoveIt 2 tutorial](https://www.waveshare.com/wiki/RoArm-M2-S_ROS2_Humble_%2B_Moveit2_Tutorial)
- [RoArm-M2-S JSON commands](https://www.waveshare.com/wiki/RoArm-M2-S_JSON_Command_Meaning)
