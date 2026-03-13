# Mastermind City Governance Lab

This repository contains the standalone governance laboratory for testing Mastermind City's reputation and sociocratic federation models.

It is separate from the public Mastermind City website. The browser lab and the Python simulation scaffold live here together so governance experiments can evolve independently of the site.

## Entry Points

- Browser lab: [index.html](./index.html)
- Simulation spec: [SIMULATION_SPEC.md](./SIMULATION_SPEC.md)
- Python simulation scaffold: [simulation/](./simulation/)

## What It Does

- runs single simulations for visual inspection
- runs Monte Carlo batches for statistical comparison
- compares baseline majority, sociocratic circles, and hybrid integrity federation models
- supports 1D parameter sweeps and 2D heatmap sweeps
- exports JSON and CSV result sets
- stores named experiment configurations in browser storage

## Local Development

Serve the repo root locally:

```bash
cd /Users/ab/Documents/10_Active_Projects/coding_projects/mastermind-city-governance-lab
python3 -m http.server 8000
```

Then open `http://localhost:8000/`.

Run the Python scenarios with:

```bash
python3 -m simulation.run --list-scenarios
python3 -m simulation.run --scenario hybrid_infiltration --runs 20
```

## Structure

- [index.html](./index.html): standalone browser interface
- [lab.js](./lab.js): browser simulation engine and analysis logic
- [styles.css](./styles.css): visual system copied into this repo so the lab is self-contained
- [script.js](./script.js): lightweight UI behavior for reveals
- [SIMULATION_SPEC.md](./SIMULATION_SPEC.md): model and experiment design notes
- [simulation/](./simulation/): Python scaffold for repeatable scenario runs
