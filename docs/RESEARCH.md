# Research Notes

_Updated 2026-12-04. Numbers from vendors are marked "vendor". Independent numbers are marked "independent". All numbers must be measured again in our own benchmark program._

---

## 1. Deep-sea mining industry
| System | Vehicle type | Control | AI |
|---|---|---|---|
| TMC + Allseas (Hidden Gem) | Tracked crawler, **cabled**: 5,000 m umbilical + 4,300 m riser | Driven from the ship, manual / auto modes | Control and positioning. Commercial target Q4 2027 |
| Impossible Metals (Eureka) | **Untethered autonomous robot**, hovers above the seafloor | Autonomous | Vision AI picks nodules and avoids sea life. Collected nodules at >4,000 m (Nov 2026) |
| MOBY Robotics, Pliant / MIT C-Ray | Swarms of small robots | Autonomous, cooperative | Detection + sea-life avoidance |

→ No commercial system uses an LLM yet. This project targets **untethered drones with an LLM brain**, competing most directly with Impossible Metals.

## 2. LLMs in underwater vehicles (research)
| Work | What the LLM does | Takeaway |
|---|---|---|
| OceanChat (2023), OceanPlan (2024) | Plain-language order → mission plan + replanning | GPT-4, simulation only (HoloOcean) |
| Word2Wave (ICRA 2025) | Order → waypoints | A very small model (T5-Small) is enough for command translation |
| KG + RAG + Behavior Tree (2025) | LLM writes behavior trees | Without a knowledge graph, hallucinations go up |
| UROSA – Heriot-Watt (2025–26) | Multiple LLM agents inside ROS 2 | Safety parser + layered design; open code |
| Cognitive architecture (AUV Symposium 2026) | Ontology + several LLMs | GPT-OSS best at planning; Qwen2.5 best at mission-type detection |
| LASSA (2026) | Fault recovery with no communication | A physics solver checks LLM output; hallucination is the main blocker |
| DREAM (2025) | VLM guides exploration | Runs on a real robot |

**Common pattern:** LLM (deliberative) → behavior tree (executive) → control / perception (reactive), always with a deterministic check in between.

## 3. Physical limits
### 3.1 Communication
- Acoustic: up to ~10 kbps at ~1 km (often less in practice), high latency, packet loss.
- Optical: ~100 Mbps at ≤ 100 m, needs clear water. Radio: useless beyond ~1 m.
- → An untethered drone must **decide by itself** when there is no link.

### 3.2 Energy (AUV)
- Typical hotel load 30–80 W (computer, sonar, lights). Navigation sensors (INS / DVL / USBL) 10–50 W.
- Example: 1,500 Wh pack → ~9.7 h of propulsion only; add 30–80 W hotel load → ~7–8 h.
- → Every extra 10 W for the brain ≈ 80 Wh over 8 h ≈ **5% of mission energy**. Energy per decision (J) is a required metric.
- Sealed pressure hull → **passive cooling only**, risk of throttling → we must measure **sustained** performance, not just peak.

### 3.3 Edge inference hardware (published numbers)
| Hardware | Power | Model | Decode tok/s | Source |
|---|---|---|---|---|
| Jetson Orin NX 16GB | ~10–25 W (more in Super Mode) | Llama 3.2 3B INT4 | 40.4 → 45.8 (Super) | NVIDIA, MLC |
| | | Llama 3.1 8B INT4 | 20.5 → 22.8 | NVIDIA, MLC |
| Jetson AGX Thor | ~40–130 W | Llama 3.1 8B (concurrency 1) | 41.3 | NVIDIA |
| | | Qwen3-30B-A3B | 61 (vendor) / ~53 (forum) | NVIDIA / forum |
| Jetson AGX Orin 64GB | 15–60 W | Qwen3-30B-A3B-AWQ | ~41.5 | forum |
| Hailo-10H (M.2) | ~2–2.5 W | Qwen2-1.5B | 9.45 (vendor) | Hailo |
| | ~1.87 W (whole RPi5 system) | Qwen2.5-1.5B 4-bit | 6.9 (independent) | arXiv 2603.23640 |
| Rockchip RK3588 (6 TOPS NPU) | low (no measured number) | DeepSeek-R1-Distill-Qwen-1.5B | ~15 | Radxa |
| | | Phi-3 3.8B | ~6.5 | Radxa |
| Qualcomm IQ-9075 (100 TOPS) | no measured number | Llama 2 7B | 22 (vendor) | Qualcomm |

**Technical notes:**
- LLM decoding is limited by **memory bandwidth**: tok/s ≈ effective bandwidth / bytes of weights per token. Example: Orin NX has 102 GB/s; a 3B INT4 model ≈ 2 GB → ceiling ~50 tok/s; measured 40–46 → matches. We use this model to **predict** speed on hardware we do not have.
- Vendor numbers are often 30–40% better than independent measurements (Hailo: 9.45 vs 6.9).
- Most boards lack independent power measurements → this gap is where our report adds value.

### 3.4 Simulation
- HoloOcean 2.0: Unreal-based, ROS 2 bridge, used in HIL studies. Custom scenes need the Unreal Editor (very large; slow on HDD). Windows builds may lag behind.
- Stonefish: high fidelity, unclear ROS 2 support, **GPL license** (a concern for a startup). DAVE: no longer maintained.
- Godot: no ready-made underwater simulator; a Godot–ROS 2 plugin exists but is GPL v3. We build our own sim core and use Godot only for display.
- Dynamics reference: Fossen's PythonVehicleSimulator / MSS includes a REMUS 100 6-DOF model (check license).

### 3.5 Vision
- YOLO / Faster R-CNN for nodules: YOLOv7-PMN (2025), YOLOv5 on hyperspectral data (Peru Basin), Loureiro et al. 2025 (detection + segmentation). BM-YOLO for seafloor life (mAP50 82.4% on DUO). Need to check which datasets are public.

### 3.6 How the industry works: Caterpillar
- **3-layer verification (autonomous haulage):**
  1. A virtual mine runs 24/7 with ~120 autonomous trucks + 30 manned trucks + >100 support vehicles. **90–95% of features are tested in simulation** before field use.
  2. HIL / SIL, then scaled-down vehicles (instrumented SUVs).
  3. Tucson proving ground: new software arrives **daily / weekly**, and every build re-tests core and safety features.
- Partnership with Applied Intuition (2022) for virtual testing.
- **CES 2026 (Caterpillar + NVIDIA):** the Cat AI Assistant runs **Qwen3 4B through vLLM, locally, with no cloud**, on Jetson Thor (demo on a Cat 306 excavator); speech via NVIDIA Riva. Thor-based autonomy is described as future work, not a product yet.
- **Lessons for us:** a 4B model running locally is the industry's choice; continuous simulation is the backbone of verification.
- **Warning from a 2026 study:** a 32 GB Jetson Orin **could not fit** the full model stack for a mobile manipulation task → check memory feasibility early.

### 3.7 Multi-agent in autonomous vehicles
- **Self-driving cars:** no production car uses several LLM agents talking inside one vehicle.
  - Tesla FSD v12 replaced ~300k lines of C++ with one end-to-end network.
  - Waymo EMMA (research) uses one Gemini model for many tasks through task prompts.
  - Li Auto DriveVLM-Dual (deployed) uses a fast system + a slow VLM on separate Orin-X chips, running asynchronously (~410 ms per VLM call).
- In the self-driving literature, "multi-agent" means multiple vehicles, vehicle–infrastructure, or vehicle–human.
- **Mining trucks (Komatsu FrontRunner, 900+ trucks):** each truck drives itself; a central controller assigns routes; one person supervises a shift. Multi-agent = fleet level, all algorithms, no LLM.
- **Multi-AUV:** decentralized task allocation (CBBA, firefly-inspired), or cluster leaders. Messages are short and typed because acoustic links are slow.
- **Many LLM agents inside one robot:** research only (UROSA). Our design is new → it must be proven with ablation.

### 3.8 Observability tools
- OpenTelemetry GenAI semantic conventions define agent spans (`invoke_agent`, `execute_tool`, `gen_ai.agent.id`). Still in "Development" status.
- Langfuse: MIT core, self-hosted, needs ClickHouse. Arize Phoenix: Elastic License 2.0 (not open source, limits hosted use). MLflow: Apache-2.0, accepts OTLP traces.
- Qwen3 thinking in vLLM: `--reasoning-parser qwen3`, field `reasoning` (renamed from `reasoning_content`). llama.cpp bug: may treat Qwen3-Instruct-2507 as a thinking model.

---

## 4. Sources
**LLM + AUV:** [OceanChat](https://arxiv.org/pdf/2309.16052) · [OceanPlan](https://arxiv.org/html/2403.15369v1) · [Word2Wave](https://arxiv.org/html/2409.18405v2) · [DREAM](https://arxiv.org/html/2509.13666v2) · [LASSA](https://arxiv.org/html/2605.09494) · [KG+BT](https://arxiv.org/html/2507.20370v1) · [UROSA](https://arxiv.org/html/2507.23735v2) · [LLM+RL shared autonomy](https://arxiv.org/html/2509.05042v1) · [Cognitive architecture](https://researchportal.hw.ac.uk/en/publications/a-cognitive-architecture-for-shared-autonomy-in-auv-operations/) · [BT for AUV](https://arxiv.org/pdf/1811.00426) · [BT pipeline inspection](https://arxiv.org/pdf/2402.04045)

**Industry:** [TMC/Allseas](https://www.oedigital.com/news/495212-tmc-allseas-wet-test-robotic-nodule-collector-vehicle-in-port-of-rotterdam) · [Hidden Gem specs](https://www.allseas.com/sites/d10p.allseas.com/files/2026-02/hidden-gem-vessel-specs-2026.pdf) · [Impossible Metals](https://www.bairdmaritime.com/offshore/undersea-mining/ai-guided-deep-sea-mining-robot-tested-in-the-pacific-ocean) · [IEEE Spectrum](https://spectrum.ieee.org/autonomous-robots-could-mine-the-deep-seafloor) · [Caterpillar autonomy](https://www.caterpillar.com/en/news/caterpillarNews/2026/autonomy-expertise.html) · [Cat virtual mine (IM Mining)](https://im-mining.com/?p=87690) · [Applied Intuition](https://www.appliedintuition.com/press-releases/caterpillar) · [NVIDIA CES 2026](https://blogs.nvidia.com/blog/caterpillar-ces-2026) · [Caterpillar press release](https://www.caterpillar.com/en/news/corporate-press-releases/h/cat-nvidia-collab.html) · [Komatsu FrontRunner](https://www.komatsu.com/en/technology/smart-mining/loading-and-haulage/autonomous-haulage-system/) · [How FrontRunner works](https://www.equipmentworld.com/equipment-controls/autonomous/article/14970116/komatsus-autonomous-haul-trucks-work-and-the-technology)

**Self-driving:** [Waymo EMMA](https://waymo.com/blog/2024/10/introducing-emma/) · [EMMA paper](https://arxiv.org/html/2410.23262v3) · [DriveVLM](https://arxiv.org/html/2402.12289v5) · [Multi-agent LLM driving survey](https://arxiv.org/html/2502.16804v2) · [Tesla end-to-end review](https://arxiv.org/html/2603.16050)

**Multi-AUV:** [CBBA multi-AUV](https://www.mdpi.com/2077-1312/14/3/237) · [Firefly allocation (ITU)](https://www.itu.int/dms_pub/itu-s/opb/jnl/S-JNL-VOL7.ISSUE1-2026-A04-PDF-E.pdf) · [Cluster-leader AUV](https://arxiv.org/pdf/2603.27194)

**Hardware:** [Jetson benchmarks](https://developer.nvidia.com/embedded/jetson-benchmarks) · [TensorRT Edge-LLM](https://nvidia.github.io/TensorRT-Edge-LLM/latest/user_guide/performance/performance-benchmarks.html) · [Thor vs Orin forum](https://forums.developer.nvidia.com/t/performance-comparison-of-qwen3-30b-a3b-awq-on-jetson-thor-vs-orin-agx-64gb/345449) · [ServeTheHome Thor](https://www.servethehome.com/nvidia-jetson-agx-thor-developer-kit-blackwell-for-robotics/3/) · [Hailo-10H](https://hailo.ai/blog/bringing-generative-ai-to-the-edge-llm-on-hailo-10h/) · [Edge LLM sustained load](https://arxiv.org/html/2603.23640) · [RKLLM Radxa](https://docs.radxa.com/en/rock5/rock5b/app-development/rkllm_deepseek_r1) · [RKLLM CNX](https://cnx-software.com/2025/02/09/deepseek-rockchip-rk3588-npu-ai-acceleration-15-tokens-per-second) · [Qualcomm IQ-9075](https://www.qualcomm.com/products/internet-of-things/robotics-processors/iq9-series/iq-9075) · [Orin memory study](https://arxiv.org/html/2603.18284v1) · [CMU robotics workloads](https://www.cs.cmu.edu/~18742/papers/Bakhshalipour2023.pdf)

**Comms, energy, simulation, vision:** [Underwater comms survey](https://mdpi-res.com/d_attachment/jmse/jmse-13-01505/article_deploy/jmse-13-01505.pdf) · [Subsea power systems](https://melon-robotics.github.io/melon-wiki/subsea-robotics/power-systems/) · [MIT 2.017 AUV power](https://ocw.mit.edu/courses/2-017j-design-of-electromechanical-robotic-systems-fall-2009/16502c29ccc3b3e44e23b485b000d2e9_MIT2_017JF09_p24.pdf) · [Simulator review](https://arxiv.org/html/2504.06245v1) · [HoloOcean HIL](https://arxiv.org/html/2511.07687v1) · [HoloOcean docs](https://byu-holoocean.github.io/holoocean-docs/v2.0.1/usage/installation.html) · [SMaRCSim](https://arxiv.org/html/2506.07781v1) · [Fossen PythonVehicleSimulator](https://www.github.com/cybergalactic/PythonVehicleSimulator) · [Nodule DL eval](https://www.mdpi.com/2077-1312/13/2/344) · [YOLOv7-PMN](https://www.ncbi.nlm.nih.gov/pmc/articles/PMC11933300/) · [Hyperspectral nodules](https://www.mdpi.com/2077-1312/12/2/333)

**Observability:** [OTel GenAI agent spans](https://opentelemetry.io/docs/specs/semconv/gen-ai/gen-ai-agent-spans/index.md) · [Langfuse vs Phoenix](https://langfuse.com/compare/arize-phoenix) · [MLflow tracing tools](https://mlflow.org/articles/best-open-source-llm-tracing-tools-2026/) · [vLLM reasoning outputs](https://docs.vllm.ai/en/latest/features/reasoning_outputs.html) · [llama.cpp Qwen3 issue](https://github.com/ggml-org/llama.cpp/issues/20809)
