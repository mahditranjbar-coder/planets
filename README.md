# Gravity and Comet Simulator

An interactive browser gravity lab that generates planetary systems and lets
you inspect or modify their evolution.

## Live demo

<https://mahditranjbar-coder.github.io/planets/>

## Features

- randomized star systems with three to seven planets
- approximate circular-orbit initialization with small orbital jitter
- editable body masses before starting the simulation
- moons added by clicking a body while the simulation is stopped
- comets launched by dragging across the running simulation
- comet trajectory previews and persistent trails
- pairwise Newtonian gravity and momentum-conserving collision merging
- optional curvature-field and warped-grid visualizations
- live velocity, energy, and orbital-eccentricity diagnostics
- adjustable time scale and curvature intensity

## Interaction

1. Optionally edit masses or click a body to add a moon.
2. Press **Start** to calculate the initial planet and moon velocities.
3. While running, drag on the canvas to choose a comet position and velocity.
4. Use **Restart** or **New random system** to create another system.

## Run locally

The app is self-contained and has no external dependency or build step. Open
`index.html` directly, or serve it locally:

```bash
python -m http.server 8000
```

Then open <http://localhost:8000>.

## Model limits

This is an educational two-dimensional simulation. It uses point-mass
Newtonian gravity, explicit time integration, approximate orbit initialization,
and visually scaled curvature. It is not an ephemeris or relativistic model.
Large time scales and close encounters can produce integration error.

## Deployment

Every push to `main` validates the static application and deploys it through
GitHub Pages using `.github/workflows/pages.yml`.

## License

MIT License. See `LICENSE`.
