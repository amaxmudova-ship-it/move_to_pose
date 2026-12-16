# Lab 13: Move to pose, digits 78

| File | What it is |
|---|---|
| `Lab13_move_to_pose_sim.qrs` | TRIK Studio program for the 2D simulator |
| `Lab13_move_to_pose_real.qrs` | The same program for the real robot |
| `Lab13_Move_to_pose.ipynb` | Colab notebook: reads the logs, plots trajectory and rho/alpha/beta, eigenvalues and the 3 conditions, measured vs predicted time constants |

## The program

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
| `r`, `B` | 0.028, 0.154 | 0.042. 0.194 |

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

