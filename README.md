# ApexAI

**Physics-informed racing line optimization, multi-agent trajectory prediction, and real-time Formula 1 race simulation.**

![Status](https://img.shields.io/badge/status-in%20development-orange) ![Python](https://img.shields.io/badge/Python-3776AB?logo=python&logoColor=white) ![TypeScript](https://img.shields.io/badge/TypeScript-3178C6?logo=typescript&logoColor=white) ![Focus](https://img.shields.io/badge/focus-optimal%20control%20%26%20ML-2563EB)

## Overview

ApexAI is a racing intelligence project designed to calculate the fastest feasible racing line for a car and dynamically adapt that line to changing race conditions. The system combines vehicle physics, mathematical optimization, model predictive control (MPC), and eventually multi-agent machine learning to generate real-time driving recommendations.

The long-term goal is to visualize every car on a Formula 1 circuit with continuously updated trajectories and directional arrows that show where each driver is likely to go and where they should go to maximize performance while accounting for traffic, overtaking opportunities, and physical constraints.

Development starts with a standalone, single-car racing simulator before expanding to historical and live F1 telemetry.

> **Project status:** In development. Phase 1 is the initial implementation milestone. Features, architecture, and performance targets below describe the intended system, not completed functionality or measured results.

## Phase 1 — Single-Car Optimal Racing Line

The initial goal is to simulate one car autonomously completing laps on a closed circuit while continuously computing its recommended racing trajectory from its current position, heading, and speed.

Unlike a static racing line, the dynamic planner will adjust when the car deviates from the reference path, approaches a corner too quickly, or experiences a change in available grip.

- [ ] Generate a closed 2D circuit with explicit track boundaries and curvature.
- [ ] Implement vehicle dynamics with acceleration, braking, steering, and tire-grip constraints.
- [ ] Optimize a full-lap racing line and target speed profile.
- [ ] Implement receding-horizon MPC for continuous trajectory replanning.
- [ ] Simulate autonomous laps and recovery from feasible disturbances.
- [ ] Visualize live directional arrows, braking zones, acceleration zones, and target speeds.
- [ ] Add interactive controls to pause, reset, and perturb the vehicle state.
- [ ] Benchmark lap time, constraint violations, recovery behavior, and planning latency.

Phase 1 will run offline without paid APIs, historical race data, a GPU, or machine learning.

## Planned Features

| Feature | Description |
| --- | --- |
| Optimal racing line | Compute a minimum-time reference trajectory under vehicle and track constraints. |
| Dynamic trajectory planning | Continuously replan from the current vehicle state using MPC. |
| Interactive race visualization | Animate cars, directional arrows, target speeds, braking and acceleration zones. |
| Multi-agent simulation | Simulate multiple interacting vehicles on the same circuit. |
| Traffic-aware optimization | Generate feasible overtaking, defensive, and following trajectories. |
| ML trajectory prediction | Forecast rival movements using temporal models and graph neural networks. |
| Historical race replay | Replay real F1 telemetry and evaluate forecasts without future-data leakage. |
| Live race analysis | Generate estimated trajectories and recommendations from incoming F1 telemetry. |
| What-if analysis | Explore alternative maneuvers and racing conditions in simulation. |

## How It Works

### Physics and optimal control

The system first computes a global racing line and a feasible speed profile. The objective is to minimize lap time rather than distance traveled:

$$
\min T = \int_0^L \frac{1}{v(s)}\,ds
$$

Here, $s$ is distance along the trajectory, $L$ is its total length, and $v(s)$ is speed. The optimization is constrained by track boundaries, vehicle dynamics, steering, acceleration, braking, and available grip.

Minimum-curvature optimization provides an initial solution; constrained minimum-time optimization refines the path and speed together. A local MPC planner then repeatedly optimizes a short future trajectory from the latest car state, applies the first feasible control, and replans. Local numerical optimization does not guarantee a globally optimal solution.

### Multi-agent intelligence (future phases)

Nearby vehicles will be represented through relative position, velocity, track context, and historical behavior. A temporal graph neural network will learn interactions between drivers and generate probabilistic trajectory forecasts. The traffic-aware planner will use these forecasts to evaluate candidate maneuvers while respecting physical and collision constraints.

**Predicted trajectories** describe likely driver behavior; **recommended trajectories** describe what the optimizer proposes. These are separate outputs.

## Architecture

### Initial closed-loop system

```mermaid
flowchart TD
    A[Track geometry and vehicle parameters] --> B[Global racing line and speed profile]
    B --> C[Local MPC planner]
    D[Current vehicle state] --> C
    C --> E[Apply first feasible control]
    E --> F[Vehicle physics simulator]
    F --> D
    B --> G[Interactive dashboard]
    C --> G
    D --> G
    C --> H[Evaluation and solver diagnostics]
```

Future phases extend this loop with historical/live telemetry ingestion, state estimation, rival trajectory prediction, and traffic-aware optimal control.

## Planned Visualization

The dashboard will show a top-down circuit map with the current car position, a full-lap reference line, and a continuously updated local trajectory with directional arrows.

| Overlay | Meaning |
| --- | --- |
| 🟢 Green | Recommended acceleration |
| 🟡 Yellow | Near-neutral acceleration / cornering |
| 🔴 Red | Recommended braking |
| ⚪ Dashed gray | Global reference racing line |
| 🔵 Blue dashed | Predicted trajectory (future phases) |

The first dashboard will also expose current speed, target speed, lap time, planning status, and controls for testing recovery from vehicle-state disturbances. Later versions will support driver selection, race replay, and multiple simultaneous trajectory overlays.

## Technology Stack

| Layer | Planned technologies |
| --- | --- |
| Numerical computing and physics | Python, NumPy, SciPy |
| Optimization and control | CasADi, MPC |
| Backend and streaming | FastAPI, asyncio, WebSockets |
| Frontend | React, TypeScript, Vite, PixiJS, Plotly |
| Machine learning | PyTorch, PyTorch Geometric, scikit-learn, XGBoost |
| Racing data | FastF1, OpenF1 |
| Data storage | Parquet, DuckDB |
| Testing and deployment | pytest, Ruff, GitHub Actions, Docker Compose |

The first phase prioritizes numerical computing, optimization, simulation, and visualization. ML and additional infrastructure are deferred until needed.

## Repository Structure

Planned layout (directories will be introduced as their phases are implemented):

```text
apex-ai/
├── configs/          # Track, vehicle, and experiment configurations
├── tracks/           # Circuit geometry and coordinate transforms
├── physics/          # Vehicle dynamics, tire forces, aerodynamics
├── optimization/     # Global racing lines, speed profiles, and MPC
├── simulation/       # Closed-loop vehicle and multi-agent simulation
├── backend/          # API and real-time streaming
├── frontend/         # Interactive racing dashboard
├── data/             # Telemetry ingestion and preprocessing
├── models/           # Trajectory and overtake prediction (later phases)
├── training/         # ML training pipelines (later phases)
├── evaluation/       # Benchmarks and reproducible experiments
├── tests/            # Automated tests
├── project.md        # Detailed project specification
└── README.md
```

## Development Roadmap

| Phase | Milestone | Status |
| --- | --- | --- |
| 1 | Single-car dynamic optimal racing line | Initial milestone |
| 2 | Real F1 circuit integration | Planned |
| 3 | Historical F1 telemetry and race replay | Planned |
| 4 | Multi-car race simulation | Planned |
| 5 | Traffic-aware racing lines and overtaking | Planned |
| 6 | ML-based rival trajectory prediction | Planned |
| 7 | Advanced physics and race conditions | Planned |
| 8 | Live F1 race integration | Planned |
| Optional | Multi-agent reinforcement learning | Future research |

## Evaluation

ApexAI will be evaluated using reproducible comparisons against simpler baselines rather than visual demonstrations alone.

**Phase 1:** compare centerline following, a global optimized reference follower, and dynamic MPC under identical track and vehicle conditions. Measure lap time, track-boundary violations, control feasibility, cross-track error, disturbance recovery time, and planning latency.

**Later phases:** measure average and final trajectory displacement error (ADE/FDE), collision rate in simulation, overtake prediction F1-score, probability calibration, and generalization to unseen races and circuits. Compare physics-only, ML-only, and hybrid traffic-aware approaches.

Initial engineering targets include a 100 Hz physics step, a 10 Hz local planner (20 Hz stretch goal), 30–60 FPS visualization, and a 3–5 second planning horizon. These are targets to benchmark, not established performance results.

## Getting Started

The project is currently in its initial development stage. Local installation and launch commands will be documented once the Phase 1 simulator and its dependencies are implemented.

See [project.md](project.md) for the detailed architecture, implementation sequence, mathematical models, testing requirements, and acceptance criteria.

## Data Sources and References

- [FastF1](https://github.com/theOehrly/Fast-F1) — historical F1 telemetry and timing data.
- [OpenF1](https://openf1.org/) — historical and live race data for later integration.
- [TUM Global Racing Trajectory Optimization](https://github.com/TUMFTM/global_racetrajectory_optimization) — reference implementations for racing-line optimization.
- [CasADi](https://web.casadi.org/) — numerical optimization and optimal-control tools.
- [F1TENTH Gym](https://github.com/f1tenth/f1tenth_gym) — reference autonomous racing simulation environment.

## Limitations

Public F1 telemetry has limited spatial and temporal resolution and may be delayed. Vehicle parameters and tire behavior will be approximations rather than proprietary team data. Live trajectories will be estimates, and counterfactual simulation outcomes cannot establish what would have happened in an actual race.

ApexAI is an independent research and software engineering project. It is not affiliated with Formula 1, the FIA, or any racing team, and is not intended to control real vehicles.
