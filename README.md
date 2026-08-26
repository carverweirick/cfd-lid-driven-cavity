# cfd-lid-driven-cavity

From scratch CFD solver simulating the lid driven cavity problem using finite differences, validated against published benchmark data.

## Getting started

The solver lives in [`lid_driven_cavity.ipynb`](lid_driven_cavity.ipynb), a Jupyter notebook that:

1. Derives and implements a 2D incompressible Navier–Stokes solver in vorticity–streamfunction form using finite differences.
2. Marches the solution to steady state (SOR for the streamfunction Poisson equation, explicit time-stepping for vorticity transport).
3. Validates the result against the classic benchmark data of [Ghia, Ghia & Shin (1982)](https://doi.org/10.1016/0021-9991(82)90058-4).
4. Visualizes the flow (streamlines, vorticity field).

### Setup

```bash
python3 -m venv .venv
source .venv/bin/activate
pip install -r requirements.txt
jupyter lab lid_driven_cavity.ipynb
```

Then run all cells. The default case (Re=100 on a 61x61 grid) takes under a minute to converge.
