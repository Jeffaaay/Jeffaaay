<picture>
  <source media="(max-width: 600px)" srcset="./assets/robotics-mobile.png">
  <img src="./assets/robotics.png" width="100%" alt="Jeff — Robotics and Embedded Systems. Project 89 piano simulation, MuJoCo peg alignment and a synthetic mobile robot command trace.">
</picture>

## Hi, I'm Jeff

I'm a **robotics engineer and independent researcher**. I write embedded firmware and study how robots respond when timing, alignment or sensor readings change.

### [Would you stop this robot?](https://github.com/Jeffaaay/Jeffaaay/blob/main/notes/cable-insertion/README.md)

In two Gazebo tests, the controller lowered the gripper’s target by **5 cm over 25 seconds of simulated time**. Both times, the gripper’s height changed by less than **0.02 mm**. Only one plug went in.

[![A robot holds a cable over a network card in Gazebo. The close-up on the right shows the plug sliding into the port.](./notes/cable-insertion/media/insertion.gif)](https://github.com/Jeffaaay/Jeffaaay/blob/main/notes/cable-insertion/README.md)

**[Read the story →](https://github.com/Jeffaaay/Jeffaaay/blob/main/notes/cable-insertion/README.md)** · [Download clip (34 s)](https://raw.githubusercontent.com/Jeffaaay/Jeffaaay/main/notes/cable-insertion/media/gazebo-run-01.mp4)<br>
<sub>Intrinsic AI for Industry Challenge · Gazebo · ROS 2</sub>

### Selected projects

**[Project 89](https://github.com/Jeffaaay/project-89) · Bimanual piano robotics**<br>
When one hand plays late, should the robot move its wrist or send the command earlier? In simulation, two different calibration presses passed **156 of 160** chord trials, compared with **135** when the robot repeated the same press. [Experiment](https://github.com/Jeffaaay/project-89/tree/main/experiments/two-probe-calibration) · [Failure cases](https://github.com/Jeffaaay/project-89/blob/main/experiments/two-probe-calibration/LESSONS.md)

**[Peg Entry Simulation](https://github.com/Jeffaaay/peg-entry-simulation) · Contact and sensing**<br>
A peg can look centered and still hit the rim. I tested how sensing delay and support stiffness affect alignment across **9,000 simulated descents** in MuJoCo. [Working paper](https://github.com/Jeffaaay/peg-entry-simulation/blob/main/output/pdf/entry-study.pdf) · [Methods and data](https://github.com/Jeffaaay/peg-entry-simulation/blob/main/METHODS.md)

**[AMR Agentic Lab](https://github.com/Jeffaaay/amr-agentic-lab) · Mobile robot recovery**<br>
I use synthetic command traces to test how mobile robot software handles faults. The commissioning study defines which physical measurements are still needed. [Offline checks](https://github.com/Jeffaaay/amr-agentic-lab#offline-checks) · [Evaluation criteria](https://github.com/Jeffaaay/amr-agentic-lab/blob/main/evaluators/METRICS_PROTOCOL.md)

**[CCL BLE Test System](https://github.com/Jeffaaay/ccl-ble-test-system) · Embedded test automation**<br>
STM32 firmware and test software for three stations covering Bluetooth tags, battery measurements and radio performance. Integration is in progress. [Verification status](https://github.com/Jeffaaay/ccl-ble-test-system/blob/main/STATUS.md)

---

`C/C++` · `Python` · `STM32` · `FreeRTOS` · `CANopen` · `ROS 2` · `Gazebo` · `MuJoCo` · `Isaac Lab`

<sub>[About the banner](assets/SOURCES.md)</sub>
