# CFD Analysis of the SACCON Flying Wing (OpenFOAM 12)

Steady RANS aerodynamic analysis ($\alpha = 0^\circ\text{--}10^\circ$) of a cambered, reflexed SACCON flying wing conducted in **OpenFOAM 12** using an automated Python workflow.

## Overview
- **Geometry:** $43^\circ$ leading-edge sweep planform ($b = 1.682\text{ m}$, $S = 0.888\text{ m}^2$, $AR = 3.19$, $\text{MAC} = 0.651\text{ m}$) with NACA 241-series reflexed camber ($4.4\%$ root to $3.6\%$ tip) and $2^\circ$ tip washout.
- **Mesh:** Half-span symmetry domain generated with `snappyHexMesh` (373,217 cells, $4\text{--}8\text{ mm}$ surface refinement, wake refinement box).
- **Solver & Turbulence:** Steady incompressible RANS (`foamRun -solver incompressibleFluid`, SIMPLEC), $k\text{-}\omega$ SST with Spalding wall functions, $U_\infty = 70\text{ m/s}$ ($Re_{\text{MAC}} = 3.12 \times 10^6$).
- **Automation (`run_saccon.py`):** Computes reference dimensions from STL, populates OpenFOAM dictionaries, meshes once, rotates velocity and force vectors across the AoA sweep, and exports summary tables and plots.

## Aerodynamic Results

| AoA [deg] | $C_L$ | $C_D$ | $C_m$ (25% MAC) | $L/D$ | $y^+_{\text{avg}}$ |
| :---: | :---: | :---: | :---: | :---: | :---: |
| 0 | 0.0739 | 0.0127 | +0.0020 | 5.80 | 111 |
| 2 | 0.1777 | 0.0139 | +0.0001 | 12.77 | 111 |
| 4 | 0.2811 | 0.0191 | -0.0029 | **14.69** | 112 |
| 6 | 0.3861 | 0.0285 | -0.0079 | 13.56 | 112 |
| 8 | 0.4913 | 0.0418 | -0.0138 | 11.76 | 111 |
| 10 | 0.5977 | 0.0626 | -0.0223 | 9.55 | 112 |

- **Lift & Efficiency:** Zero-lift angle at $-1.4^\circ$, lift-curve slope $C_{L,\alpha} = 2.98\text{ rad}^{-1}$, minimum $C_D = 0.0127$, and maximum $L/D = 14.7$ at $\alpha = 4^\circ$.
- **Longitudinal Stability:** Negative $dC_m/dC_L$ about $25\%$ MAC (neutral point $\approx 28\%$ MAC), self-trimming near $\alpha = 2^\circ$.


## Repository Contents
- `docs/SACCON_CFD_Report.pdf` — Full 6-page technical report covering setup, polars, surface $C_p$, streamlines, tip-vortex roll-up, and convergence history.
- `results/summary.csv` — Converged aerodynamic force and moment coefficients ($0^\circ\text{--}10^\circ$).
- `results/` — Extracted aerodynamic polar and flow-field figures from the report.
