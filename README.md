
# Interactive Soft-Tissue Contact Simulation

A browser-based 3D simulation of an instrument interacting with a deformable surface.

## Live Demo

[▶ Open Interactive Simulation](https://huzaifrahim.github.io/interactive-medical-simulation/)

## Simulation Preview

![Interactive Soft-Tissue Contact Simulation](simulation-screenshot.webp)

## Video Demonstration

[![Watch the simulation demonstration](https://img.youtube.com/vi/u7nPtCj2wrQ/maxresdefault.jpg)](https://www.youtube.com/watch?v=u7nPtCj2wrQ)

## Project Overview

The tissue is represented by a 45 × 45 grid of nodes connected by springs. Each node has a mass and can move in three dimensions.

When the spherical instrument touches the surface, contact is detected and a penalty force is applied to the affected nodes. The spring network transfers the deformation to neighbouring nodes.

The model includes spring stiffness, spring damping and nodal viscous damping. The equations of motion are solved using semi-implicit Euler integration.

## Model

- 2,025 nodes arranged in a 45 × 45 grid.
- Horizontal, vertical and diagonal spring connections.
- Fixed outer boundary nodes.
- Spherical instrument tip.
- Simplified penalty-based contact detection.
- Spring forces calculated using Hooke's law and axial damping.
- Additional nodal viscous damping.
- Semi-implicit Euler time integration.

## Technologies

- JavaScript
- Three.js
- HTML and CSS
- WebGL

## Source Code

[View the source code on GitHub](https://github.com/huzaifrahim/interactive-medical-simulation/blob/main/index.html)

## Run Locally

Open `index.html` in a modern browser with an internet connection.

Alternatively, start a local server:

```bash
python3 -m http.server 8000
```

Then open http://localhost:8000.

## Limitations

This is an educational engineering prototype using illustrative model units. The contact model is simplified and only calculates vertical contact forces. It is not a full FEM solver, a validated biological tissue model or a clinically validated simulator. No actual haptic device or VR headset is connected.
