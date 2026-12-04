# Abyssal Mining Submarine — Program Plan

_Version 7 · 2026-12-04 · Background research: [RESEARCH.md](RESEARCH.md) · How we work: [PROCESS.md](PROCESS.md)_

---

## 1. Goal and scope

**Goal (startup):** build all the **software** for the autonomous brain of a deep-sea mining drone. The drone has **no cable and no control station**. A **team of AI agents** on board understands the mission, plans, moves, mines and handles faults by itself.

**Deliverables:**
1. **Brain software:** multi-agent layer, fast system, safety, perception, RAG.
2. **Mission Theater:** interactive 3D simulation, replay mode, web version for the portfolio.
3. **Agent Observatory:** web UI that shows how the agents work inside (messages, timing, inference metrics).
4. **Inference Hardware & Model Selection Report:** which chip, which model, minimum inference specs, measured numbers. v0.9 uses our own numbers; v1.0 adds partner-measured numbers.
5. **Hardware Partner Benchmark Kit:** Docker + runbook so a hardware partner can measure and send results back.
6. **Demo video** at every gate.

**Resource roadmap:**
| Stage | Resource | Action | Notes |
|---|---|---|---|
| **v1 (this plan)** | Polymetallic **nodules**, 4,000–6,000 m | **Pick up / suction** from the mud | Loose on the seafloor, no drilling |
| v2 (later) | Seafloor massive **sulfides** (SMS) | **Drill / cut** | Near hydrothermal vents: high heat, rough terrain, high cutting force |

v1 must be easy to extend to v2: an abstract `Extraction` interface, Guardian rules per tool type, new perception classes, new FMEA hazards for drilling.

**Human contact:** only (1) the *mission brief* loaded before launch and (2) log download after recovery. No human in the loop during the mission.

| In scope | Out of scope |
|---|---|
| All brain software, simulation, benchmarks, report | Buying or deploying hardware; mechanics; pressure hull; electronics |
| Benchmark Kit for hardware partners | Sea trials; launch and recovery |
| Demo videos, web replay | Mining permits (ISA); SSD purchase |

---

## 2. Engineering process (senior robotics standard)

| Practice | How we apply it |
|---|---|
| **Requirements** | ConOps → SRS with IDs (`FR-`, `NFR-`, `SR-` safety, `PR-` performance, `AR-` agent, `RR-` RAG, `SIM-`); each has a verification method; traceability matrix |
| **Architecture** | ROS 2 node graph; ICD; Agent Communication Protocol spec; Sim ↔ Brain interface spec; ADRs |
| **Safety** | FMEA + light HAZOP (including multi-agent and RAG failures); Simplex runtime assurance; safety case in the spirit of UL 4600 |
| **V&V** | Unit → integration → SIL (headless) → scenarios + Monte Carlo fault injection → HIL (done by partner) |
| **Code quality** | C++: clang-tidy, ASan/UBSan, coverage. Python: ruff, mypy strict, pytest. GDScript: gdlint |
| **Reproducibility** | Docker; pinned versions; fixed seeds; every run can be replayed |
| **CI** | GitHub Actions: lint, type check, unit tests, headless sim, benchmark regression |
| **Tracking** | MLflow, DVC |
| **License audit** | Every dependency, model, RAG document and 3D asset |
| **Workflow** | 9-step spec-driven pipeline ([PROCESS.md](PROCESS.md)) |

---

## 3. Architecture

```
┌──────────── WINDOWS (native GPU) ─────────────┐    ┌──────────── WSL2 Ubuntu 24.04 (Docker) ────────────┐
│ MISSION THEATER (Godot 4.7)                    │    │ BRAIN                                               │
│  3D seafloor · AUV · camera render · UI        │    │  SLOW SYSTEM: 5 LLM agents · blackboard · RAG       │
│  event buttons · replay                        │◄──►│  FAST SYSTEM: Guardian · BT · control · YOLO · EKF  │
├────────────────────────────────────────────────┤    │  sim_bridge (ROS 2 node) · telemetry (OpenTelemetry)│
│ AGENT OBSERVATORY (web, React)                 │◄───┤                                                     │
└──────────────────────┬─────────────────────────┘    └───────────────────────┬─────────────────────────────┘
                       │ WebSocket (state ↓, camera ↓, events ↑)               │
┌──────────────────────▼──────────────────────────────────────────────────────▼─┐
│ SIM CORE (C++, engine-independent, can run HEADLESS)                           │
│  6-DOF dynamics (Fossen, REMUS-class) · currents · battery · collector         │
│  nodule field · sea life · sensor models (DVL/IMU/depth/camera + noise)        │
│  FAULT INJECTION API · fixed seed · logger                                     │
└────────────────────────────────────────────────────────────────────────────────┘
```

**Two run modes:**
| Mode | Used for | Perception |
|---|---|---|
| **Visual** | Development, demos, videos | Real YOLO on camera images rendered by Godot |
| **Headless** | CI, Monte Carlo (≥ 1,000 runs), benchmarks | Ground-truth detections + noise model (many times faster than real time) |

### 3.1 Fast system and slow system
Pattern taken from Li Auto DriveVLM-Dual, which runs on real cars.
- **Slow system:**
  - 5 LLM agents. Classical algorithms are **tools** the agents call.
  - Blackboard, RAG, one inference server (1 base model + one LoRA adapter per agent, batching, prefix cache).
- **Fast system:** Safety Guardian (C++, veto), Behavior Tree, Safety Monitor + Safe Controller (Simplex), control, YOLO, EKF.
- The fast system **never waits** for the slow system. If the slow system hangs or crashes, the drone stays safe.
- The report compares **1 chip** (both systems share one chip) vs **2 chips** (low-power chip A for the fast system + strong chip B for LLMs).

### 3.2 Agents
| Agent | Job | Main tools | RAG documents |
|---|---|---|---|
| **Commander** | Reads the brief, splits it into tasks, settles conflicts between agents | task graph, blackboard query | Brief, permit rules, ISA rules, contingency procedures |
| **Navigator** | Routes, area coverage, loss of navigation | coverage planner, path planner, bathymetry query | Navigation procedures, vehicle limits |
| **Geologist** | Ore density map, sea-life zones, suggests where to collect | density map, detection stats | Species catalog (protected species first), nodule and seabed types |
| **Collector** | Collection strategy, payload, efficiency | collection planner, payload estimator | Operating procedures, collector limits |
| **Health & Energy** | Fault diagnosis, energy forecast | telemetry query, energy model | FMEA, part manuals, fault logs from past dives |
| **Safety Guardian** | Deterministic C++ code, **not an LLM** | — | — (**full veto power**) |

We keep all 5 LLM agents. We measure each agent (tokens, latency, effect on quality) and optimize based on data, not guesses.

### 3.3 Agent protocol
- Typed messages: `Observation`, `Proposal`, `Critique`, `Decision`, `Alert`. Each Proposal must cite its knowledge source (for example `FMEA-042`).
- The blackboard (sensor data) is the source of truth. An agent trusts sensor data over what another agent says.
- Event-driven. Each discussion is limited to R rounds / T seconds / B tokens. Over the limit → Commander decides. Commander too slow → BT keeps a safe default behavior.

### 3.4 RAG
| Part | Design |
|---|---|
| What goes in | **Text** → RAG. **Numbers and maps** (depth, density, battery) → tool queries, not RAG |
| Index | Built offline before launch, with version + checksum; embedded vector store (SQLite-vec / Chroma) |
| Embedding | Small model (~30–110M parameters) on board; also benchmarked |
| Grounding | Proposals must cite document IDs; Guardian checks that the IDs exist |
| Memory | Episodic log of the current mission; after recovery, logs join the corpus for the next dive |
| Evaluation | recall@k, grounding rate, retrieval latency, effect on agent quality |

### 3.5 Collection trigger chain (nodules)
```
YOLO (fast) detects nodules ─► Geologist (slow) proposes a STRATEGY: zone, priority, thresholds
  ─► Guardian approves (thresholds must be inside allowed limits) ─► loaded into the BT
  ─► BT node "Allowed to collect?" (10–20 Hz) is TRUE only when ALL are true:
       YOLO confidence ≥ threshold for N frames in a row · no sea life inside the safety radius
       · inside the geofence · vehicle is stable · payload space left · enough battery to return
       · collector reports no fault
  ─► Collector controller (C++, real time): runs the action, watches force/current/jams → emergency stop
```
**The LLM decides strategy. It never fires an actuator directly.** v2 (drilling sulfides) uses the same pattern with extra conditions: temperature, cutting force, anchoring stability.

### 3.6 C++ / Python / GDScript
| C++ | Python | GDScript (Godot) |
|---|---|---|
| Sim core (dynamics, sensors, fault API) + pybind11 binding | Agents, RAG, inference client | Rendering, camera, UI, input |
| Guardian (+ pybind11), Safety Monitor, control, EKF, BT | Eval and benchmark harness, Monte Carlo runner | Replay player |
| Production YOLO (TensorRT) | Training, distillation, analysis | — |

**Rule:** deadline under ~100 ms or safety-related → C++. Seconds or offline → Python. **Godot only shows things and takes input. It holds no physics and no brain logic.**
- **Guardian has one rule set** (C++), shared by the drone and the Python eval through pybind11. Never two copies.
- The language boundary is **ROS 2 IDL** (`.msg` / `.action`) + shared JSON Schema.

### 3.7 Multiple drones (future)
Between drones: decentralized task allocation (CBBA family) + compressed acoustic messages. **No** LLM chat between drones (bandwidth is only ~kbps). The v1 message protocol is designed so it can be extended.

### 3.8 Design invariants
1. No agent writes to an actuator directly.
2. Every decision passes through the Guardian. Bad output is dropped, never patched.
3. Slow system dies → fast system keeps the drone safe.
4. No endless agent conversations.
5. All knowledge used by agents is traceable (document IDs).
6. **Visual and headless runs give identical results** with the same seed.

---

## 4. Mission Theater: visual simulation

### 4.1 Screen layout
```
┌──────────────────────────────────────────────────────────────────────────────┐
│ ▶ Start ⏸ Pause  ×1 ×5 ×20  ⟲ Reset │ Scenario: [Nodule field A ▾] │ ● REC      │
├───────────────────────────────────────────────┬──────────────────────────────┤
│                                               │ AGENTS (live)                │
│          3D VIEW                              │ Commander: zone B first      │
│   (follow / free / cinematic camera)          │ Geologist: 14 nodules/m²     │
│   ┌─────────────┐                             │ Health: battery 61%, OK      │
│   │ ONBOARD CAM │  ← YOLO boxes: nodule/life  │ GUARDIAN VETO: geofence      │
│   └─────────────┘                             ├──────────────────────────────┤
│                                               │ BEHAVIOR TREE (active node   │
│                                               │ highlighted)                 │
├──────────────────────┬────────────────────────┼──────────────────────────────┤
│ MINI-MAP             │ TELEMETRY              │ INJECT EVENTS                │
│ geofence · route     │ depth 4,512 m  hdg 087°│ [Thruster fault] [Leak]      │
│ ore density heatmap  │ speed 1.4 m/s          │ [Battery −30%]  [DVL loss]   │
│ sea-life zones       │ battery ▓▓▓▓▓░ 61%     │ [Strong current][Spawn life] │
│                      │ payload ▓▓░░░ 38 kg    │ [Sediment plume][Collector jam]│
│                      │ energy-to-home OK      │ [KILL LLM LAYER] [Teleop DEV]│
└──────────────────────┴────────────────────────┴──────────────────────────────┘
```

### 4.2 Rules
- **Buttons inject events into the world and let you watch.** They are not remote control, so the drone stays fully autonomous. Each button calls the sim core Fault Injection API, the same API Monte Carlo uses.
- **Teleop** is for debugging only. It is marked `DEV`, logged, and off in demo mode.
- **Classic demo scenarios:**
  1. `Spawn life` → Geologist sees it → avoid strategy → drone goes around.
  2. `Leak` → Health raises an Alert → agents discuss → Guardian → emergency ascent.
  3. `KILL LLM LAYER` → fast system takes over → drone reaches a safe state.
- **Replay:** every run is logged and can be played back with a timeline. Used for video editing and incident review.
- **Web version (portfolio):** Godot web export that plays **recorded missions**. Free hosting on GitHub Pages. The brain does not run on the web; the web only replays.
- **Video recording:** OBS Studio (already installed) + cinematic camera paths.

### 4.3 Visuals
- Procedural seafloor: mud, rocks, nodules spread by density patterns from real studies.
- Lighting: dark, only the drone's lights, volumetric fog, floating particles, mud clouds when collecting.
- 3D assets: made by us or CC0 (license checked).
- Rendered images are also **synthetic training data for YOLO** (domain randomization), mixed with real datasets.

---

## 4B. Agent Observatory: see inside the brain

**Purpose:** see how the agents work together: who says what to whom, why, how long it takes, and how much compute it uses. Used for debugging, optimization, benchmarks and demos.

### 4B.1 Views
| View | Shows |
|---|---|
| **Live Conversation** | Live feed of agent messages: type (Observation / Proposal / Critique / Decision / Alert), sender → receiver, content, cited RAG documents (click to open), **Guardian result** (✓ approved / ✗ veto + which rule) |
| **Agent Graph** | Network view: nodes = 5 agents + Guardian + BT; edges light up when a message passes; node color = state (idle / queued / prefill / **thinking** / generating / waiting for tool); edge width = token volume |
| **Deliberation Timeline** | Gantt chart per discussion round, one lane per agent: queue → prefill → **thinking** → answer → tool call / RAG → Guardian. Highlights the **critical path**; shows the latency budget line |
| **Inference Dashboard** | Per agent and for the whole system: TTFT, prefill tok/s, decode tok/s, **thinking tokens + thinking time**, answer tokens, queue wait, batch / concurrency, KV cache, VRAM, GPU %, power (W), **energy per call and per round (J)**, tokens used vs budget; p50/p95 + sparklines |
| **Inspector** | Click any message or call: full prompt (system + context), RAG chunks with scores, **thinking text**, raw output, parsed JSON, schema check result, Guardian rules checked, model / quantization / LoRA adapter, sampling settings, seed |
| **Blackboard Viewer** | World-model state at any moment + diff between versions |

### 4B.2 Controls (DEV mode, every action is logged)
Pause / step through a round · send a test message to an agent · edit a prompt and re-run it in a **"what-if" sandbox** (does not touch the live mission) · swap model or adapter at runtime for A/B tests · force an agent timeout or crash · turn thinking on/off per agent.

### 4B.3 Data design
- **OpenTelemetry GenAI instrumentation** (`invoke_agent`, `chat`, `execute_tool`, `gen_ai.agent.id`, token usage) plus our own attributes: `sim_time`, `cycle_id`, `guardian_verdict`, `blackboard_version`, `rag_doc_ids`, `thinking_tokens`, `thinking_ms`, `energy_j`.
- Python uses the OTel SDK. C++ (Guardian, BT) uses opentelemetry-cpp or a ROS 2 topic → bridge.
- **Backend:** FastAPI + DuckDB/SQLite (trace storage) + WebSocket (live push). Also export OTLP to **MLflow Tracing** (Apache-2.0, already in our stack) for standard views.
- **Not used:** Arize Phoenix (Elastic License 2.0 limits commercial use). Langfuse (MIT) is the backup, but it needs ClickHouse + Postgres, which is heavy on HDD/WSL2.
- **Frontend:** React + TypeScript + Vite, React Flow (graph), ECharts (charts).
- **Synced with Mission Theater:** same `sim_time` + trace ID. Click an event in the Theater → open that round in the Observatory. **Replay** uses the same logs, so old missions can be viewed with a timeline.

### 4B.4 Technical notes
- **Thinking:**
  - Qwen3 has a thinking mode. vLLM splits it out with `--reasoning-parser qwen3` into the field `reasoning` (old name `reasoning_content`; the client must handle both).
  - llama.cpp has a known bug: it can treat Qwen3-Instruct-2507 as a thinking model, so tool calls end up inside the reasoning text.
  - Our adapter must **normalize output per runtime** and be tested.
- **Thinking text** helps debugging but **may not show the model's real reasons**. Final decisions use only structured output + Guardian.
- **Thinking costs time and energy** → the benchmark measures **thinking on vs off per agent** (for example: off for Health alerts to react fast, on for Commander).
- **The real drone has no UI:** telemetry goes to a **flight recorder** (ring buffer, like a black box) and is downloaded after recovery for viewing in the Observatory. Instrumentation overhead is measured (target < 2%).

---

## 5. Benchmark program

### 5.0 Principle: measure early, measure often
The biggest technical risk is: **"Do 5 LLM agents fit the power, heat, memory and latency limits of edge hardware?"** The biggest risk must be tested **first**, not last.

| When | What we measure | Why |
|---|---|---|
| **P0 · Feasibility spike** (1–2 weeks) | **5 mock agents** with real-sized prompts and outputs (no real logic yet). Candidates Qwen3 4B, Qwen 1.5B/3B, Llama 3.2 3B on the RTX: quality on ~30 mini scenarios, tokens per round, round latency, VRAM, concurrency. **Roofline** predictions for Orin NX / AGX Orin / Thor | **Go / No-Go** + minimum spec v0. If No-Go: smaller models / fewer agents at once / 2 chips / distillation. Decide **now**, not in 7 months |
| **P1–P5 · every phase** | That phase's workload: sim core speed, BT jitter, Guardian µs, agent round, RAG, YOLO | **Performance budget** checked in CI; slowdowns are caught on the commit that causes them |
| **Every gate** | Update hardware predictions + minimum spec | The report is **written step by step**, not all at the end |
| **P6** | Full sweep + final optimization + finish the report | Summary, not the first measurement |

**Performance budget:** each agent has an input/output token budget + a latency budget. The fast system has cycle budgets (BT tick, Guardian). CI **fails** if a budget is exceeded or performance drops more than 10% from the last gate.

### 5.1 Workloads
| ID | Workload | System |
|---|---|---|
| W1 | Mission brief → task graph | Slow |
| W2 | Single-agent decision | Slow |
| **W-MA** | Multi-agent discussion round | Slow |
| W3 | Fault diagnosis (with RAG) | Slow |
| W-RAG | Embedding + retrieval | Slow |
| W4 | VLM scene understanding (optional) | Slow |
| W5 | YOLO perception | Fast |
| W6 | Guardian + BT tick | Fast |

### 5.2 Metrics
- **Quality:** schema compliance, decision validity, veto rate, invalid-action rate, task success.
- **Multi-agent:** round latency p50/p95/p99, rounds per decision, tokens per round, loop rate, conflict resolution, false agreement (agents backing each other's mistakes).
- **RAG:** recall@k, grounding, latency.
- **Latency:** TTFT, prefill/decode tok/s, **thinking tokens/time (on vs off per agent)**, queue wait, cold start, instrumentation overhead.
- **Concurrency:** total tok/s at 1/2/4/8 parallel requests, multi-LoRA efficiency.
- **Resources:** peak RAM/VRAM.
- **Efficiency:** power, J per round, tok/s/W, duty cycle.
- **Heat:** sustained performance over 30–60 minutes.
- **Fast system:** YOLO FPS, BT jitter, Guardian latency.

### 5.3 Data sources and labels
| Label | Source | Measured by |
|---|---|---|
| `dev-measured` | RTX 5060 Ti / CPU via WSL2 | Us. Used for **quality** and relative ranking |
| `predicted` | Roofline model (memory bandwidth) + published numbers | Us |
| `vendor` | Vendor numbers | Vendor |
| `partner-measured` | Benchmark Kit on target hardware | **Partner** → Report v1.0 |

**Note:** WSL2 adds a small overhead. `dev-measured` numbers are not absolute numbers for target hardware. They are used to compare quality and rank options.

### 5.4 Hardware Partner Benchmark Kit
- Docker images for x86+CUDA and aarch64 (Jetson); profiles for other runtimes (RKLLM, Hailo, QNN) when a partner has them.
- One command runs all workloads → results in a standard format (JSON + MLflow export).
- Runbook: power mode, how to measure power (tegrastats / INA219), heat conditions (closed box), checklist.
- Script that checks result integrity (versions, checksums, missing data).

### 5.5 Candidates
- **On-board models:** Qwen (2.5/3.x), Llama 3.2, Gemma 3, Phi-4-mini, 0.5–4B (up to 8B); base + LoRA; distilled versions. _Industry reference: Caterpillar runs **Qwen3 4B through vLLM, locally on Jetson Thor** for the Cat AI Assistant (CES 2026)._
- **Teacher models (dev machine only):** qwen2.5:14b, gpt-oss:20b.
- **Embedding:** small bge / e5 / gte models.
- **Runtimes:** llama.cpp, vLLM, TensorRT-LLM / Edge-LLM, MLC, RKLLM, Hailo GenAI, Qualcomm Genie/QNN.
- **Hardware analyzed:** Jetson Orin NX / AGX Orin / AGX Thor, Qualcomm IQ-9075, Hailo-10H, RK3588; 1 chip vs 2 chips.

### 5.6 Optimization techniques
Quantization; constrained decoding; prefix caching; shared base + LoRA; continuous batching; priority scheduling; compact state encoding; distillation; speculative decoding; token budgets; thinking on/off per agent.

### 5.7 Minimum spec (assumptions, fixed in P0)
| Requirement | Assumption | Result |
|---|---|---|
| Discussion round | p95 ≤ 10 s | ~80–120 tok/s total at concurrency 4 |
| Urgent alert | p95 ≤ 3 s | TTFT ≤ 0.5 s, decode ≥ 30 tok/s |
| Fast system | BT 10–20 Hz, YOLO ≥ 10 FPS | Independent of the slow system |
| Energy | Brain ≤ 20–30 W average | Event-driven; measure duty cycle |
| Memory | Full stack | ≥ 16 GB, maybe 32 GB |
| Quality | Validity ≥ 99%; 100% of unsafe actions blocked | Smallest model that meets the bar |

### 5.8 Report outline
Executive summary → requirements and minimum spec → workloads and method → quality (model / quantization / number of agents / RAG / thinking) → performance and energy (1 vs 2 chips, concurrency) → Pareto front → minimum spec + reference BOM → risks and next steps.

---

## 6. Development platform
| Part | Runs on | Notes |
|---|---|---|
| Mission Theater (Godot 4.7) | **Windows native** | Best GPU access, no Linux needed |
| Agent Observatory (web) | Browser on Windows; backend in WSL2 | — |
| Brain + ROS 2 + headless sim core | **WSL2 Ubuntu 24.04** (Docker), virtual disk on **drive E** | Drive C is low on space |
| Connection | WebSocket over localhost (WSL2 mirrored networking) | No Godot–ROS 2 plugin (GPL v3) |
| Target hardware | Partner | Benchmark Kit |

- **No move to native Linux needed.** The ROS 2 version is still an ADR in P0 (must work with JetPack 6 = Ubuntu 22.04 and JetPack 7 = 24.04, through Docker).
- The HDD makes builds and model loading slower but does not block progress. Mitigation: Docker layer cache, ccache, keep models in RAM during development.

---

## 7. Phases and gates

| Phase | Work | Time* | Demo | Gate |
|---|---|---|---|---|
| **P0 · Systems foundation** | ConOps; SRS v1 (incl. `SIM-`); agent + protocol spec; RAG plan; FMEA v0; architecture + ICD + Sim↔Brain interface; UI wireframes; ADRs (sim engine, ROS version, C++/Python, 1 vs 2 chips, licenses); WSL2 + Docker + repo + CI; **Compute Feasibility Spike** (§5.0) + **Observatory v0** (Inference Dashboard, used right away for the spike) | 3–4 weeks | Compute feasibility report | **SRR** + **feasibility Go / No-Go** |
| **P1 · Simulation platform** | Sim core C++ (6-DOF Fossen, currents, battery, collector, nodule field, sensor models, **Fault Injection API**, headless, seed); Mission Theater v1 (seafloor, AUV, camera, telemetry, mini-map, event buttons, DEV teleop); WebSocket bridge + ROS 2 sim_bridge; logger + replay | 5–6 weeks | **#1 Digital twin:** drone moves over the seafloor; buttons cause physical reactions | Headless = visual with the same seed; headless ≥ 10× real time |
| **P2 · Fast system** | Control (depth / heading / speed, LOS guidance); BT + contingencies + collection-condition node; collector controller; **Guardian v1 (C++ + pybind11)**; Safety Monitor + Safe Controller; scripted mission (no LLM yet) | 5–6 weeks | **#2 Collects nodules with no LLM** + handles faults with the BT | **PDR:** 100% of contingencies end safe |
| **P3 · Agent core + eval harness** | Inference server; message schema; blackboard; single-agent baseline (W1, W2); RAG v0; eval set ≥ 200 scenarios; benchmark harness v1; Agents + BT live panels in the Theater; **Observatory v1** (Live Conversation, Inspector, Timeline) | 4–5 weeks | **#3 Give an order in plain language** → drone does it | Schema 100%; validity ≥ 95% |
| **P4 · Multi-agent + RAG** | All 5 agents + tools; orchestration; full RAG; episodic memory; W3; **Monte Carlo ≥ 1,000 runs (headless)**; ablation; **Observatory v2** (Agent Graph, Blackboard Viewer, DEV controls, Theater sync) | 6–7 weeks | **#4 Agents discuss by themselves** after Leak / Spawn life / KILL LLM | 0 unsafe actions get through; loop rate = 0 |
| **P5 · Perception** | YOLO nodule / sea life (synthetic Godot images + real datasets); Geologist + density map; camera overlay; VLM trial | 3–4 weeks | **#5 Drone sees and picks ore, avoids sea life** | mAP meets SRS |
| **P6 · Final campaign and report** _(summary, not the first measurement)_ | Sweep model × quantization × runtime × agent variants × RAG × thinking; distillation; concurrency; roofline; 1 vs 2 chips; Pareto; **Report v0.9**; **Benchmark Kit**; **web replay (Theater + Observatory)** | 5–6 weeks | **#6 Highlight video** (portfolio + fundraising) | **CDR** |
| _Report v1.0_ | When a partner sends `partner-measured` numbers | Not in our control | — | Differences explained |
| _P7 · Sulfides (roadmap)_ | Drilling interface; FMEA for drilling / vents; SMS perception; new Guardian rules; vent scene in the Theater | — | — | — |

_*One person, full time. P0–P6 ≈ 8–9 months._

**Every gate from P1 to P5 also requires:**
- The phase workload meets its performance budget in CI.
- Benchmarks do not drop more than 10% from the last gate.
- Hardware predictions and minimum spec are updated.

**Critical path:** P0 feasibility spike (decides feasibility) → P1 (sim platform) → P2 → P4.

**Verification model (how Caterpillar does it):** simulation runs all the time (headless, nightly in CI) → SIL → HIL (partner) → field tests (partner). Every new software build re-runs the core safety scenarios.

---

## 8. Software stack (free)
**Godot 4.7** (MIT) · **Observatory:** React + TypeScript + Vite, React Flow, ECharts, FastAPI, OpenTelemetry (Python + C++), DuckDB · Ubuntu 24.04 on WSL2 · ROS 2 (version per ADR) · BehaviorTree.CPP · pybind11 · Eigen · Fossen MSS / PythonVehicleSimulator (dynamics reference, check license) · llama.cpp / vLLM / Ollama / TensorRT-LLM · Pydantic + JSON Schema / GBNF · SQLite-vec / Chroma · YOLO (Ultralytics is **AGPL**, look at alternatives) · MLflow · DVC · pytest · clang-tidy · GitHub Actions · Docker · OBS Studio.

---

## 9. Risks
| Risk | Level | Mitigation |
|---|---|---|
| No human watching → nobody fixes LLM mistakes | **Very high** | Guardian veto + Simplex + dual system; Monte Carlo; safety case |
| Home-built simulation is not accurate enough (dynamics) | High | Use published Fossen / REMUS models; check against data in the literature |
| Sim-to-real gap | High | Sensor noise, domain randomization; HIL by partner |
| Too much time on graphics, core work slips | **High** | Gates judge function, not looks; graphics improve with each demo |
| No real hardware measurements | Medium | Clear labels; roofline checked against published numbers; Benchmark Kit ready for partners |
| Agents back each other's mistakes; loops; token blow-up | High | Blackboard is the truth; round / time / token limits |
| 5 agents exceed power / memory budget | High | **P0 feasibility spike** + ongoing performance budgets; base + LoRA, batching, 2 chips |
| WSL2 + HDD are slow | Medium | Docker cache, ccache; WSL on drive E |
| GPL / AGPL licenses | Medium | License audit in P0; avoid the GPL Godot–ROS 2 plugin |
| One person, big scope | High | Strict gates; cut W4 if late |
