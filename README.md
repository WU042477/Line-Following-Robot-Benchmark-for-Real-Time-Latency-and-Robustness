# LF-RT: Line-Following Robot Benchmark for Real-Time Latency and Robustness

🚗 **LF-RT** (Line-Following Robot Benchmark for Real-Time Latency and Robustness)  
This project is currently an **independent exploratory benchmark** on line-following robots, focusing on:  
- Measuring **end-to-end latency (E2E)** in perception-to-control loops  
- Evaluating **robustness success rates** across different scenarios  
- Providing reproducible **logging formats, plotting scripts, and evaluation pipelines**  

The direction is **closely related to Smart Service Robotics (Autonomous Navigation and Control)**, and the benchmark may serve as a foundation for potential future research collaboration.


---

## 📂 Repository Structure
```

intelligent-tracking-car/
├── logs/              # Raw latency logs (Baseline / Now)
├── results/           # Success rate statistics (three scenarios)
├── plots/             # Generated plots (latency\_curve.png / success\_bars.png)
├── scripts/           # Plotting and statistics scripts
├── docs/              # Auto-generated statistics (median/p95/max)
└── README.md

```

---

## 🧪 Evaluation Methodology

### 1. E2E Latency
- **Definition**: Time difference between sensor acquisition (`t_sense`) and control command issuance (`t_cmd`).  
- **CSV format**:
```

frame\_id,t\_sense\_ms,t\_cmd\_ms,e2e\_ms,loop\_hz,error\_px,mode
1,170.124,170.207,83,18.7,12,baseline
2,170.178,170.256,78,18.9,10,baseline

```
- **Baseline**: P-control at 10–20Hz  
- **Now**: PID + filtering at 50–100Hz  

> Metrics: median, p95, max (ms)

### 2. Success Rate
- **Scenarios**:
  1. `corridor` — straight line + mild curve  
  2. `turn` — continuous turns  
  3. `dim` — low-light condition  
- **CSV format**:
```

scenario,version,trials,success,success\_rate
corridor,baseline,30,24,
corridor,now,30,29,

````

---

## 📊 Results

### Latency Curve (latency_curve.png)
- X-axis: frame/loop index  
- Y-axis: E2E latency (ms)  
- Two curves: Baseline vs Now  
- Legend shows **median/p95/max**

### Success Rate Bar Chart (success_bars.png)
- X-axis: scenario (corridor/turn/dim)  
- Y-axis: success rate (%)  
- Each scenario has two bars: Baseline vs Now  

---

## ⚙️ Usage
```bash
# Generate latency curve
python3 scripts/plot_latency.py

# Generate success rate bar chart
python3 scripts/plot_success.py
````

**Outputs**:

* `plots/latency_curve.png`
* `plots/success_bars.png`
* `docs/stats_latency.txt`

---

## 🎯 Milestones

* [x] Line-following benchmark (Baseline vs Now)
* [ ] Basic obstacle avoidance integration (ultrasonic / vision threshold)
* [ ] Localization / loop closure (SLAM interface)
* [ ] Expansion into **Smart Service Robotics Benchmark**

---

## 📚 Related Work

* F-LOAM (IROS 2021) — lightweight LiDAR odometry and mapping
* SSL\_SLAM (RA-L 2021) — solid-state LiDAR localization and mapping
* ROS 2 performance optimization (CJME 2023) — latency and jitter evaluation

---

## 👤 Author

### Wu Sirui

* Xiamen University Malaysia, Year 2
* Contact: [wssrmm1978@outlook.com](mailto:wssrmm1978@outlook.com)

Supervisor: 

---

