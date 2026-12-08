# roarm-vision

A small, real robot-data pipeline: teleoperate a desktop arm, record every episode, turn the recordings into a clean dataset.

**Status: work in progress — Stage 0.** Nothing here works yet. This page is updated as each stage is finished.

## Goal

Drive a WaveShare RoArm-M2-S arm with a gamepad, record camera images, joint states and commands to MCAP, convert the episodes to the LeRobot dataset format, and curate them: drop the bad ones and report what is left and why.

I am building this to work on robot data infrastructure end to end on real hardware: ROS 2, MCAP, dataset formats and tooling. One part is written in C++: a `ros2_control` hardware interface for the arm.

## Hardware

| Part | Model |
|---|---|
| Arm | WaveShare RoArm-M2-S (4-DOF, ESP32, serial bus servos) |
| Computer | x86 machine with Ubuntu 22.04 and ROS 2 Humble |
| Camera | USB camera |
| Later | NVIDIA Jetson Orin Nano 8GB for on-device inference |

## Roadmap

Each stage has one "done when" check. Stages have no dates. Progress is tracked in [milestones](../../milestones) and logged in [JOURNAL.md](JOURNAL.md).

| # | Stage | Done when | Status |
|---|---|---|---|
| 0 | Arm moves from a script | A 20-second video and a first logged motion run are in this repository | In progress |
| 1 | Ubuntu machine, ROS 2, camera | An MCAP recording with camera images and joint states opens in a viewer | Not started |
| 2 | Gamepad teleoperation and episode recording | A set of recorded episodes of one simple task is stored as MCAP and described here | Not started |
| 3 | C++ `ros2_control` hardware interface | The arm is controlled through my own hardware interface | Not started |
| 4 | LeRobot-format dataset and curation | The dataset loads with LeRobot tooling; curation numbers are reported here | Not started |
| 5 | Write-up and demo | This README has a pipeline diagram, numbers and a video; the project has been shown at a meetup | Not started |

Stretch goals: train a small policy on the dataset and replay it on the arm; camera-guided grasping; running inference on the Jetson.

## Results

Nothing measured yet. Numbers and videos will be added here stage by stage.

## Known limits of the hardware

- The vendor states a positioning repeatability of about ±4 mm, and the arm has no wrist joint. Precise open-loop grasping is not a goal.
- Over Wi-Fi the arm accepts commands but does not report its position, so this project uses USB serial.

## References

- [RoArm-M2-S wiki](https://www.waveshare.com/wiki/RoArm-M2-S)
- [RoArm-M2-S ROS 2 Humble + MoveIt 2 tutorial](https://www.waveshare.com/wiki/RoArm-M2-S_ROS2_Humble_%2B_Moveit2_Tutorial)
- [RoArm-M2-S JSON commands](https://www.waveshare.com/wiki/RoArm-M2-S_JSON_Command_Meaning)
- [Official ROS 2 workspace: waveshareteam/roarm_ws_em0](https://github.com/waveshareteam/roarm_ws_em0)
- [Community C++ driver: glauberrleite/roarm_driver](https://github.com/glauberrleite/roarm_driver)
