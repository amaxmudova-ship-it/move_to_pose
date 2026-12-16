# Lab 13: Move to pose, digits 78

| File | What it is |
|---|---|
| `Lab13_move_to_pose_sim.qrs` | TRIK Studio program for the 2D simulator |
| `Lab13_move_to_pose_real.qrs` | The same program for the real robot |
| `Lab13_Move_to_pose.ipynb` | Colab notebook: reads the logs, plots trajectory and rho/alpha/beta, eigenvalues and the 3 conditions, measured vs predicted time constants |

## The program

Blocks:
```
gyro bias (2 s at rest) → init → loop over the waypoints → gyro → odometry → Kalman filter → rho, alpha, beta → control → motors → log file.
```

Control law (in % of motor power):

```
v     = k_rho * rho * cos(alpha)
omega = k_alpha * alpha + k_beta * beta
left  = v - omega,   right = v + omega
```

Corners (option 1): the robot stops within `threshold` of the point, turns in place to the next heading, waits until it stands still, then drives the next line.

`test = 0` draws 78, `test = 1` is the step test from (0, 0, 0°) to (1.0, 0.5, 0°).

Settings in the first block:

| | 2D simulator | real robot |
|---|---|---|
| `k_rho, k_alpha, k_beta` | 298, 80, −30 | 178, 48, −18 |
| `k_turn`, `turn_min` | 60, 0 | 36, 15 % |
| `u_max` (power limit) | 100 % | 50 % (+10 % dead-zone compensation) |
| `u_dz` (dead-zone compensation) | 0 | 10 % |
| `threshold`, `threshold_th` | 2 cm, 0.05 rad | 3 cm, 0.07 rad |
| `gyro_sign` | −1 | +1 |
| `r`, `B` | 0.028, 0.154 | **your measured values** |

The simulator motor (0.096 rad/s per %) is slower than the real one (0.161 rad/s per %, Session 5), so both gain sets are the **same in robot units**: k_rho = 0.80, k_alpha = 2.8, k_beta = −1.05.

## Waypoints of 78

| Point | x, m | y, m | heading on arrival | heading after the turn |
|---|---|---|---|---|
| 0 (start) | 0.0 | 0.0 | 0° | 0° |
| 1 | 0.5 | 0.0 | 0° | −90° |
| 2 | 0.5 | −1.0 | −90° | 0° |
| 3 | 0.7 | −1.0 | 0° | 90° |
| 4 | 0.7 | −0.5 | 90° | 0° |
| 5 | 1.2 | −0.5 | 0° | 90° |
| 6 | 1.2 | 0.0 | 90° | 180° |
| 7 | 0.7 | 0.0 | 180° | −90° |
| 8 | 0.7 | −1.0 | −90° | 0° |
| 9 | 1.2 | −1.0 | 0° | 90° |
| 10 | 1.2 | −0.5 | 90° | 90° |

## Results

### Stability analysis (4 gain sets, robot units)

| Gain set (simulator, %) | k_rho, k_alpha, k_beta | Eigenvalues | Locally stable | Real roots | Strongly stable |
|---|---|---|---|---|---|
| stable: 298, 80, −30 | 0.80, 2.79, −1.05 | −0.80, −0.61, −1.39 | yes | yes | yes |
| k_beta = 0: 298, 80, 0 | 0.80, 2.79, 0 | −0.80, **0**, −1.99 | no | yes | — |
| k_alpha < k_rho: 298, 20, −30 | 0.80, 0.70, −1.05 | −0.80, **+0.05 ± 0.91j** | no | no | no |
| not strongly stable: 298, 80, −67 | 0.80, 2.79, −2.34 | −0.80, −1.00 ± 0.94j | yes | no | no |

Predicted time constants (stable set): τ_rho = 1/k_rho = **1.25 s**; the two (alpha, beta) modes have τ = 1.65 s and 0.72 s, so beta decays with about **1.65 s** (slow mode).

### Step test, TRIK simulator, stable gains

| | Measured | Predicted |
|---|---|---|
| τ_rho | **1.25 s** | 1.25 s |
| τ_beta | **1.75 s** | 1.65 s |
| time to reach 3 cm | 6.2 s | |
| final position | (0.980, 0.499), 2.0 cm from the goal | |

τ_rho matches exactly: the simulator has no motor lag and no dead zone, so the assumptions of the analysis hold. τ_beta is 6 % above the slow mode, because the faster mode is still present at the start of the fit.
