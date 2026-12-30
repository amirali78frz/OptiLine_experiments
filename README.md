# OptiLine-Py: experiments

![Three racelines driven by the same controller on Budapest](animations/race_budapest.gif)

*Closed-loop laps on Budapest at 2x speed. The minimum-curvature and PM-OCP lines leave the track (red); DBO-CMA, started from the PM-OCP line, stays within the limits. The limits are checked as in the paper, for a 1.0 m wide vehicle, the width drawn here.*

Notebooks, inputs and videos for the experiments of the paper
*OptiLine-Py: A Raceline Optimisation Framework*.

The OptiLine-Py package itself:
- GitHub: [github.com/amirali78frz/OptiLine](https://github.com/amirali78frz/OptiLine)
- PyPI: [pypi.org/project/OptiLine-Py](https://pypi.org/project/OptiLine-Py/)

## Requirements

```bash
pip install OptiLine-Py==0.2.12 pandas threadpoolctl psutil jupyter
```

`OptiLine-Py` installs its own dependencies, including `fbga-py` (FBGA velocity
profiler) and `MLTS-point-mass` (point-mass optimal control). Run each notebook
from this folder. Figures are written to `paper_figs/`, which is created on the
first run.

The zeroth-order solvers are unseeded and every result is the mean over three
runs, so a rerun reproduces the reported numbers up to their standard deviation.
Every notebook logs wall-clock and CPU time (all threads and worker processes)
for each method.

Method names follow the paper: SP (shortest path), MC (minimum curvature),
PM-OCP (point-mass minimum-lap-time OCP), DT-OCP (double-track minimum-lap-time
OCP, Vehicle 2 only), BZO (bilevel zeroth-order) and DBO (direct black-box
optimisation), each with the ZORM (-ZO) or CMA-ES (-CMA) solver. In the code the
DBO solver is `Blackbox_raceline` and the BZO solver `Opt_min_CurvTime`.

Vehicle numbers are the other way round in the paper. The small-scale vehicle of
`Experiments.ipynb` (Vehicle 1 here) is Vehicle 2 there, and the full-scale car of
`Experiments_GGV_extraction.ipynb` (Vehicle 2 here, `input_files/vehicle_2/`) is
Vehicle 1.

## Notebooks

| Notebook | Content | Paper |
|---|---|---|
| `Experiments.ipynb` | Vehicle 1 on Brands Hatch, Zandvoort, Catalunya and Budapest: SP, MC, PM-OCP, BZO and DBO with ZORM and CMA-ES; computation times; speed and lateral offset against PM-OCP; initialisation modes; convergence; the number of cost evaluations and the effect of half and double iteration budgets, from the saved runs in `budget_results/` (set `RUN_BUDGET = True` to redo them); the RMS longitudinal-acceleration cost; the QC/PQC figure, replotted from the saved 25-map run in `QC_PQC_results/` (set `RUN_QC = True` to redo that run) | Vehicle 1 results, QC and PQC verification, Appendix A |
| `Experiments_GGV_extraction.ipynb` | Full-scale Catalunya with the GGV envelope extracted from the double-track minimum-lap-time solution (DT-OCP): all methods against PM-OCP and DT-OCP, velocity profiles and racelines with zooms on two corners, path length and envelope usage | Results with Vehicle 2 on a full-scale circuit |
| `Experiments_nondiff.ipynb` | Two non-differentiable costs on Budapest: the time spent near the acceleration limit, and the lap time of a simulated closed loop (kinematic bicycle, tracking controller, slow steering actuator), with the videos in `animations/` | Custom non-differentiable cost; closed-loop trackability |
| `Experiments_fbga.ipynb` | The FBGA profiler in place of the forward--backward profiler, for both proposed methods on Sepang (cells up to the benchmark summary), plus further FBGA tests (generic g--g envelopes, downforce, g--g usage, discretisation) | Appendix B |

## Folders

- **`maps/`**: the 25 real circuits of the track library (F1TENTH racetracks,
  scaled from the TUM racetrack database). Each folder holds
  `<name>_centerline.csv` with columns `x, y, w_tr_right, w_tr_left` in metres,
  and the circuit image and its `.yaml`.
- **`input_files/`**:
  - Vehicle 1: the GGV envelope (`ggv.csv`), the drive limit
    (`ax_max_machines.csv`), and the vehicle and solver parameters
    (`racecar.ini`).
  - Vehicle 2, the full-scale Catalunya case: the track (`Catalunya.txt`), the
    vehicle (`vehicle_2/vehicle.json`), the extracted GGV envelope
    (`ggv_sportcar.json`), and the two reference solutions, DT-OCP
    (`mlt_dt_sol_selected.csv`) and PM-OCP (`mlts_pm_solution.csv`).
- **`QC_PQC_results/`**: the saved results of the 25-map QC/PQC run, from which
  the QC figure is drawn.
- **`budget_results/`**: the saved lap times of BZO and DBO at half, one and two
  times the paper's iteration budgets, and of DBO-ZO on Catalunya with a larger
  smoothing radius.
- **`animations/`**: one video per line of the closed-loop example on Budapest,
  driven at its planned speed: minimum curvature, centreline, lap-time optimum,
  PM-OCP, and the median DBO-ZO and DBO-CMA runs, started from the
  minimum-curvature line and from the PM-OCP line (`*_from_PM_OCP.mp4`). The
  left panel shows the whole track and where the car left the limits; the right
  panel follows the car and plots its excursion beyond the limits along the lap.
  `race_budapest.gif`, shown at the top of this page, races three of these lines.

## Licence

The notebooks, results and animations are released under the GNU Lesser General
Public License v3.0 (see [LICENSE](LICENSE)), as is the
[OptiLine-Py](https://github.com/amirali78frz/OptiLine) package.

- The maps in `maps/` come from
  [f1tenth_racetracks](https://github.com/f1tenth/f1tenth_racetracks) and are
  under the GNU General Public License v3.0 (see [maps/LICENSE](maps/LICENSE)),
  except Berlin and Modena, which come from
  [global_racetrajectory_optimization](https://github.com/TUMFTM/global_racetrajectory_optimization)
  of the Technical University of Munich (LGPL-3.0).
- `ggv.csv`, `ax_max_machines.csv` and `racecar.ini` in `input_files/` are taken
  or adapted from the same TUM repository (LGPL-3.0).
