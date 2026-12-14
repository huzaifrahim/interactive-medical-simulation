# Interactive Soft-Tissue Contact Simulation

A small browser-based 3D engineering prototype demonstrating contact detection, local surface deformation, a simplified spring-based force estimate, and interactive visualisation.

## Run

1. Open `index.html` in a modern browser with an internet connection (Three.js is loaded from jsDelivr).
2. Drag the scene to rotate and scroll to zoom.
3. Move the instrument using the position slider, or select **Animate contact**.
4. Change stiffness and damping to explore the model response.

If the browser blocks ES modules when opening a local file, run a local static server from this folder:

```bash
python3 -m http.server 8000
```

Then open http://localhost:8000.

## Model and limitations

The surface is a discretised plane. A local Gaussian displacement is applied around the instrument contact point. Contact is detected using a simple penetration threshold, and the displayed force is estimated with a linear spring relation `F = k * indentation`.

This is deliberately a conceptual prototype. It is **not** a finite-element solver, validated tissue constitutive model, haptic interface, clinical simulator, or actual AR/VR application. It is intended to demonstrate transferable software and simulation concepts only.

## Skills demonstrated

- 3D geometry and interactive visualisation
- Simple contact-state detection
- Deformation of a discretised surface
- Parameterised force estimation
- Real-time update loop and performance display

## Suggested next steps

- Replace the illustrative displacement with a physically derived deformable-body model.
- Add mesh-based collision detection and a verification test suite.
- Separate simulation update and rendering loops.
- Integrate OpenXR and a supported headset if actual VR is required.
