# Would you stop this robot?

*Jeff · July 2026 tests · Intrinsic AI for Industry Challenge · Gazebo and ROS 2*

Watch the gold contacts on the right. The plug seems to hang just above the socket. Then the contacts disappear into the port.

![Two stills show the robot and the cable from above. A moving close-up shows the connector entering the network card.](media/insertion.gif)

*Run 1 in my local Gazebo simulator. The first two views are stills from earlier in the same recording. The close-up plays at recorded speed.* [Download the 34-second clip](https://raw.githubusercontent.com/Jeffaaay/Jeffaaay/main/notes/cable-insertion/media/gazebo-run-01.mp4)

That last movement is easy to spot in a replay. The hard decision comes **before** it happens. If the gripper has barely moved down for 25 seconds, should the controller keep searching or pull back and try again?

## What the robot could see

The robot started with a cable in its gripper. Its job was to insert the metal connector, called an SFP module, into a narrow port on a network card. Three cameras on the wrist gave it different views of the opening. Look at how much of the port the gripper hides in the center view.

| Left camera | Center camera | Right camera |
|:---:|:---:|:---:|
| ![The cable crosses the left camera’s view of the board.](media/wrist-left.png) | ![The gripper covers much of the board in the center view.](media/wrist-center.png) | ![The side of the connector and the card are visible from the right.](media/wrist-right.png) |

*These are original ROS camera frames from a separate June recording of the task. They show the viewpoints available to the robot. The July run above was recorded from outside the arm.*

In the July test, the controller combined the three camera views to estimate the port location. On the way down it tried small sideways offsets, much like the wiggle you give a cable when you can feel the socket but can’t quite see it.

## Two runs that looked stuck

I lined up two runs at the instant that sideways search began. The lines track how far the gripper moved down. **The shaded stretch is where I’d have to make the call.**

![For 25 seconds both grippers stay near 36 mm of travel. After 41 seconds the first descends rapidly and reaches 83 mm. The third stays near 35 mm until the run ends.](media/gripper-travel.png)

Between seconds 15 and 40, the target moved down about **51 mm** in both runs. The recorded gripper height stayed within a band narrower than **0.02 mm** in each. The robot was still searching sideways.

- **Run 1.** Just after 41 seconds, the gripper started moving down again. At 45.93 seconds, Gazebo registered a successful insertion. [Scoring record](data/run-01-scoring.yaml)
- **Run 3.** The gripper stayed at almost the same height for another 42 seconds. The evaluator reported no insertion and a final plug-to-port distance of 5 cm. [Scoring record](data/run-03-scoring.yaml)

The graph measures gripper travel relative to the start of the search. The cable can bend, so the plug tip can move differently. The simulator’s insertion event gives us the outcome.

## When should the robot give up?

A rule that stopped both runs after 25 seconds of little vertical progress would have thrown away the success. Waiting longer also cost time on the failed attempt. I’d try giving the robot one more clue. When it nudges the plug sideways, does the force on the wrist ease just before the gripper moves down again? I’d test that against fresh runs before using it as a reason to keep pushing.

These two runs came from [13 local attempts](data/outcomes.json) with the same controller. Six ended in full insertion, five in partial insertion and two in no insertion. I stopped collecting once I had six complete insertions to study. I use these runs to debug the controller. Estimating a success rate would take a separate test with the number of attempts fixed in advance.

---

[Inspect the measurements and recording details](data/README.md) · [A separate MuJoCo experiment on insertion timing](https://github.com/Jeffaaay/peg-entry-simulation) · [Back to my profile](https://github.com/Jeffaaay)
