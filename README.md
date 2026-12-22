# Black-Box PID Tuning on Mobile Robot Hardware & Simulation

Official experimental dataset and raw logs accompanying our study on black-box optimization algorithms (**BO-L**, **CMA-ES**, **PSO**, and **SPSA**) for tuning linear and angular PID controllers in both **simulation** and **real-world mobile robot hardware**.

> **Author:** George Ktistakis, PhD Student in Robotics, University of Western Macedonia (UoWM)  
> **Scope:** Simulation benchmarks, real-world hardware optimization logs, odometry-vs-LiDAR drift tracking, and comparative summaries.

---

## Repository Structure

```text
.
├── data/
│   ├── sim/
│   │   ├── bayesian_optimization_results.txt
│   │   ├── cmaes_optimization_results.txt
│   │   ├── pso_optimization_results.txt
│   │   ├── pso_optimization_results.txt
│   │   └── MATLAB Terminal Outputs.txt
│   └── real_world/
│       ├── bo_l/          # Bayesian Optimization (Local) hardware & robot logs
│       ├── cma_es/        # CMA-ES optimization results & robot logs
│       ├── pso/           # Particle Swarm Optimization results & robot logs
│       └── spsa/          # SPSA optimization results & robot logs
├── figures/               # Generated figures (PDF/PNG)
├── DATA_LICENSE           # CC BY 4.0 License for datasets, logs & figures
└── README.md
```

---

## Simulation Summary

| Algorithm | Evaluations | Total Time | Best Cost ($J$) | Worst Cost ($J$) | Best Run |
| :--- | :---: | :---: | :---: | :---: | :---: |
| **PSO** | 48 (6 gen × 8) | 336.90 s (5.62 min) | **342.69** | 1228.19 | Run #37 (Gen 5) |
| **BO-L** | 25 | 220.96 s (3.68 min) | 388.43 | 1145.61 | Run #7 |
| **SPSA** | 40 (20 iter × 2) | 352.96 s (5.88 min) | 432.60 | 1080.71 | Run #39 (Iter 20) |
| **CMA-ES** | 150 (15 gen × 10) | 797.90 s (13.30 min) | 448.00 | **704.12** | Run #55 (Gen 6) |

### Best Discovered PID Gains (Simulation)

| Algorithm | $K_{p,\text{lin}}$ | $K_{i,\text{lin}}$ | $K_{d,\text{lin}}$ | $K_{p,\text{ang}}$ | $K_{i,\text{ang}}$ | $K_{d,\text{ang}}$ | Best $J$ |
| :--- | :---: | :---: | :---: | :---: | :---: | :---: | :---: |
| **PSO** (Run #37) | 1.47 | 0.19 | 15.29 | 11.21 | 3.10 | 16.72 | **342.69** |
| **BO-L** (Run #7) | 7.82 | 0.60 | 10.01 | 3.54 | 0.29 | 4.60 | 388.43 |
| **SPSA** (Run #39) | 17.99 | 1.00 | 0.16 | 3.49 | 3.35 | 22.44 | 432.60 |
| **CMA-ES** (Run #55) | 2.36 | 2.75 | 0.80 | 2.54 | 1.34 | 2.60 | 448.00 |

---

## Real-World Hardware Summary

Each optimization run tuned **6 PID gains** (`Kp_lin, Ki_lin, Kd_lin, Kp_ang, Ki_ang, Kd_ang`) directly on hardware using closed-loop test moves and a composite cost function $J$. LiDAR-vs-odometry drift was monitored after every evaluation (average of 5 samples per step).

| Algorithm | Evaluations | Total Time | Best Cost ($J$) | Worst Cost ($J$) | Best Run | Peak Avg LiDAR–Odom Offset |
| :--- | :---: | :---: | :---: | :---: | :---: | :---: |
| **PSO** | 36 (6 gen × 6) | 442.92 s (7.38 min) | **418.0** | 683.0 | Run #12 (Gen 2) | **103.87 mm** (Iter 33) |
| **CMA-ES** | 50 (10 gen × 5) | 628.37 s (10.47 min) | 473.0 | **629.0** | Run #36 (Gen 8) | 166.02 mm (Iter 47) |
| **BO-L** | — | — | 475.0 | 2912.4 | — | Sudden ~600 mm jump |
| **SPSA** | 40 (20 iter × 2) | 472.64 s (7.88 min) | 498.0 | 2853.0 | Run #14 (Iter 7) | 178.21 mm (Iter 33) |

### Best Discovered PID Gains (Hardware)

| Algorithm | $K_{p,\text{lin}}$ | $K_{i,\text{lin}}$ | $K_{d,\text{lin}}$ | $K_{p,\text{ang}}$ | $K_{i,\text{ang}}$ | $K_{d,\text{ang}}$ | Best $J$ |
| :--- | :---: | :---: | :---: | :---: | :---: | :---: | :---: |
| **PSO** (Run #12) | 9.60 | 3.57 | 7.40 | 8.19 | 3.40 | 4.77 | **418.0** |
| **CMA-ES** (Run #36) | 11.22 | 2.48 | 15.53 | 4.02 | 3.46 | 7.06 | 473.0 |
| **SPSA** (Run #14) | 19.18 | 0.82 | 29.18 | 10.00 | 0.00 | 14.18 | 498.0 |

---

## Log File Formats

- **Simulation Logs (`data/sim/`):** Tab-separated logs containing iteration/generation index, the 6 PID parameters, (`Predicted_J` for BO-L), `Actual_J`, and `Timestamp_Sec`, ending with an `OPTIMIZATION COMPLETE SUMMARY` block.
- **Real-World Hardware Logs (`data/real_world/<algo>/`):** Each algorithm folder contains two paired files:
  1. **Optimization Summary (`<algo>_optimization_results*.txt`)** — Tab-separated log containing generation/iteration index, the 6 PID parameters, actual measured cost $J$, and elapsed timestamp in seconds.
  2. **Robot & Telemetry Log (`robot_log_*.txt`)** — Full timestamped execution log including ZMQ/TCP commands, parsed PID gains (`12,...` linear, `13,...` angular), received cost $J$, 5-sample LiDAR vs. robot odometry comparisons, and drift warnings.

---

## Citation

If you use these datasets or logs in your research, please cite the accompanying paper:

```bibtex
@article{your_paper_key_2026,
  title   = {Your Paper Title Here},
  author  = {George Ktistakis and Co-authors},
  journal = {Conference / Journal Name},
  year    = {2026}
}
```

---

## License

All experimental datasets, raw simulation and hardware logs, and figures in this repository are licensed under the [Creative Commons Attribution 4.0 International License (CC BY 4.0)](DATA_LICENSE).
