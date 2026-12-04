# Cairn: Object-Centric 3D Trajectory Priors for Steering Frozen VLAs
### [Project Page](https://agelosk.github.io/cairn/) | [Paper](https://arxiv.org/abs/2611.34914)

[Agelos Kratimenos](https://agelosk.github.io/)<sup>1</sup>,
[Kostas Daniilidis](https://www.cis.upenn.edu/~kostas/)<sup>1,2</sup>,
[Evangelos Chatzipantazis](https://vaghato.github.io/)<sup>1</sup>  
<sup>1</sup>University of Pennsylvania &nbsp; <sup>2</sup>Robotics Institute, Athena RC

<img src='imgs/teaser.jpg'/>

Cairn steers a frozen vision-language-action model (VLA) at test time along 3D trajectories of the
object in its gripper. A small prior reads point clouds of the scene and the held object, the
object's pose when grasped and the instruction, and samples SE(3) trajectories that lead the object
around obstacles and turn it to fit through gaps. The prior and the VLA form a two-level planner
with feedback in both directions: the VLA's intended motion chooses and reshapes the trajectories,
and the chosen one guides the VLA's denoising while its weights stay untouched. This lets a frozen
π<sub>0.5</sub> place objects in layouts with displaced objects and obstacles, in simulation and on
a real Franka.

## Code

Coming soon.
