# Black-Box PID Tuning on Mobile Robot Hardware

Official experimental dataset, raw hardware logs, and reproducibility artifacts accompanying our study on black-box optimization algorithms (**BO-L**, **CMA-ES**, **PSO**, and **SPSA**) for tuning linear and angular PID controllers on a physical mobile robot.

> **Author:** PhD Student in Robotics, University of Western Macedonia (UoWM)  
> **Scope:** Real-world hardware optimization logs, odometry-vs-LiDAR drift tracking, and comparative benchmark summaries.

---

## Repository Structure

```text
.
├── data/
│   └── real_world/
│       ├── bo_l/          # Bayesian Optimization (Local) hardware & robot logs
│       ├── cma_es/        # CMA-ES optimization results & robot logs
│       ├── pso/           # Particle Swarm Optimization results & robot logs
│       └── spsa/          # SPSA optimization results & robot logs
├── scripts/               # Parsing and plotting scripts for paper figures/tables
├── figures/               # Generated figures (PDF/PNG)
└── README.md
```

---

## Real-World Hardware Summary

Each optimization run tuned **6 PID gains** (`Kp_lin, Ki_lin, Kd_lin, Kp_ang, Ki_ang, Kd_ang`) directly on hardware using closed-loop test moves and a composite cost function $J$. LiDAR-vs-odometry drift was monitored after every evaluation (average of 5 samples per step).

| Algorithm | Evaluations | Total Time | Best Cost ($J$) | Worst Cost ($J$) | Best Run | Peak Avg LiDAR–Odom Offset | Core Hardware Behavior |
| :--- | :---: | :---: | :---: | :---: | :---: | :---: | :--- |
| **PSO** | 36 (6 gen × 6) | 442.92 s (7.38 min) | **418.0** | 683.0 | Run #12 (Gen 2) | **103.87 mm** (Iter 33) | Fastest to beat $J=450$, lowest peak drift, zero spikes, broad repeatable basin (`444–466`). |
| **CMA-ES** | 50 (10 gen × 5) | 628.37 s (10.47 min) | 473.0 | **629.0** | Run #36 (Gen 8) | 166.02 mm (Iter 47) | Tightest variance; gains froze by Gen 5, empirically exposing a ~100–115 unit hardware noise floor. |
| **BO-L** | — | — | 475.0 | 2912.4 | — | Sudden ~600 mm jump | Competitive best score, with occasional extreme exploration spikes. |
| **SPSA** | 40 (20 iter × 2) | 472.64 s (7.88 min) | 498.0 | 2853.0 | Run #14 (Iter 7) | 178.21 mm (Iter 33) | Noisy gradient estimates caused boundary saturation from Iter 2 onward; 15/40 evals > 1000. |

### Best Discovered PID Gains (Hardware)

| Algorithm | $K_{p,\text{lin}}$ | $K_{i,\text{lin}}$ | $K_{d,\text{lin}}$ | $K_{p,\text{ang}}$ | $K_{i,\text{ang}}$ | $K_{d,\text{ang}}$ | Best $J$ |
| :--- | :---: | :---: | :---: | :---: | :---: | :---: | :---: |
| **PSO** (Run #12) | 9.60 | 3.57 | 7.40 | 8.19 | 3.40 | 4.77 | **418.0** |
| **CMA-ES** (Run #36) | 11.22 | 2.48 | 15.53 | 4.02 | 3.46 | 7.06 | 473.0 |
| **SPSA** (Run #14) | 19.18 | 0.82 | 29.18 | 10.00 | 0.00 | 14.18 | 498.0 |

---

## Log File Formats

Each algorithm folder contains two paired files:

1. **Optimization Summary (`<algo>_optimization_results_2.txt`)**
   * Tab-separated log containing generation/iteration index, the 6 PID parameters, best cost so far, actual measured cost $J$, and elapsed timestamp in seconds.
2. **Robot & Telemetry Log (`robot_log_*.txt`)**
   * Full timestamped execution log including ZMQ/TCP commands, parsed PID gains (`12,...` linear, `13,...` angular), received cost $J$, 5-sample LiDAR vs. robot odometry comparisons, and drift warnings.

---

## Key Empirical Takeaways

* **Sample efficiency & safety on hardware:** PSO achieved the best overall cost (**418.0**) in the shortest wall-clock time (**7.38 min**) with zero runaway evaluations and the lowest peak drift (**103.87 mm**).
* **Measuring the real-world noise floor:** CMA-ES collapsed to virtually identical gains across Generations 7–10 (`~[11.22, 2.48, 15.53, 4.02, 3.46, 7.06]`), yet still yielded costs spanning **`473.0` to `588.0`**—directly quantifying the physical hardware noise floor (~100–115 cost units peak-to-peak).
* **Gradient-estimation vulnerability:** Under real-world sensor noise, SPSA's two-evaluation gradient approximation amplified noise and pinned gains to the search-space boundaries (`0` and max).

---

## 📖 Citation

If you use these datasets or logs in your research, please cite the accompanying paper:

```bibtex
@article{your_paper_key_2026,
  title   = {Your Paper Title Here},
  author  = {Your Name and Co-authors},
  journal = {Conference / Journal Name},
  year    = {2026}
}
```

---

## 📜 License

All experimental logs and scripts in this repository are released for academic and research reproducibility.
