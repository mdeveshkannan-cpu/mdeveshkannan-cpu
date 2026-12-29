

https://github.com/user-attachments/assets/9612058a-6607-4a73-83f1-25390533c65b

<img src="assets/header.png" width="100%" alt="Dhevesh Kannan Margabandu, robotics engineer, with SO-101, Brazzo arm, Unitree G1 and Go2, Franka Panda and Spot">

<p align="center"><img src="assets/roles.svg" width="80%" alt="Robot learning, digital twins, teleoperation and vision-based manipulation"></p>

<p align="center">
  <a href="https://www.linkedin.com/in/dheveshkannans/"><img src="https://img.shields.io/badge/LinkedIn-Connect-0A66C2?style=for-the-badge&logo=linkedin&logoColor=white" alt="LinkedIn"></a>
  <a href="mailto:mdeveshkannan@gmail.com"><img src="https://img.shields.io/badge/Email-Say%20hi-EA4335?style=for-the-badge&logo=gmail&logoColor=white" alt="Email"></a>
  <a href="https://github.com/mdeveshkannan-cpu/SO101"><img src="https://img.shields.io/badge/SO--101-Flagship%20repo-2F6BFF?style=for-the-badge&logo=github&logoColor=white" alt="SO101 repo"></a>
</p>

<p align="center">
  <img src="https://img.shields.io/badge/self--taught%20grasping-94%25%20on%20unseen%20scenes-16a34a?style=flat-square" alt="94% self-taught grasping">
  <img src="https://img.shields.io/badge/sim%20safety-100%2F100%20arms%20safe-16a34a?style=flat-square" alt="100/100 safe">
  <img src="https://img.shields.io/badge/real%20arm-2%2F2%20pens%20cleared-16a34a?style=flat-square" alt="2/2 pens cleared">
  <img src="https://img.shields.io/badge/sim%20training-92%2F100%20desks%20cleared-16a34a?style=flat-square" alt="92/100 desks">
</p>

> I build robots that learn from their own experience. Right now I'm turning a low-cost **SO-101 arm** into an independent robot. It has a servo-accurate MuJoCo digital twin, hand-tracking teleop with learned delay compensation, and a grasping policy that **teaches itself with no human labels**. It all runs on the real arm with a single wrist camera.

<br>

## ⚡ Latest: the real SO-101 clears a table by itself

<img src="assets/clear_table.gif" width="100%" alt="Two failed pen grasps and the one that worked, seen from the real gripper camera">

**Wrist camera only, with no markers and no fixed camera.** The first pen grasps failed. I diagnosed them from the run's own video and servo logs, then fixed them by calibrating the camera pose and the gripper zero. After the fix, it cleared 2 of 2 pens.

<table>
<tr>
<td width="50%" valign="top"><img src="assets/desk_clear_fail.gif" width="100%" alt="Phone view: the real arm lifts a pen, then the pen slips out and drops back on the desk"><br><sub>Phone view of a failed try: the gripper lifts the pen, then it slips out and falls back onto the desk.</sub></td>
<td width="50%" valign="top"><img src="assets/desk_clear_car.gif" width="100%" alt="Phone view: the real arm grasps a toy car and carries it off the desk"><br><sub>Phone view of a successful pick: it grasps the toy car, lifts it and carries it off the desk.</sub></td>
</tr>
</table>

<table>
<tr>
<td colspan="2">
<img src="assets/clear_mirror.gif" width="100%" alt="Real gripper camera next to the live MuJoCo mirror during a table-clearing run"><br>
<sub>🔁 <b>Real ↔ sim, live.</b> A whole real run at 12x speed. On the left is the real gripper camera. On the right, a MuJoCo mirror of the servo positions checks every goal before it is sent.</sub>
</td>
</tr>
<tr>
<td width="62%" valign="top">
<img src="assets/clear_train_100.jpg" width="100%" alt="100 simulated arms clearing desks, round 40"><br>
<sub>🧪 <b>100 arms practising in MuJoCo.</b> 40 rounds on randomised desks.</sub>
</td>
<td width="38%" valign="top">
<img src="assets/clear_sim_test.gif" width="100%" alt="Trained network on new test desks"><br>
<img src="assets/clear_train_curve_dark.png" width="100%" alt="Training curve"><br>
<sub>The best network fully cleared <b>92 of 100</b> new desks and 98% of the items. For now this is sim only: the real runs use the detector and planned grips.</sub>
</td>
</tr>
</table>

<br>

## 🤖 myCobot 280: vision-guided sorting and stacking (lab project, with a teammate)

<table>
<tr>
<td width="38%" valign="top"><img src="assets/mycobot_stack.gif" width="100%" alt="myCobot 280 stacking a red, yellow and blue cube with a suction gripper"><br><sub>Stacking: red, then yellow, then blue (3x speed).</sub></td>
<td width="62%" valign="top"><img src="assets/mycobot_sort.gif" width="100%" alt="myCobot 280 picking cubes off a plate and dropping each into the bin for its colour"><br><sub>Sorting: each object picked off the plate and dropped into the bin for its colour (5x speed).</sub></td>
</tr>
</table>

<p align="center"><img src="assets/mycobot_detection.jpg" width="100%" alt="Overhead camera views: two ArUco markers mapped to the robot base frame, cubes and a cylinder classified by circularity and fill, and the live vision window with an id and position per object"></p>
<p align="center"><sub>Overhead camera: ArUco calibration to the robot base frame · shape classification (circularity and fill) · live detections with an id and position for each object.</sub></p>

A real myCobot 280 Pi finds objects by colour and shape (HSV + contour shape detection, OpenCV), calibrates from two ArUco markers at every start, and sorts and stacks them with a suction gripper through ROS 2 Jazzy and MoveIt 2. 3 of 3 sorted and stacked, 32 of 34 shapes classified right with 0 wrong, 7.4 mm max contact error.

<img src="https://img.shields.io/badge/ROS%202-22314E?style=flat-square&logo=ros&logoColor=white"> <img src="https://img.shields.io/badge/MoveIt%202-1f2937?style=flat-square"> <img src="https://img.shields.io/badge/OpenCV-5C3EE8?style=flat-square&logo=opencv&logoColor=white"> <img src="https://img.shields.io/badge/myCobot%20280-0f766e?style=flat-square">

<br>

## 🦆 Real arm in action: vision pick and place

<p align="center"><img src="assets/duck_vision_synced_v2.gif" width="100%" alt="Phone video of the real SO-101 grasping a rubber duck, synced with its wrist camera and live MuJoCo mirror"></p>
<p align="center"><sub>Phone video synced with the robot's own recording: it finds the duck with the wrist camera, grasps it, lifts it and checks every move in the MuJoCo mirror (5x speed).</sub></p>

<br>

## ✋ Hand-tracking teleop

<p align="center"><a href="https://github.com/mdeveshkannan-cpu/mdeveshkannan-cpu/blob/main/assets/ghost_ahead_short.mp4"><img src="assets/ghost_ahead.gif" width="80%" alt="Ghost Ahead: the real SO-101 steered by webcam hand tracking, with a look-ahead ghost overlay"></a></p>
<p align="center"><sub>Ghost Ahead: my real SO-101 steered by webcam hand tracking (21 Dec), with a look-ahead ghost showing where the arm will be when a delayed command lands. The network delay and the ghost were added afterwards from the run's motor log; with 0.3 s delay each way the ghost is 0.4 cm off vs 2.7 cm without. Click for the 39 s video.</sub></p>

<p align="center"><img src="assets/webcam_hand_tracking.gif" width="55%" alt="Webcam view with MediaPipe hand keypoints tracking my open and closed hand"></p>
<p align="center"><sub>Webcam hand tracking (MediaPipe keypoints), recorded in a separate session from the real-arm clip above.</sub></p>

<p align="center"><img src="assets/hand_tracking.gif" width="90%" alt="Hand tracking: webcam hand keypoints driving a simulated SO-101 arm"></p>

### 🤝 Leader-follower teleop

<p align="center"><img src="assets/leader_follower.gif" width="45%" alt="Moving a leader arm by hand while the follower SO-101 copies it"></p>
<p align="center"><sub>Leader-follower teleop: I move the leader arm by hand and the follower SO-101 mirrors it in real time (1.5x speed).</sub></p>

<br>

## 🦾 SO-101 project gallery

<table>
<tr>
<td width="50%" valign="top">
<img src="assets/self_grasp.gif" width="100%" alt="Self-taught grasping timelapse"><br>
<h3>🧠 Self-taught grasping</h3>
A fully convolutional grasp map over 16 rotations (VPG-style) learns from the wrist camera. The only teacher is the gripper servo's load after a lift.<br>
<b>94%</b> on 100 unseen cluttered scenes · hand-coded vision 60% · random 19%<br><br>
<img src="https://img.shields.io/badge/PyTorch-EE4C2C?style=flat-square&logo=pytorch&logoColor=white"> <img src="https://img.shields.io/badge/MuJoCo-1f2937?style=flat-square"> <img src="https://img.shields.io/badge/self--supervised-6d28d9?style=flat-square">
</td>
<td width="50%" valign="top">
<img src="assets/real_vs_sim.jpg" width="100%" alt="Real wrist camera next to simulated wrist camera"><br>
<h3>📷 Real-arm vision grasping</h3>
The wrist camera and ArUco calibration are matched to the sim camera. The real arm finds an object, plans a top-down grasp, lifts it and labels success from servo position and load.<br><br>
<img src="https://img.shields.io/badge/OpenCV-5C3EE8?style=flat-square&logo=opencv&logoColor=white"> <img src="https://img.shields.io/badge/real%20hardware-0f766e?style=flat-square"> <img src="https://img.shields.io/badge/sim--to--real-2563eb?style=flat-square">
</td>
</tr>
<tr>
<td width="50%" valign="top">
<img src="assets/hand_pick.gif" width="100%" alt="Hand-tracked pick and place in sim"><br>
<h3>✋ Hand-tracking pick and place</h3>
MediaPipe hand landmarks feed a prioritised damped-least-squares IK. Open and close your hand to grip, and rotate your wrist to roll. It runs on the real arm.<br><br>
<img src="https://img.shields.io/badge/MediaPipe-0097A7?style=flat-square&logo=google&logoColor=white"> <img src="https://img.shields.io/badge/IK-1f2937?style=flat-square"> <img src="https://img.shields.io/badge/teleop-2563eb?style=flat-square">
</td>
<td width="50%" valign="top">
<img src="assets/ghost_view.jpg" width="100%" alt="Ghost view: commanded arm vs real arm"><br>
<h3>👻 Digital twin + lag compensation</h3>
The real arm is shown as a ghost next to the command. A learned predictor sends poses ahead, cutting lag to the hand from 4.1 to 3.5 cm. The real arm stays within 1.4 cm of the command.<br><br>
<img src="https://img.shields.io/badge/system%20ID-1f2937?style=flat-square"> <img src="https://img.shields.io/badge/prediction-6d28d9?style=flat-square"> <img src="https://img.shields.io/badge/digital%20twin-2563eb?style=flat-square">
</td>
</tr>
<tr>
<td width="50%" valign="top">
<img src="assets/safety_100.jpg" width="100%" alt="100 simulated arms in safety scenarios"><br>
<h3>🛡️ 100-arm safety training</h3>
10 failure scenarios × 10 levels, including tremor, sudden stops, table dives, dropped bus writes and voltage sag. Smoothing is tuned by evolution strategies: <b>100/100 safe</b>, capped at 0.12 m/s.<br><br>
<img src="https://img.shields.io/badge/evolution%20strategies-1f2937?style=flat-square"> <img src="https://img.shields.io/badge/safety-16a34a?style=flat-square">
</td>
<td width="50%" valign="top">
<img src="assets/push.gif" width="100%" alt="Push-compliant arm"><br>
<h3>🤲 Push-compliant arm</h3>
An STS3215 servo model identified from the real arm. The arm holds its pose, gives way when pushed and drifts back home. A learned noise filter gave zero false moves in a 60 s hands-off test.<br><br>
<img src="https://img.shields.io/badge/servo%20modelling-1f2937?style=flat-square"> <img src="https://img.shields.io/badge/compliance-2563eb?style=flat-square">
</td>
</tr>
</table>

<br>

## 🧰 Tech stack

<p align="center">
  <img src="https://skillicons.dev/icons?i=python,cpp,pytorch,tensorflow,opencv,ros,matlab,linux,git&perline=9" alt="Python, C++, PyTorch, TensorFlow, OpenCV, ROS, MATLAB, Linux, Git">
</p>
<p align="center">
  <img src="https://img.shields.io/badge/MuJoCo-0b1220?style=for-the-badge" alt="MuJoCo">
  <img src="https://img.shields.io/badge/Isaac%20Sim-76B900?style=for-the-badge&logo=nvidia&logoColor=white" alt="Isaac Sim">
  <img src="https://img.shields.io/badge/MoveIt-1f2937?style=for-the-badge" alt="MoveIt">
  <img src="https://img.shields.io/badge/Gazebo-F58113?style=for-the-badge" alt="Gazebo">
  <img src="https://img.shields.io/badge/MediaPipe-0097A7?style=for-the-badge&logo=google&logoColor=white" alt="MediaPipe">
  <img src="https://img.shields.io/badge/SolidWorks-DA291C?style=for-the-badge&logo=dassaultsystemes&logoColor=white" alt="SolidWorks">
  <img src="https://img.shields.io/badge/CATIA%20V5-005386?style=for-the-badge&logo=dassaultsystemes&logoColor=white" alt="CATIA V5">
  <img src="https://img.shields.io/badge/Creo-4C9A2A?style=for-the-badge" alt="Creo">
</p>

<details>
<summary><b>🗂️ Earlier projects</b></summary>
<br>

- **[ROS 2 / robotics projects](https://github.com/mdeveshkannan-cpu/dhevesh_repo)**: a 6-DOF robotic arm (designed, simulated, built), ROS 2 hand tracking for a Franka Panda, TurtleBot LiDAR mapping and navigation, and battery RUL prediction.
- **[CAD portfolio](https://github.com/mdeveshkannan-cpu/cad-hobby)**: a SolidWorks V6 engine assembly, a custom chopper and a predator yacht.

</details>

<p align="center"><sub>Header robots: SO-101 and my own Brazzo arm, with Unitree G1 and Go2, Franka Panda and Spot rendered from MuJoCo Menagerie.</sub></p>
