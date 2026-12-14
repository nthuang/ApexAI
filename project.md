# ApexAI — Physics-Informed Multi-Agent F1 Racing Intelligence

> A real-time racing-line optimization, trajectory prediction, and multi-agent simulation platform for Formula 1.

## 1. Project overview

ApexAI predicts where race cars are likely to drive and recommends physically feasible racing lines that account for surrounding competitors. It combines vehicle dynamics, optimal control, graph-based machine learning, and interactive simulation in a real-time race dashboard.

The first deliverable is a standalone single-car simulator that continuously computes and displays the fastest feasible trajectory from the car's current position, heading, and speed. It must work on a synthetic circuit without historical telemetry, rival cars, or machine learning. Real F1 circuits and historical telemetry follow; multi-agent traffic, learned forecasts, and live race feeds are later milestones. The final deliverable is an animated circuit map with continuously updated arrows and trajectories for every active car, showing how recommendations change during overtaking, defending, braking, cornering, and congested racing situations.

### Research question

Can a hybrid physics-based and learned multi-agent system improve trajectory forecasting and traffic-aware racing decisions compared with a solo optimal racing line or independent per-car prediction?

### Project goals

- First, compute a minimum-time solo reference line and target speed profile, then continuously replan a feasible local trajectory from the current car state, including recovery after disturbances.
- Display live directional arrows, braking and acceleration zones, and target speeds while the car autonomously completes laps.
- Predict every car's future trajectory using its history, track geometry, and nearby competitors.
- Generate traffic-aware recommended trajectories with collision and track-boundary constraints.
- Simulate competitive races and counterfactual overtaking or defensive decisions.
- Replay historical F1 races without exposing future observations to the prediction system.
- Visualize predictions, recommendations, confidence, and telemetry in real time.
- Integrate a live F1 data provider and evaluate predictions prospectively.
- Quantify the value of physics, traffic awareness, and machine learning through reproducible experiments.

### Non-goals

- Recreating the exact proprietary dynamics, setups, tire models, or strategy systems of F1 teams.
- Building a photorealistic 3D racing game or controlling real vehicles.
- Claiming centimeter-accurate positioning or guaranteed overtakes from public telemetry.
- Treating simulation outcomes as proof of what would have happened in an actual race.

## 2. Phase 1 — Single-car dynamic racing line (first implementation)

**Build this phase completely before starting real F1 data ingestion, multi-car traffic, or ML.** The first runnable application must work offline with one synthetic circuit and one simulated car. Its primary output is a continuously refreshed, physically feasible, time-oriented racing line, not just a static path or a line drawn between waypoints.

### Required architecture

```mermaid
flowchart TD
    A[Synthetic closed circuit and vehicle parameters] --> B[Global racing line and speed optimizer]
    B --> C[Local single-car MPC]
    D[Current simulated car state] --> C
    C --> E[Apply first feasible control]
    E --> F[Fixed-step vehicle simulator]
    F --> D
    B --> G[Live dashboard]
    C --> G
    D --> G
    C --> H[Metrics and solver diagnostics]
```

### Implementation sequence

1. **Track geometry:** build a closed 2D circuit with straights, hairpins and sweeping bends; define explicit left/right boundaries, centerline, arc length, curvature, normals, and start/finish wraparound. Use periodic splines and consistent SI units.
2. **Vehicle model:** implement a kinematic bicycle model with position, heading, speed, wheelbase, steering, acceleration, braking and combined grip limits. Use a fixed physics timestep; add documented approximate aerodynamic drag and downforce if useful. Verify units and constraints with tests.
3. **Baseline:** follow the centerline using a curvature-limited target speed and forward/backward acceleration/braking pass. Compute a feasible reference lap time, accounting for the periodic speed profile at the finish line.
4. **Global racing line:** optimize lateral offsets within track bounds for minimum curvature, then compute a feasible speed profile. Refine with a constrained minimum-time solver (CasADi) coupling path and speed. Treat minimum curvature as a baseline, not proof of minimum time. Cache the reference by track and vehicle parameters.
5. **Dynamic local planner:** implement receding-horizon MPC that starts exactly at the latest estimated vehicle state. Optimize a 3–5 second feasible path and controls, with forward progress, reference speed/line, terminal behavior, smoothness, and track/vehicle constraints. Warm-start from the previous feasible plan, use the global speed profile as lookahead beyond the horizon, and apply only the first control before replanning. A locally optimized solution is not a guarantee of a globally optimal trajectory.
6. **Closed-loop simulation:** drive the car around repeated laps with the planner in control; allow the user to pause, reset, and perturb speed, heading or lateral position. Replan from the changed state, not from the old reference. Handle impossible initial conditions explicitly: attempt feasible recovery where possible, otherwise pause or use a documented conservative fallback and show the failure.
7. **Live visualization:** build a top-down track view, animated vehicle and heading, optional full-lap reference, live upcoming trajectory with directional arrows, braking/acceleration zones, current and target speed, lap/sector time, planning status and constraint diagnostics. Use simulation timestamps to avoid mismatched overlays.
8. **Evaluation:** compare the centerline baseline, global optimized reference follower, and dynamic MPC on the same circuit, vehicle parameters and initial conditions. Test normal laps, speed and heading disturbances, off-reference starts, sharp turns, low grip, wraparound, and solver timeout. Record lap time, boundary violations, control feasibility, cross-track error, recovery time, and planning latency. No target improvement should be claimed until measured.

### Dynamic trajectory contract

Every planning update returns a timestamped, time-parameterized sequence of positions, headings, speeds and controls, starting at the current state, plus solver status, feasibility, and source/fallback metadata. The frontend draws only the latest valid trajectory and never presents an expired plan as current. Color segments using the recommended longitudinal acceleration: green for acceleration, yellow for near-neutral/cornering, red for braking (use configurable thresholds and a legend).

### Initial engineering targets (not guarantees)

| Component | Target |
|---|---|
| Physics simulation | 100 Hz fixed step |
| Local planner | 10 Hz initially; stretch goal 20 Hz if profiling supports it |
| Visualization | 30–60 FPS via interpolation |
| Planning horizon | 3–5 seconds |
| Planner latency | p95 below the selected update period; report hardware and timeout/fallback rate |

### Phase 1 acceptance checklist

- [ ] Launch offline with one command or documented local setup; no API credentials, GPU, or race data required.
- [ ] One simulated car autonomously completes repeated laps on a closed circuit.
- [ ] Full-lap reference line and speed profile are computed from track and vehicle constraints.
- [ ] Recommended trajectory begins at the current car state and refreshes throughout driving, with visible directional arrows and braking/acceleration colors.
- [ ] Changing speed, heading, or lateral position causes a new feasible plan or an explicitly labeled fallback; demonstrate recovery from feasible disturbances.
- [ ] Pause, resume, reset, and overlay toggles work; current speed, target speed, lap time and planner status are visible.
- [ ] Benchmark against the centerline and static-reference follower; report lap time, constraint violations, recovery behavior and latency, with deterministic tests.
- [ ] Document vehicle assumptions, solver limitations, and how to reproduce the demo.

**Out of scope for Phase 1:** real circuit ingestion, FastF1/OpenF1, historical replay, rival agents, overtaking, GNNs, reinforcement learning, full-grid simulation, and advanced tire/energy models. Keep interfaces extensible but do not implement those features until the single-car acceptance checklist passes.

## 3. User experience

### Main dashboard

In Phase 1, the Racing Line Lab is the main dashboard and displays one simulated car with a full-lap reference and a continuously replanned local trajectory. In later phases, an interactive, top-down circuit map displays all active drivers with team colors, driver labels, headings, and speed. The user can select a driver or toggle overlays for the entire field.

| Overlay | Meaning | Suggested styling |
|---|---|---|
| Observed / estimated position | Latest available vehicle state | Team-colored car marker |
| Solo optimal line | Fastest feasible reference without traffic | Gray dashed line |
| Predicted trajectory | Where a driver is likely to go | Blue dashed arrow |
| Recommended trajectory | Where the planner recommends driving | Green solid arrow |
| Alternative candidate | Possible attack, defense, or follow maneuver | Amber arrow |
| Collision risk | Predicted vehicle footprint overlap or unsafe proximity | Red translucent region |
| Uncertainty | Range of plausible future positions | Translucent trajectory envelope |

Trajectories should update continuously, with arrowheads indicating direction. Show short horizons by default to prevent clutter; selecting a driver reveals alternative paths, confidence intervals, and detailed telemetry. All-car recommendations can be enabled simultaneously, but the UI must identify them as conditional individual recommendations unless a jointly feasible plan has been computed.

### Application pages

| Page | Functionality |
|---|---|
| Live Race | Current race positions, predicted paths, recommendations, feed freshness, and event alerts |
| Race Replay | Historical sessions, pause, seek, playback speed, and timestamped prediction comparisons |
| Racing Line Lab | Solo racing line, track curvature, braking points, speed profile, and alternative lines |
| Simulation Sandbox | Configure cars, speed, grip, aggression, starting positions, and traffic scenarios |
| Driver Analysis | Compare trajectory errors, braking behavior, speed profiles, and relative traffic |
| Strategy Analysis | Compare follow, attack, defend, and alternative trajectories in simulation |
| Model Performance | Baseline comparisons, ablations, calibration, latency, and held-out race results |

## 4. System architecture

```mermaid
flowchart TD
    A[Historical / Live F1 telemetry] --> C[Timestamp alignment and state estimation]
    B[Track geometry and vehicle parameters] --> C
    B --> D[Offline solo racing line optimizer]
    C --> E[Multi-agent trajectory predictor]
    C --> F[Traffic-aware MPC planner]
    D --> F
    E --> F
    C --> G[Race simulator and scenario rollouts]
    F --> G
    E --> H[Real-time API and WebSocket stream]
    F --> H
    G --> H
    H --> I[Interactive race dashboard]
    C --> J[Data and evaluation store]
    E --> J
    F --> J
    G --> J
```

Design the simulator, predictor, planner, and dashboard as independently testable components. All modes share a common timestamped state schema. The live and replay adapters must not give the predictor access to future observations.

### Operating modes

1. **Synthetic simulation (first):** one car initially, then multiple agents, act inside a controllable physics environment; high-resolution ground truth is available.
2. **Historical replay:** observed cars follow recorded telemetry; predictions and counterfactual plans are generated without changing the recorded race.
3. **Live observation:** estimates and recommendations update from incoming telemetry; the application never sends control commands to real cars.

## 5. Data sources and engineering

| Source | Intended use |
|---|---|
| [FastF1](https://github.com/theOehrly/Fast-F1) | Historical timing, car telemetry, position data, session metadata |
| [OpenF1](https://openf1.org/) | Historical and potentially subscription-based live telemetry, location, timing, weather and race control |
| [TUM Global Race Trajectory Optimization](https://github.com/TUMFTM/global_racetrajectory_optimization) | Reference algorithms for curvature and time optimization |
| [F1TENTH Gym](https://github.com/f1tenth/f1tenth_gym) | Reference racing environment and simulation techniques; not an F1 vehicle model |
| Synthetic simulation | High-resolution trajectories, controlled scenarios, known track boundaries and agent actions |

Confirm current provider coverage, pricing, licenses, rate limits, and live access before integration. Store provider provenance and units alongside data. Do not assume public location samples accurately resolve wheel-to-wheel lateral separation. Track centerlines inferred from telemetry are not surveyed track boundaries; use licensed or otherwise permitted track geometry, or clearly label estimated geometry and widen uncertainty accordingly.

### Data pipeline

1. Ingest session metadata, drivers, timing, telemetry, weather, race-control events and circuit geometry.
2. Normalize units, coordinate frames, driver identifiers and timestamps.
3. Align asynchronous streams using only observations available at prediction time.
4. Estimate position, heading, speed and acceleration; flag stale and missing data.
5. Project positions onto a closed track-relative coordinate system.
6. Construct temporal windows and relative-traffic features.
7. Persist raw data, processed features, predictions and later outcomes separately.
8. Produce versioned datasets and reproducible train/validation/test manifests.

Suggested car-state schema:

```text
session_id, driver_id, event_time, received_time,
x_m, y_m, s_m, d_m, heading_rad, speed_mps, acceleration_mps2,
throttle, brake, gear, lap_number, race_position,
tire_compound, tire_age_laps, estimated_grip,
track_status, state_uncertainty, source, quality_flags
```

Not every field will be available from every provider. Preserve missingness and distinguish measured, inferred, and simulated fields. Maintain both event and receipt times to measure feed delay.

### Track-relative coordinates

Use Frenet-style coordinates: `s` is longitudinal distance along the centerline and `d` is signed lateral displacement. Include local curvature, heading, left/right track boundaries and a lap counter. Handle the start/finish wraparound and ambiguous projections near adjacent track segments or pit lanes.

Relative features include forward/backward gap, lateral separation, relative speed, heading difference, estimated time to collision, upcoming curvature, and overlapping predicted occupancy.

## 6. Physics engine and solo optimal control

Start with a kinematic bicycle model, then add dynamic bicycle equations if the evaluation justifies the complexity.

The initial kinematic state is `(x, y, yaw, v)` and controls are acceleration `a` and steering `delta`:

$$
\dot{x}=v\cos\psi,\quad \dot{y}=v\sin\psi,\quad
\dot{\psi}=\frac{v}{L}\tan\delta,\quad \dot{v}=a
$$

This simplified formulation uses a rear-axle reference and wheelbase `L`. Extend it with tire force limits, combined longitudinal/lateral grip, drag, downforce, acceleration and braking limits, and approximate tire degradation. All parameters must be documented as estimates or simulation assumptions unless independently validated.

### Solo racing-line optimizer

- Baseline: track centerline with a curvature-limited speed profile.
- Intermediate: minimum-curvature path with a forward/backward speed pass.
- Advanced: constrained minimum-time trajectory optimization with coupled path and speed.

Minimize lap time:

$$
T=\int_0^{L_{path}}\frac{1}{v(s)}\,ds
$$

Subject to vehicle dynamics, track boundaries with vehicle-footprint margins, periodic lap conditions, steering limits, braking/acceleration limits, and friction constraints. Use CasADi with an appropriate nonlinear solver for the advanced implementation; compare against simpler baselines.

Outputs: racing-line waypoints, curvature, feasible target speed, acceleration, braking zones and solver status. Cache by circuit, vehicle configuration and grip condition.

### Single-car local MPC

Implement the local planner described in Phase 1 before adding rivals. It uses the global line and speed profile as reference/terminal guidance but is allowed to depart from them to recover feasibility or improve progress. Reuse this planner interface for the subsequent traffic-aware version.

## 7. Multi-agent relative-traffic layer

Represent all active cars as agents with their own state, objectives and candidate maneuvers. Model surrounding vehicles as moving agents rather than static obstacles.

### Candidate maneuvers

- Follow the car ahead at a feasible speed and gap.
- Maintain or return to the solo optimal line.
- Attempt an inside or outside pass when space and speed permit.
- Defend or yield a position subject to modeled race rules.
- Delay an attack to improve exit speed or avoid excessive risk.

Generate time-parameterized paths and compare candidate occupancy against predicted rival occupancy, including uncertainty and full vehicle dimensions. Do not recommend a maneuver when the solver cannot establish feasibility under its modeled constraints.

### Traffic-aware model predictive control (MPC)

At each planning cycle:

1. Estimate the current state and identify interacting rivals.
2. Predict multiple possible future paths for each relevant rival.
3. Generate feasible candidate paths around the solo reference.
4. Optimize controls over a short finite horizon (initially 2–5 seconds).
5. Score candidates for progress, collision risk, smoothness and race objectives.
6. Return the best feasible trajectory or a conservative fallback.
7. Replan as observations change; execute only the first control step in simulation.

Example cost over a horizon:

$$
J=\sum_{k=0}^{H-1}(w_r e_{ref,k}^2+w_c R_{collision,k}+w_u\|\Delta u_k\|^2+w_d D_{tire,k})-w_p\Delta s_H
$$

Here `e_ref` is deviation from the reference, `R_collision` is modeled risk, `D_tire` is a tire-use proxy, `Delta u` penalizes abrupt controls, and `Delta s` rewards progress. Hard constraints cover track containment, vehicle dynamics and control limits; use conservative occupancy margins for collision avoidance. Tune cost weights through simulation and sensitivity analysis.

Avoid optimizing each car in isolation and presenting mutually conflicting paths as a coordinated solution. Use iterative best responses, priority-based planning or joint optimization as an advanced extension; report convergence failures and unresolved conflicts.

## 8. Machine learning

### A. Multi-agent trajectory prediction (flagship model)

Predict future `(s, d)` or `(x, y)` trajectories over 1-, 3- and 5-second horizons. Start with a deterministic model and progress to multimodal predictions with confidence or uncertainty estimates.

| Model | Purpose |
|---|---|
| Constant velocity / acceleration | Essential baseline |
| Track-following kinematic predictor | Physics-aware baseline |
| LSTM or GRU | Temporal single-car baseline |
| Temporal Transformer | Longer-range trajectory forecasting, if justified |
| Temporal GNN / graph attention | Learned interactions among nearby competitors |
| Hybrid physics + GNN | Predict residuals or maneuver-conditioned trajectories for use by MPC |

#### Proposed graph architecture

- Nodes: cars with recent telemetry, track-relative positions and estimated state quality.
- Edges: nearby interacting cars with relative position, velocity, heading and gap features.
- Temporal encoder: GRU or temporal convolution over each car's recent history.
- Graph encoder: message passing or attention across dynamic traffic edges.
- Decoder: `K` candidate future trajectories and associated mode probabilities, or a deterministic trajectory for the MVP.
- Physics integration: predict residuals to a track-following baseline, or constrain/project predictions into feasible track and motion ranges. Retain a raw prediction for diagnostic evaluation.

Train using masked trajectory losses and, for multimodal output, a suitable mixture likelihood or best-of-K loss with mode classification. Evaluate uncertainty calibration and report the effect of any post-processing. Separate prediction from recommendation: a likely human action is not necessarily the optimal action.

### B. Overtake event prediction

Train an XGBoost or logistic regression baseline using relative gaps, speed differential, track segment, tire proxies and recent driver behavior. Define the target before training, such as a sustained on-track position exchange between two specified drivers within a fixed horizon. Exclude or separately label pit-lane changes, retirements, lap-count artifacts and safety-car cases.

Handle class imbalance, calibrate probabilities on validation races, and assess PR-AUC, F1, Brier score, and reliability diagrams. Keep simulator candidate scores separate from learned real-world probabilities.

### C. Reinforcement learning (optional research extension)

Create a Gymnasium/PettingZoo-compatible environment, train a PPO agent against scripted rivals, then consider self-play or multi-agent RL. Reward forward progress, successful passes and smooth driving while penalizing collisions, boundary violations and rule violations. Compare with MPC under identical scenarios. Use domain randomization for grip, braking, driver behavior and sensor noise. Do not make RL a dependency for the core project.

## 9. Multi-agent race simulator

Build a deterministic, seeded 2D simulator with fixed physics timesteps, configurable circuits, and independent vehicle states.

- Support single-car laps, two-car duels, small groups and a full configured grid.
- Include vehicle-footprint collision detection, track boundary checks and lap timing.
- Provide scripted opponent policies: track follower, cautious driver, attacker and defender.
- Evaluate alternate candidate actions via forward rollouts with consistent seeds.
- Model approximate slipstream, dirty air, grip changes, and tire wear only after the basic environment is validated.
- Configure era-specific racing rules rather than hardcoding DRS or other systems across all seasons. Treat rule compliance as approximate unless the implementation is explicitly validated against the applicable regulations.
- Export synthetic trajectories, labels and scenario metadata for ML training.

Required scenarios: clear track, slower car ahead, side-by-side corner entry, defensive opponent, crowded first corner, blocked passing lane, low grip, stale telemetry, and start/finish wraparound. Use a fallback such as a feasible controlled slowdown when planning fails in simulation. In live observation, suppress unsafe or low-confidence recommendations rather than imply control authority.

## 10. Real-time architecture and live F1 integration

Use an asynchronous ingestion service, rolling state buffers, batched ML inference, a traffic-aware planner, and WebSocket updates to the frontend. Replay and live modes implement the same data-source interface.

```text
Provider -> Ingestion -> State estimator -> Prediction -> Planning -> WebSocket -> UI
                                 |              |            |
                                 +--------------+------------+-> Evaluation store
```

### Initial engineering targets (not measured results)

| Component | Target |
|---|---|
| Synthetic simulation | 50–100 Hz physics step |
| State/prediction/planning | 5–10 Hz for multi-car/live operation where hardware and data permit; Phase 1 targets 10–20 Hz |
| Frontend animation | 30–60 FPS through visual interpolation |
| Prediction horizon | 1, 3, and 5 seconds |
| Internal update latency | p95 under 200 ms for a configured grid, or document the measured limit |

Benchmark the full pipeline on specified hardware and separate provider delay from local computation. Rendering interpolation does not create new measured telemetry. Drop or coalesce obsolete messages; use bounded queues, solver timeouts, reconnect handling, and stale-state indicators. Degrade gracefully to baseline predictions when inference or planning is unavailable.

### Live evaluation procedure

1. Verify provider access and usage terms before a race weekend.
2. Lock the model, configuration and feature pipeline before the session.
3. Store predictions with event time, receipt time, model version and target time.
4. Compare predictions with observations only after the target time has passed.
5. Report feed delay, missingness, prediction accuracy and system performance separately.
6. Label extrapolated current positions and uncertainty; do not describe delayed data as instantaneous.

Live position resolution and availability may prevent reliable lane-level accuracy evaluation. Use real data for supported track-progress and event forecasting metrics, and simulator ground truth for precise lateral and collision metrics. Clearly distinguish both in the dashboard and reports.

## 11. Technology stack

| Layer | Technology |
|---|---|
| Language | Python 3, TypeScript |
| Numerical computing | NumPy, SciPy |
| Optimization | CasADi; optional acados after profiling |
| ML | PyTorch, scikit-learn, XGBoost |
| Graph ML | PyTorch Geometric |
| Optional RL | Gymnasium, PettingZoo, Stable-Baselines3 for suitable single-agent setups |
| Data | FastF1, OpenF1, pandas/Polars, Parquet |
| Backend | FastAPI, asyncio, WebSockets |
| Frontend | React, TypeScript, Vite, PixiJS, Plotly |
| Storage | Parquet and DuckDB initially; PostgreSQL/TimescaleDB if persistent services require it |
| Experiment tracking | MLflow, versioned dataset manifests and checkpoints |
| Quality / deployment | pytest, Ruff, TypeScript checks, Docker Compose, GitHub Actions |

Keep Redis, MQTT, distributed queues and additional services optional until measured needs justify them. Pin dependencies and record solver and hardware versions for reproducibility.

## 12. Repository structure

```text
apex-ai/
├── project.md
├── README.md
├── pyproject.toml
├── configs/
│   ├── tracks/
│   ├── vehicles/
│   └── experiments/
├── data/
│   ├── ingestion/
│   ├── preprocessing/
│   └── schemas/
├── physics/
│   ├── vehicle_dynamics.py
│   ├── tire_model.py
│   └── aerodynamics.py
├── tracks/
│   ├── geometry.py
│   └── synthetic.py
├── optimization/
│   ├── solo_racing_line.py
│   ├── speed_profile.py
│   ├── minimum_time.py
│   ├── solo_mpc.py
│   ├── candidate_generation.py
│   └── traffic_mpc.py
├── simulation/
│   ├── environment.py
│   ├── agents.py
│   └── collision.py
├── models/
│   ├── baselines/
│   ├── temporal/
│   ├── graph/
│   └── overtake/
├── training/
├── evaluation/
├── backend/
│   ├── api/
│   ├── streaming/
│   └── services/
├── frontend/
│   └── src/
│       ├── components/
│       ├── visualization/
│       └── pages/
├── notebooks/
├── scripts/
├── tests/
│   ├── unit/
│   ├── integration/
│   └── scenarios/
├── artifacts/               # ignored generated models and results
├── docker-compose.yml
└── .github/workflows/
```

Keep raw datasets, credentials and large model checkpoints out of Git. Publish small permitted test fixtures and data-download scripts. Document third-party licenses and data usage restrictions.

## 13. Evaluation and research design

### Forecasting metrics

- Average displacement error (ADE) and final displacement error (FDE), in meters, at each forecast horizon.
- Longitudinal and lateral errors separately, where the data resolution supports them.
- For multimodal forecasts: minADE/minFDE at fixed K alongside probability-sensitive likelihood or calibration metrics.
- Overtake classification: precision, recall, F1, PR-AUC, Brier score and calibration.
- Break down results by free track, close traffic, corner entry/exit, circuit and data quality.

### Planning and simulation metrics

- Lap and sector time versus centerline and solo-optimizer baselines.
- Collision count per simulated lap or episode, track violations and minimum separation.
- Overtake completion rate among defined attempts, progress, and control smoothness.
- Solver feasibility and fallback rate, including difficult scenarios.
- Performance across varied grip, opponent policies, grid sizes and random seeds.

### Systems metrics

- p50/p95/p99 ingestion, inference, planning and end-to-end processing latency.
- Provider feed delay, observation age, dropped messages and update throughput.
- CPU/GPU and memory usage, dashboard frame rate and reconnect reliability.

### Experimental comparisons

| Experiment | Forecast component | Planner |
|---|---|---|
| B0 | Constant velocity | None |
| B1 | Track-following physics | None |
| B2 | Independent LSTM/GRU | None |
| B3 | Multi-agent temporal GNN | None |
| P0 | Baseline rival forecast | Solo reference follower |
| P1 | Baseline rival forecast | Traffic-aware MPC |
| P2 | GNN rival forecast | Traffic-aware MPC |
| P3 (optional) | Learned rival behavior | RL or joint planning |

Use identical observation histories for forecast comparisons and identical scenario seeds for planning comparisons. Split by complete sessions or race weekends before creating overlapping windows. Hold out entire circuits for a separate generalization test. Fit scalers, model parameters and calibration only on designated training/validation data. Never optimize using future information unavailable at inference time. Report confidence intervals or across-seed variation where practical.

## 14. Development roadmap

| Phase | Deliverable | Completion criteria |
|---|---|---|
| 1 — Single-car dynamic racing line | Offline synthetic circuit, vehicle physics, global racing line, speed profile, local MPC, live dashboard | Complete the Phase 1 acceptance checklist; continuously replan from actual state and demonstrate autonomous laps and disturbance recovery |
| 2 — Real F1 circuits | Import permitted circuit geometry, normalize coordinates and verify boundaries | Generate and visualize feasible solo trajectories on multiple real circuits; document geometry uncertainty |
| 3 — Historical F1 telemetry and replay | FastF1/OpenF1 adapters, causal state estimation, recorded race replay | Replay a historical session and compare observed motion with solo recommendations without future leakage |
| 4 — Multi-car simulation | Two-car and multi-car environment, scripted rivals and collision checks | Demonstrate following, side-by-side traffic and blocked lanes in deterministic scenarios |
| 5 — Traffic-aware racing lines | Rival occupancy forecasts, overtaking/defense candidate generation, traffic MPC and all-car arrows | Demonstrate feasible conditional recommendations, conservative fallback and scenario benchmarks |
| 6 — ML forecasting | Independent baselines, temporal GNN and overtake event prediction | Held-out forecast evaluation and integration with traffic MPC; publish ablations |
| 7 — Advanced race conditions and evaluation | Grip, tire and aerodynamic approximations; robust full-field dashboard | Reproducible stress tests, performance measurements, documentation and demo; retain only justified complexity |
| 8 — Live F1 integration | Provider adapter, live dashboard and timestamped prospective predictions | Record an actual live session when access is available and evaluate predictions after outcomes arrive |
| Optional research extensions | RL, multimodal forecasting, joint planning, higher-fidelity physics | Adopt only when they improve measurable outcomes or answer a specific research question |

### Initial MVP scope (Phase 1 only)

One synthetic circuit, one car, deterministic vehicle dynamics, global racing-line optimization, speed profiling, real-time local MPC, autonomous laps, disturbance controls, and an animated dashboard with directional arrows. Deliver a working end-to-end application before expanding scope. Do not make data providers, machine learning, advanced RL, or a database stack prerequisites.

### Full-project acceptance checklist (later milestones)

- [ ] All Phase 1 acceptance criteria pass.
- [ ] Real circuit geometry supported with documented provenance and uncertainty.
- [ ] Historical replay with causal feature construction and timestamped forecasts.
- [ ] Multi-agent simulator and traffic-aware planner with documented fallback.
- [ ] Animated dashboard displaying distinct forecast and recommendation arrows for each active car.
- [ ] Baseline and temporal GNN models with held-out evaluation.
- [ ] Planner ablation and collision/overtake scenario benchmarks.
- [ ] Live-feed adapter with latency, staleness, and uncertainty handling.
- [ ] Reproducible setup, CI, model/data documentation and demo.
- [ ] Live race validation when access and a race session are available.

## 15. Testing and reliability

Unit test coordinate transforms, lap wraparound, vehicle dynamics, speed limits, timestamp alignment and collision geometry. Integration test replay-to-prediction-to-WebSocket behavior. Scenario test planner feasibility, close traffic, missing telemetry, low grip, and optimizer timeout. Add regression tests for leakage and deterministic scenario replay. Run small offline fixtures in CI without requiring a paid live feed or GPU. Keep longer training and performance benchmarks separate.

## 16. Risks and mitigation

| Risk | Mitigation |
|---|---|
| Public location data is delayed or too coarse for exact racing lines | Show uncertainty; use synthetic ground truth for fine lateral validation; separate observation from extrapolation |
| Unknown vehicle parameters and team strategies | Use documented approximations, fit only identifiable parameters, perform sensitivity analysis |
| Sim-to-real domain gap | Evaluate separately, randomize synthetic scenarios, validate on held-out real sessions |
| MPC fails or takes too long | Warm-start, cap iterations, use local neighbor sets, profile and return conservative fallback |
| Independent recommendations conflict | Check joint occupancy, label recommendations as conditional, explore coordinated planning |
| Data leakage through interpolation or adjacent windows | Causal feature construction, session-level split, explicit event/receipt timestamps |
| Rare overtakes and ambiguous labels | Defined labels, class imbalance handling, manual audit sample and calibration |
| Live API cost/access changes or offseason | Provider abstraction and simulation-first, replay-before-live design; live mode is not required for the offline demo |
| Scope creep | Complete the MVP and benchmark it before adding optional physics or RL features |

## 17. Portfolio deliverables

- Public repository with setup instructions and documented limitations.
- Interactive dashboard and short recorded demonstration of wheel-to-wheel scenarios.
- Reproducible training and evaluation scripts, configuration files and permitted sample data.
- Technical report with physics assumptions, model architecture, benchmark results and ablations.
- Historical race replay and live-session evaluation report if live access is obtained.
- Architecture diagram, model card, data provenance and automated tests.

### Potential resume bullets (templates; only use once demonstrated)

- Developed a physics-informed multi-agent racing intelligence platform combining constrained trajectory optimization and graph neural networks to forecast F1 vehicle motion and generate traffic-aware racing lines.
- Built a real-time telemetry ingestion and visualization pipeline with historical race replay, interactive simulation, uncertainty-aware trajectory overlays and streaming inference at **[measured latency]**.
- Benchmarked learned and physics-based trajectory models across held-out race sessions, achieving **[measured improvement]** in forecast accuracy and **[measured result]** in controlled racing simulations.

## 18. Definition of success

The first milestone succeeds when a user can open the offline application, watch one car continuously complete laps, and see the recommended trajectory and arrows update from its current state, including after feasible disturbances.

The full ApexAI project is successful when a user can open the application, load a simulated or historical race, observe every active car and its continuously updated trajectory arrows, and see the planner adapt to surrounding traffic rather than blindly follow the solo racing line. The project must demonstrate measurable results against simpler baselines, explain uncertainty, and support reproducible testing. A live F1 session is the final integration milestone, not a prerequisite for a useful and technically credible project.

---

**Suggested repository:** `apex-ai`  
**GitHub description:** Physics-informed multi-agent F1 racing line optimization, trajectory forecasting, and real-time race simulation using optimal control and graph neural networks.
