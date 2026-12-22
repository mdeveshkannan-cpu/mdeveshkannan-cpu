<p align="center">
  <img src="assets/banner_robots.jpg" width="100%" alt="Robots: Go2, Franka Panda, Unitree G1 humanoid, SO-101, Brazzo arm, Spot">
  <br><sub>SO-101 and my own Brazzo arm, with Unitree G1 and Go2, Franka Panda and Spot rendered from MuJoCo Menagerie</sub>
</p>

<h1 align="center">Dhevesh Kannan Margabandu</h1>
<p align="center">
  <b>Robotics engineer · robot learning · manipulation · sim-to-real</b><br>
  M.Sc. Robotics &amp; Automation, TU Dortmund · open to full-time robotics roles
</p>
<p align="center">
  <a href="https://www.linkedin.com/in/dheveshkannans/"><img src="https://img.shields.io/badge/LinkedIn-dheveshkannans-0A66C2?logo=linkedin&logoColor=white" alt="LinkedIn"></a>
  <a href="mailto:mdeveshkannan@gmail.com"><img src="https://img.shields.io/badge/Email-mdeveshkannan%40gmail.com-D14836?logo=gmail&logoColor=white" alt="Email"></a>
  <a href="https://github.com/mdeveshkannan-cpu/SO101"><img src="https://img.shields.io/badge/Flagship-SO--101%20robot%20that%20learns-1f4fd8?logo=github" alt="SO101 repo"></a>
</p>

## 🆕 Latest: the real SO-101 clears a table by itself

<p align="center">
  <img src="assets/clear_table.gif" width="100%" alt="Two failed pen grasps and the one that worked, seen from the real gripper camera">
</p>

Wrist camera only, no markers and no fixed camera. The first pen grasps failed. I diagnosed them from the run's own video and servo logs, then fixed them by calibrating the camera pose and the gripper zero. After the fix, it cleared 2 of 2 pens.

<p align="center">
  <img src="assets/clear_mirror.gif" width="100%" alt="Real gripper camera next to the live MuJoCo mirror during a table-clearing run">
  <br><sub>A whole real run at 12x speed: the real gripper camera (left) and the live MuJoCo mirror of the servo positions (right), which checks every goal before it is sent.</sub>
</p>

**Training in simulation.** In MuJoCo, 100 simulated arms practise clearing randomised desks for 40 rounds. The best network fully cleared 92 of 100 new desks and 98% of the items. For now this is sim only: the real runs above use the detector and planned grips.

<table>
<tr>
<td width="62%"><img src="assets/clear_train_100.jpg" width="100%" alt="100 simulated arms clearing desks, round 40"></td>
<td width="38%"><img src="assets/clear_sim_test.gif" width="100%" alt="Trained network on new test desks"><br><img src="assets/clear_train_curve.png" width="100%" alt="Training curve"></td>
</tr>
</table>

---

I build robots that learn from their own experience. My current project turns a low-cost **SO-101 arm** into an independent robot: a servo-accurate MuJoCo digital twin, a learned delay compensator, hand-tracking teleoperation and a grasping policy that **teaches itself with no human labels**, then runs on the real arm with a wrist camera.

<p align="center">
  <img src="assets/hand_tracking.gif" width="90%" alt="Hand tracking: webcam hand keypoints driving a simulated SO-101 arm">
  <br><sub>Live hand tracking: the simulated SO-101 follows my hand through a webcam (1.5x speed)</sub>
</p>

---

## 🦾 SO-101: a low-cost arm that learns · [repo](https://github.com/mdeveshkannan-cpu/SO101)

<table>
<tr>
<td width="50%" valign="top">
<img src="assets/self_grasp.gif" width="100%" alt="Self-taught grasping timelapse"><br>
<b>Self-taught grasping.</b> A fully convolutional grasp map over 16 rotations (VPG-style) learns from the wrist camera. The only teacher is the gripper servo's load after a lift.<br>
<b>94%</b> on 100 unseen cluttered scenes after 1,250 tries · hand-coded vision 60% · random 19%.
</td>
<td width="50%" valign="top">
<img src="assets/real_vs_sim.jpg" width="100%" alt="Real wrist camera next to simulated wrist camera"><br>
<b>Real-arm vision grasping.</b> Wrist camera + ArUco calibration matched to the sim camera; the real arm finds an object, plans a top-down grasp, lifts it and labels success from servo position and load, with a live MuJoCo mirror.
</td>
</tr>
<tr>
<td width="50%" valign="top">
<img src="assets/hand_pick.gif" width="100%" alt="Hand-tracked pick and place in sim"><br>
<b>Hand-tracking teleop.</b> Webcam + MediaPipe hand landmarks → prioritised damped-least-squares IK. Open/close your hand to grip, rotate your wrist to roll. Runs on the real arm.
</td>
<td width="50%" valign="top">
<img src="assets/ghost_view.jpg" width="100%" alt="Ghost view: commanded arm vs real arm"><br>
<b>Digital twin + learned lag compensation.</b> The real arm is shown as a ghost next to the command. A learned predictor sends poses ahead: lag to the hand 4.1 → 3.5 cm, real arm within 1.4 cm of the command.
</td>
</tr>
<tr>
<td width="50%" valign="top">
<img src="assets/safety_100.jpg" width="100%" alt="100 simulated arms in safety scenarios"><br>
<b>100-arm safety training.</b> 10 failure scenarios × 10 levels (tremor, sudden stops, table dives, dropped bus writes, payload, voltage sag). Smoothing tuned by evolution strategies: <b>100/100 safe</b>, speed capped at 0.12 m/s.
</td>
<td width="50%" valign="top">
<img src="assets/push.gif" width="100%" alt="Push-compliant arm"><br>
<b>Push-compliant arm.</b> STS3215 servo model identified from the real arm (current limit, friction, bus delay). The arm holds its pose, gives way when pushed and drifts back home, with a learned noise filter: zero false moves in a 60 s hands-off test.
</td>
</tr>
</table>

**Stack:** Python · MuJoCo · PyTorch · OpenCV · MediaPipe · Feetech STS3215 servos · native Windows

---

## 🛠️ Earlier projects

- **[ROS 2 / robotics projects](https://github.com/mdeveshkannan-cpu/dhevesh_repo)**: 6-DOF robotic arm (designed, simulated, built), ROS 2 hand tracking for a Franka Panda, TurtleBot LiDAR mapping and navigation, battery RUL prediction.
- **[CAD portfolio](https://github.com/mdeveshkannan-cpu/cad-hobby)**: SolidWorks V6 engine assembly, custom chopper, predator yacht.

## 🧰 Tools

**Robotics:** ROS 2 · MoveIt · MuJoCo · Gazebo · Isaac Sim · RViz &nbsp;|&nbsp; **ML / vision:** PyTorch · TensorFlow · OpenCV · MediaPipe &nbsp;|&nbsp; **Code:** Python · C++ · MATLAB &nbsp;|&nbsp; **CAD:** SolidWorks · CATIA V5 · Creo
