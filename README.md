# Do Ba Quang Huy

[Portfolio](https://quanghuydoba-portfolio.netlify.app/) · [Google Scholar](https://scholar.google.com/citations?user=xDBXPP8AAAAJ&hl=en) · [LinkedIn](https://www.linkedin.com/in/quanghuydoba/) · [YouTube](https://www.youtube.com/@RoboStarterLab)

I’m Huy, an Erasmus Mundus master’s student in **Intelligent Field Robotic Systems (IFRoS)**. I work on robot navigation, 3D perception and motion planning.

*How should a robot arm choose between two collision-free paths when one passes close to a fragile object?* For my master’s thesis, I’m investigating how a vision-language model can help rank the paths that MoveIt 2 generates for a UR5 arm.

## Pomona · Hospital medication delivery robot

<table>
  <tr>
    <td width="35%" align="center">
      <a href="https://youtu.be/EfUYS0Sq2IQ"><img src="https://github.com/HenryDoBa/hospital-medication-delivery-robot-ifros-2026/raw/main/docs/images/real_environment.png" width="100%" alt="Pomona in the test corridor. Watch the real robot navigate to a marker."></a>
    </td>
    <td width="65%" valign="middle">
      <p>Our team built a navigation system that guides Pomona to an ArUco marker. When LiDAR detects an obstacle blocking the route, the robot stops, plans a new path with RRT and continues toward the same destination.</p>
      <p><a href="https://youtu.be/EfUYS0Sq2IQ"><strong>Watch the real robot</strong></a> · <a href="https://youtu.be/AlVZ5d2dU_M">Simulation</a> · <a href="https://github.com/HenryDoBa/hospital-medication-delivery-robot-ifros-2026">Code and experiments</a></p>
    </td>
  </tr>
</table>

## More projects

- **[Autonomous exploration](https://www.youtube.com/watch?v=x3BlxHQRF6Y)** — A simulated TurtleBot selects frontiers to explore, plans routes with RRT and avoids nearby obstacles with the Dynamic Window Approach.
- **[3D mapping with nuScenes](https://github.com/HenryDoBa/nuScenes-Point-Cloud-Aggregation)** — I combined 40 LiDAR keyframes, filtered likely moving objects and used six cameras to [add color to the map](https://youtu.be/JqDx1d_2OWE).
- **[Camera–LiDAR calibration](https://github.com/HenryDoBa/Camera-LiDAR-Calibration)** — I used a sphere visible to both sensors to estimate the rigid transformation between their coordinate frames.
