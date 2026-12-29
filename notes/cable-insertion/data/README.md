# Cable insertion experiment records

These files document local simulations with the [Intrinsic AI for Industry Challenge toolkit](https://github.com/intrinsic-dev/aic). The scene, robot and camera setup come from the [public challenge environment](https://github.com/intrinsic-dev/aic/blob/main/docs/scene_description.md). The scores here came from the local evaluator. They carry no leaderboard rank or hardware claim.

## What was recorded

- **July 13, 2026.** The [Gazebo excerpt](../media/gazebo-run-01.mp4) covers approximately 02:12–02:46 of the original Run 1 desktop recording. It preserves the recorded timing and crops the desktop, window title and side panel out of the frame. The [inline preview](../media/insertion.gif) uses stills at 3.3 and 6.6 seconds in the excerpt, plus a close-up from 23.3 to 29.7 seconds. The screen recording uses wall time. The controller measurements below use simulation time.
- **June 11, 2026.** The [left](../media/wrist-left.png), [center](../media/wrist-center.png) and [right](../media/wrist-right.png) images are original 1152 × 1024 RGB frames extracted from a separate local ROS recording of trial 2 near the start of the search. Their log timestamps span about 14 ms. The camera images illustrate the view from the wrist and have no frame-by-frame correspondence with the July video.
- **Outcomes.** [Thirteen attempts](outcomes.json) are listed in run order. The same baseline controller ran in fresh simulation scenes until six full insertions were recorded. The [Run 1](run-01-scoring.yaml) and [Run 3](run-03-scoring.yaml) scoring files are unedited. Each attempt used one task, so both files label the task `trial_1`.

**A caveat about the score files.** I used the Tier 3 insertion result to label each run. Both Tier 2 summaries report an end-effector path length of 0.00 m, which conflicts with the changes in the controller’s position readings. I haven’t established why. The chart uses the position readings directly. The contact score does not tell me when the plug touched the rim.

## Reading the traces

[Run 1](run-01-travel.csv) and [Run 3](run-03-travel.csv) contain the three plotted or discussed quantities extracted from the recorded search traces. The time origin is the first search command. Each position series starts at its own height at that instant. Positive travel is downward along the robot base frame’s Z axis.

| Column | Meaning |
|:---|:---|
| `search_time_s` | Elapsed simulation time since the first search command |
| `downward_target_mm` | Vertical travel requested by the controller |
| `downward_tool_position_mm` | Measured travel of the gripper’s tool center point |

The [graph](../media/gripper-travel.png) uses every exported tool-position sample. Each trace ends at the insertion event or the end of the search. The full task includes setup and approach, so the durations in the score files are longer.

This Python snippet reproduces the comparison from the two CSV files. Run it in this directory.

~~~python
import csv

for run in ("01", "03"):
    with open(f"run-{run}-travel.csv", newline="") as f:
        rows = [r for r in csv.DictReader(f) if 15 <= float(r["search_time_s"]) <= 40]
    target = [float(r["downward_target_mm"]) for r in rows]
    tool = [float(r["downward_tool_position_mm"]) for r in rows]
    print(run, round(target[-1] - target[0], 3), round(max(tool) - min(tool), 3))
~~~

The requested changes are 51.000 and 50.500 mm. The measured vertical ranges are 0.019 and 0.011 mm. These are simulation measurements. They do not establish why the plug moved or how a physical connector would respond.

[Return to the article](../README.md)
