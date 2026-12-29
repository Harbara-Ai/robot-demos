# Robot demos

Real-hardware demo clips. Click a picture to play the video.

### In-hand cube rotation
A policy trained with reinforcement learning turns a cube in a real dexterous hand.

[![In-hand cube rotation](in-hand-cube.gif)](in-hand-cube.mp4)

### Bimanual arms with dexterous hands
Hardware platform: two arms, each with a dexterous hand.

[![Bimanual arms with dexterous hands](bimanual-arms-hands.gif)](bimanual-arms-hands.mp4)

<a id="colored-point-cloud-mapping"></a>

### Live colored point-cloud overlay
Colored point clouds from a handheld sensor, overlaid live in RViz to show a room. Built on ROS 2, as part of [Vision-Tactile](https://github.com/yanglei18/VisionTactile-Dataset), a joint project. My part: capture, calibration, alignment and this visualization. The tactile glove is a collaborator's work and is not connected yet.

[![Live colored point-cloud overlay](rgb-point-cloud-mapping.gif)](rgb-point-cloud-mapping.mp4)

### Related code
- [ManipISA](https://github.com/Harbara-Ai/ManipISA): an execution framework for LLM robot agents ([paper](https://arxiv.org/abs/2612.05002)).
- [DexISA](https://github.com/Harbara-Ai/DexISA): an early version of ManipISA, for dexterous hands in simulation.
