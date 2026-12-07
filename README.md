# Maze-Navigating Robot (HCS12 Assembly)

## Overview

This project implements an **autonomous maze-navigating robot** using **HCS12 assembly language** with a **reinforcement-learning-inspired approach**. Rather than following a fixed path, the robot improves its navigation over time by learning from mistakes and updating its decisions when obstacles or dead ends are encountered.

The goal is reliable maze traversal with a successful return to the start once the correct path is learned. A demonstration video is provided below showcasing the robot navigating the maze in real time.

---

## Learning-Based Navigation Approach

The robot uses a trial-and-error strategy similar to reinforcement learning:

- Explores the maze by making decisions at intersections
- Receives negative feedback when a dead end or obstacle is detected
- Reverses direction and updates its stored decision for that intersection
- Reuses successful decisions to avoid repeated failures
- Gradually converges on an optimal path through the maze
- Reuses the learned path to return without errors

---

## Key Features

- **Deterministic state machine** for obstacle detection, dead end handling, and backtracking
- **No dynamic memory allocation**, ensuring efficient memory usage on the HCS12
- **Real-time sensor feedback** and motor control for autonomous navigation
- **Memory constraint and timing debugging** using logic analyzers and manual stack tracing

---

## Hardware and Tools

- **Microcontroller:** HCS12
- **Language:** Assembly
- **Debugging:** Logic analyzers, manual stack tracing

---

## Demonstration Video

<p align="center">
  <a href="https://youtube.com/shorts/bJXiIX741ZI">
    <img
      src="https://github.com/user-attachments/assets/6d47b9db-c9d2-4272-9859-9b2a37fa31e8"
      alt="Maze Navigating Robot Demo"
      width="900"
    />
  </a>
</p>
