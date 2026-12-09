---
layout: page
title: Multiagent RL project
description: UBC Capstone Project
img: assets/img/projects/capstone2/rc_cars.webp
importance: 1
category: work
related_publications: false
---

{% comment %}
The two Isaac Lab video lines are commented out until those files exist. To turn
one on, add the file under assets/img/projects/capstone2/ and remove the comment
tags around it.
{% endcomment %}

## Overview

For our UBC Engineering Physics capstone (ENPH 479, Sep 2025 – Apr 2026), a team of five of us built a physical platform for training self-driving agents in the real world, sponsored by [Wayve](https://wayve.ai/) (Dr. Matt Brown and Dr. Daniele Reda).

Full-size autonomous driving experiments are expensive and hard to repeat, and simulation never captures real physics perfectly. So we built a miniature one: modified 1:64 scale RC cars on a 2.5 × 2.5 m track, watched by an overhead camera. Agents learn to drive in NVIDIA Isaac Lab, transfer to the real track, and then keep learning from real-world experience with PPO.

The project won the Roy Nodwell Prize for the Engineering Physics capstone of the highest standard, originality, and industrial relevance.

> **Tools:** Python, NVIDIA Isaac Lab, PyTorch, Stable-Baselines3 (PPO), OpenCV, ESP32 / ESP-NOW

{% include video.liquid path="assets/img/projects/capstone2/multi_agent_real.mp4" class="img-fluid rounded" controls=true muted=true loop=true caption="Multiple cars driving together on the physical track with a shared policy." %}

## Why train in real life?

Simulation is fast and parallel, but the physics are never exactly right. Motor response, tire slip, battery state, sensor noise, and control delays all differ in reality. Our pipeline uses both:

1. Simulation, to learn basic driving skills quickly across many parallel environments.
2. The real track, to fine-tune those skills on true physics.

## The platform

{% include figure.liquid path="assets/img/projects/capstone2/car.webp" class="img-fluid rounded" caption="A 1:64 Ackermann-steered RC car with its ArUco marker." %}

{% include figure.liquid path="assets/img/projects/capstone2/track.webp" class="img-fluid rounded d-block mx-auto" max-width="60%" caption="The 2.5 × 2.5 m modular track." %}

- Cars: 1:64 Ackermann-steered RC cars, each tagged with an ArUco marker for localization.
- Track: a 2.5 × 2.5 m modular surface with the track drawn on presentation board.
- Camera: an overhead FLIR BFS-U3-32S4C mounted at 2.3 m, running at up to 118 fps.
- Control: a central computer runs vision and policy inference, then sends car-addressed commands over USB serial to a master ESP32. ESP-NOW routes each command to a receiver whose DAC outputs drive a modified RC transmitter. We commanded three cars simultaneously at 60 Hz.

{% include figure.liquid path="assets/img/projects/capstone2/hardware_diagram.webp" class="img-fluid rounded" caption="Hardware loop: camera → central computer → ESP32 bridge → RC transmitter → car." %}

## What the agent sees

The policy doesn't get the full camera image. ArUco markers give each car's position and heading, and HSV segmentation separates the track and obstacles. For each car, the map is cropped and rotated into the car's own frame:

- a 48 × 48 binary crop of the track around the car,
- a velocity vector (heading and velocity can differ when the car slides),
- an optional obstacle channel, which also contains nearby cars in multi-agent tasks.

Because the observation is built the same way in simulation and on the real track, a policy trained in one works in the other.

{% include figure.liquid path="assets/img/projects/capstone2/observations.webp" class="img-fluid rounded" caption="One overhead frame becomes a separate, car-centred observation for each agent." %}

## Model

We trained with Proximal Policy Optimization from Stable-Baselines3, using an actor–critic network:

| Stage          | Shape                                               | Purpose                                         |
| -------------- | --------------------------------------------------- | ----------------------------------------------- |
| CNN encoder    | 1×48×48 → 16×24×24 → 32×12×12 → 32×6×6              | Extract local track geometry                    |
| Feature fusion | 1152 → 128 image features, 2 → 32 velocity features | Combine vision and motion into 160 features     |
| Shared layers  | 160 → 128 → 128                                     | Mix spatial context with vehicle motion         |
| Actor / critic | Two 64-unit layers each                             | Actor outputs steering + throttle; critic value |

## Training in simulation

In Isaac Lab we ran 12 vectorized environments in parallel, each with a track, an Ackermann vehicle, and an overhead camera. Rendering cameras in simulation turned out to be a huge resource drain, so instead we synthesized the overhead view from the car's pose on a cached track image. With fully vectorized observation, reward, and termination functions, a line follower trained in about 10 minutes on an RTX 5070.

We built up through four tasks:

- **Line following:** rewards for staying near the line, forward velocity, and staying alive, with a penalty on jittery steering. Episodes end when the line leaves the observation.
- **Obstacle avoidance:** adds the obstacle channel and a collision penalty, so the car leaves the line to dodge and then rejoins it.
- **Multi-agent driving:** other cars appear in each agent's obstacle channel, experience from all agents trains a shared policy, and frame stacking gives a sense of the other cars' motion.
- **Reset agent:** see below.

{% comment %}{% include video.liquid path="assets/img/projects/capstone2/sim_line_following.mp4" class="img-fluid rounded" controls=true muted=true loop=true caption="Line following in Isaac Lab." %}{% endcomment %}

{% comment %}{% include video.liquid path="assets/img/projects/capstone2/sim_multi_agent.mp4" class="img-fluid rounded" controls=true muted=true loop=true caption="Multiple agents sharing an environment in Isaac Lab." %}{% endcomment %}

## From simulation to reality

Zero-shot transfer worked: policies trained only in simulation drove the real track with no extra training. The reality gap still showed up as oscillation and weaker tracking at speed, so we used the simulation policy as a starting point for real-world PPO fine-tuning.

The catch is that a real car can't teleport back to the start. To reset episodes automatically, we trained a separate reset agent from a small vector observation (vector to goal, nearest wall, heading error, speed) that drives the car back onto the track, aligns it, and stops.

With that in place the loop runs by itself: the camera frame is processed into an observation, the policy picks an action, the ESP32 sends it to the car, the rollout feeds PPO, and when the car fails the reset agent returns it to the track. Over roughly 170,000 real-world steps (3–4 hours), fine-tuning improved line-following performance using only real data.

{% include video.liquid path="assets/img/projects/capstone2/reset_agent.mp4" class="img-fluid rounded d-block mx-auto" controls=true muted=true loop=true caption="The reset agent driving back to its goal." %}

{% include video.liquid path="assets/img/projects/capstone2/real_training_timelapse.mp4" class="img-fluid rounded" controls=true muted=true loop=true caption="Timelapse of real-world training." %}

## Results

- Simulation-trained policies drove the physical track zero-shot.
- Real-world fine-tuning improved line following, trained on real data alone.
- Multiple cars drove together on the physical track with shared policy inference.
- The full sim-to-real pipeline can fine-tune a simulation-trained agent on real physics in under an hour.

Next steps are intersections and harder track geometry, denser obstacles, and fine-tuning several agents together in the real world.

## Reflection

The biggest lesson was that the learning algorithm is the easy part. PPO worked out of the box; what took most of our time was everything around it: designing observations that look the same in simulation and on the real track, shaping rewards so the car learned what we actually wanted, and getting camera, computer, and cars to agree on timing.

The reset agent is my favourite example. In simulation, resetting an episode is one line of code. In reality it became its own reinforcement learning problem, and without it real-world training would not have been possible. Working on a physical system made me think about the whole loop, not just the model.

## My role

My work was split between the physical platform and the early simulation setup.

- **Hardware:** I 3D-printed all of the platform's parts and designed new casings for the modified RC cars, which fit a larger battery and hold a 3D-printed ArUco marker. I built the 2.5 × 2.5 m track, mostly out of scrap 2×4s we had lying around, and set up the overhead camera so the vision pipeline could use it.
- **Simulation:** in the early stages I set up NVIDIA Isaac Lab, after testing Webots and MuJoCo as alternatives.
- **Codebase:** I helped structure the team's repository.

## Team

Felipe Garavelli, Sasan Ghasaei, William Gibbs, Itai Boss, and Mahdi Shakouri Ganjavi, sponsored by Dr. Matt Brown and Dr. Daniele Reda at Wayve.

{% include figure.liquid path="assets/img/projects/capstone2/team_prize.webp" class="img-fluid rounded" caption="Our team with the Roy Nodwell Prize." %}

## Documents

- [Final report (PDF)](/assets/pdf/capstone2/final_report.pdf){:target="_blank"}
- [Project poster (PDF)](/assets/pdf/capstone2/poster.pdf){:target="_blank"}
