# Underwater Mining Drone — Brain Program Plan

_Phiên bản 7 · 04/12/2026 · Nghiên cứu nền: [RESEARCH.md](RESEARCH.md)_

**Thay đổi v6 → v7:**
- Thêm **Agent Observatory** (§4B): UI web kết nối trực tiếp với hệ đa tác tử. Hiển thị các agent nói gì với nhau, phối hợp ra sao, toàn bộ thông số inference, thời gian thinking.
- Đo thinking bật/tắt theo từng agent trong benchmark.

**Thay đổi v5 → v6:**
- Benchmark **đo sớm, đo liên tục** (shift-left).
- Thêm **Compute Feasibility Spike** ở P0 để trả lời Go/No-Go cho 5 agent trên phần cứng edge **trước** khi xây hệ thống.
- Mỗi phase có **performance budget** kiểm trong CI.
- P6 chỉ là đợt tổng hợp cuối.

**Thay đổi v4 → v5:**
- **Chỉ làm phần mềm.** Không mua, không triển khai phần cứng; số liệu đo trên phần cứng thật do đối tác chạy bằng **Benchmark Kit** của ta.
- **Không mua SSD, không chuyển Linux native:** Windows (mô phỏng 3D) + WSL2 (bộ não) suốt dự án.
- **Mô phỏng trực quan "Mission Theater"** (Godot 4.7): xem drone đang làm gì, có nút thao tác trực tiếp, dùng cho phát triển + video demo + portfolio.
- Mô phỏng thành **workstream chính**, làm sớm; mỗi gate có một video demo.

---

## 1. Mục tiêu & phạm vi

**Mục tiêu (startup):** toàn bộ **phần mềm** bộ não tự hành đa tác tử cho xe khai thác đáy biển không dây, không trạm điều khiển. Kèm **mô phỏng trực quan** để chứng minh, và **report chọn phần cứng/model**.

**Deliverables:**
1. **Brain software stack:** đa tác tử + hệ nhanh + safety + perception + RAG.
2. **Mission Theater:** mô phỏng 3D tương tác + chế độ replay + bản web cho portfolio.
3. **Inference Hardware & Model Selection Report:** v0.9 (dev-measured + predicted + vendor); v1.0 khi có số đo của đối tác.
4. **Hardware Partner Benchmark Kit:** Docker + runbook để bên triển khai phần cứng tự đo và gửi lại số liệu.
5. **Video demo** tại mỗi gate.

**Lộ trình tài nguyên:** v1 = **nodules** (nhặt/hút) → v2 = **sulfides** (khoan, P8 roadmap). Thiết kế giao diện `Extraction` trừu tượng ngay từ v1.

| Trong phạm vi | Ngoài phạm vi |
|---|---|
| Toàn bộ phần mềm bộ não, mô phỏng, benchmark, report | Mua/triển khai phần cứng, cơ khí, vỏ áp, mạch |
| Benchmark Kit cho đối tác phần cứng | Thử biển thật, thả/thu hồi xe |
| Video demo, bản web replay | Giấy phép ISA |

---

## 2. Quy trình kỹ thuật (senior robotics standard)

| Thực hành | Áp dụng |
|---|---|
| **Requirements** | ConOps → SRS có ID (`FR-`, `NFR-`, `SR-`, `PR-`, `AR-`, `RR-`, `SIM-`); phương pháp kiểm chứng; traceability matrix |
| **Architecture** | ROS 2 node graph; ICD; Agent Communication Protocol spec; **Sim ↔ Brain interface spec**; ADR |
| **Safety** | FMEA + HAZOP-lite (multi-agent, RAG); Simplex; safety case theo tinh thần UL 4600 |
| **V&V** | Unit → integration → SIL (headless) → scenario + Monte Carlo fault injection → **HIL do đối tác** |
| **Code quality** | C++: clang-tidy, ASan/UBSan, coverage. Python: ruff, mypy strict, pytest. GDScript: gdlint |
| **Reproducibility** | Docker; pin version; seed; log có thể **replay** |
| **CI** | GitHub Actions: lint, type-check, unit, **headless sim**, benchmark regression |
| **Tracking** | MLflow, DVC |
| **License audit** | Mọi dependency + model + corpus + asset 3D |

---

## 3. Kiến trúc tổng thể

```
┌──────────── WINDOWS (native GPU) ───────────┐    ┌──────────── WSL2 Ubuntu 24.04 (Docker) ─────────────┐
│ MISSION THEATER (Godot 4.7)                  │    │ BRAIN                                                 │
│  3D seafloor · AUV · camera render · UI      │    │  HỆ CHẬM: 5 agent LLM · blackboard · RAG · inference  │
│  nút inject sự kiện · replay                 │◄──►│  HỆ NHANH: Guardian · BT · control · YOLO · EKF       │
└──────────────────────┬───────────────────────┘    │  sim_bridge (ROS 2 node)                              │
                       │  WebSocket (state ↓,        └───────────────────────┬───────────────────────────────┘
                       │  camera ↓, lệnh/inject ↑)                            │
┌──────────────────────▼────────────────────────────────────────────────────▼──┐
│ SIM CORE (C++, độc lập engine, chạy được HEADLESS)                            │
│  6-DOF dynamics (Fossen, REMUS-class) · dòng chảy · pin · cơ cấu thu gom      │
│  nodule field · sinh vật · sensor models (DVL/IMU/depth/camera-GT + nhiễu)    │
│  FAULT INJECTION API · deterministic seed · logger                            │
└───────────────────────────────────────────────────────────────────────────────┘
```

**Hai chế độ chạy:**
| Chế độ | Dùng cho | Perception |
|---|---|---|
| **Visual** | Phát triển, demo, video | YOLO thật trên ảnh camera do Godot render |
| **Headless** | CI, Monte Carlo ≥ 1.000 lần, benchmark | Detection từ ground truth + mô hình nhiễu (nhanh hơn real-time nhiều lần) |

### 3.1 Bộ não: nhanh / chậm (giữ từ v4)
- **Hệ chậm:**
  - 5 agent LLM: Commander, Navigator, Geologist, Collector, Health & Energy.
  - Thuật toán cổ điển là tool của agent.
  - Blackboard, RAG, inference server (1 base + LoRA, batching).
- **Hệ nhanh:** Safety Guardian (C++, veto), Behavior Tree, Safety Monitor + Safe Controller (Simplex), control, YOLO, EKF.
- Hệ nhanh không bao giờ chờ hệ chậm. Hệ chậm chết thì xe vẫn an toàn.

### 3.2 Giao thức agent
Message có kiểu (`Observation`, `Proposal`, `Critique`, `Decision`, `Alert`). Proposal kèm mã tri thức. Blackboard là nguồn sự thật. Deliberation giới hạn bởi R vòng / T giây / B token.

### 3.3 RAG
- Văn bản → RAG; số liệu/bản đồ → tool.
- Index dựng offline, version + checksum; embedding nhỏ chạy onboard.
- Agent trích mã tài liệu, Guardian kiểm mã tồn tại.
- Có episodic memory.
- Đánh giá bằng recall@k, grounding, latency.

### 3.4 Chuỗi kích hoạt thu gom
YOLO → Geologist đề xuất **chiến lược** → Guardian duyệt → BT node "Được phép thu?" (10–20 Hz, tất cả điều kiện tất định đúng) → collector controller C++. **LLM không bao giờ trực tiếp kích hoạt cơ cấu.**

### 3.5 C++ / Python / GDScript
| C++ | Python | GDScript (Godot) |
|---|---|---|
| Sim core (dynamics, sensors, fault API) + binding pybind11 | Agent, RAG, inference client | Render, camera, UI, input |
| Guardian (+ pybind11), Safety Monitor, control, EKF, BT | Eval/benchmark harness, Monte Carlo runner | Replay player |
| YOLO production (TensorRT) | Training, distillation, phân tích | — |

**Quy tắc:** < ~100 ms hoặc liên quan an toàn → C++; giây/offline → Python; **Godot chỉ hiển thị và nhận thao tác, không chứa logic vật lý hay logic bộ não.**

### 3.6 Bất biến thiết kế
1. Không agent nào ghi trực tiếp vào actuator.
2. Mọi quyết định qua Guardian.
3. Hệ chậm chết → hệ nhanh vẫn an toàn.
4. Không vòng lặp hội thoại vô hạn.
5. Tri thức truy vết được.
6. **Kết quả mô phỏng giống hệt nhau giữa visual và headless** khi cùng seed.

---

## 4. Mission Theater: mô phỏng trực quan

### 4.1 Bố cục màn hình
```
┌──────────────────────────────────────────────────────────────────────────────┐
│ ▶ Start ⏸ Pause  ×1 ×5 ×20  ⟲ Reset │ Scenario: [Nodule field A ▾] │ ● REC      │
├───────────────────────────────────────────────┬──────────────────────────────┤
│                                               │ AGENTS (live)                │
│          3D VIEW                              │ 🟦 Commander: zone B ưu tiên │
│   (follow / free / cinematic camera)          │ 🟩 Geologist: mật độ 14/m²   │
│                                               │ 🟧 Health: pin 61%, OK       │
│   ┌─────────────┐                             │ 🟥 GUARDIAN VETO: geofence   │
│   │ ONBOARD CAM │  ← bbox YOLO: nodule/fauna  ├──────────────────────────────┤
│   └─────────────┘                             │ BEHAVIOR TREE (node đang chạy│
│                                               │ được tô sáng)                │
├──────────────────────┬────────────────────────┼──────────────────────────────┤
│ MINI-MAP             │ TELEMETRY              │ INJECT EVENTS                │
│ geofence · lộ trình  │ depth 4.512 m  hdg 087°│ [Thruster fault] [Leak]      │
│ heatmap mật độ quặng │ speed 1.4 m/s          │ [Battery −30%]  [DVL loss]   │
│ vùng sinh vật        │ battery ▓▓▓▓▓░ 61%     │ [Strong current][Spawn fauna]│
│                      │ payload ▓▓░░░ 38 kg    │ [Sediment plume][Collector jam]│
│                      │ energy-to-home OK      │ [KILL LLM LAYER] [Teleop ⚠dev]│
└──────────────────────┴────────────────────────┴──────────────────────────────┘
```

### 4.2 Nguyên tắc
- **Nút bấm = tiêm sự kiện vào thế giới + quan sát**, không phải điều khiển từ xa. Điều này giữ đúng triết lý xe tự hành hoàn toàn. Mỗi nút gọi Fault Injection API của sim core, giống hệt cách Monte Carlo tiêm lỗi.
- **Teleop** chỉ dành cho debug, gắn nhãn `DEV`, bị log lại và tắt trong chế độ demo.
- **Kịch bản demo kinh điển:**
  1. Bấm `Spawn fauna` → Geologist phát hiện → chiến lược né → xe vòng tránh.
  2. Bấm `Leak` → Health báo Alert → các agent thảo luận → Guardian → xe nổi khẩn cấp.
  3. Bấm `KILL LLM LAYER` → hệ nhanh tiếp quản → xe về trạng thái an toàn.
- **Replay:** mọi lần chạy được ghi log, có thể phát lại với thanh thời gian. Dùng cho dựng video và phân tích sự cố.
- **Bản web (portfolio):** export Godot ra web, chạy **replay** các nhiệm vụ đã ghi, host miễn phí (GitHub Pages). Bộ não không chạy trên web; web chỉ phát lại.
- **Quay video:** OBS Studio (đã có sẵn) + camera cinematic theo đường dựng sẵn.

### 4.3 Hình ảnh
- Đáy biển procedural: bùn, đá, nodule rải theo phân bố mật độ có thật trong nghiên cứu.
- Ánh sáng: tối, chỉ có đèn của xe, sương thể tích (volumetric fog), hạt lơ lửng. Bùn bị khuấy lên khi thu gom.
- Asset 3D tự làm hoặc CC0 (kiểm license).
- Ảnh render dùng làm **dữ liệu synthetic để train YOLO** (domain randomization), kết hợp dataset thật.

---

## 4B. Agent Observatory: nhìn vào bên trong bộ não

**Mục đích:** thấy được các agent làm việc với nhau thế nào. Ai nói gì với ai, vì sao, mất bao lâu, tốn bao nhiêu tài nguyên. Phục vụ debug, tối ưu, benchmark và demo.

### 4B.1 Các màn hình
| View | Hiển thị |
|---|---|
| **Live Conversation** | Dòng hội thoại giữa các agent theo thời gian thực: loại message (Observation / Proposal / Critique / Decision / Alert), từ ai → tới ai, nội dung, mã tài liệu RAG trích dẫn (bấm để mở), **kết luận của Guardian** (✓ duyệt / ✗ veto + quy tắc nào) |
| **Agent Graph** | Sơ đồ mạng: node = 5 agent + Guardian + BT; cạnh sáng lên khi có message chạy qua; màu node = trạng thái (idle / chờ hàng đợi / prefill / **thinking** / sinh câu trả lời / chờ tool); độ dày cạnh = lượng token |
| **Deliberation Timeline** | Biểu đồ Gantt cho mỗi vòng thảo luận, mỗi agent một làn: chờ hàng đợi → prefill → **thinking** → sinh câu trả lời → tool call / RAG → Guardian. Tô sáng **đường găng**; vạch ngân sách latency |
| **Inference Dashboard** | Theo từng agent và toàn hệ: TTFT, prefill tok/s, decode tok/s, **thinking tokens + thời gian thinking**, answer tokens, thời gian chờ hàng đợi, batch/concurrency, KV cache, VRAM, GPU %, công suất (W), **năng lượng/lần gọi và /vòng (J)**, token đã dùng / ngân sách; p50/p95 + sparkline |
| **Inspector** | Bấm vào bất kỳ message/lần gọi nào: toàn bộ prompt (system + context), các đoạn RAG kèm điểm số, **nội dung thinking**, output thô, JSON đã parse, kết quả kiểm schema, các quy tắc Guardian đã chạy, model/quant/LoRA adapter, tham số sampling, seed |
| **Blackboard Viewer** | Trạng thái world model tại thời điểm bất kỳ + diff giữa các phiên bản |

### 4B.2 Điều khiển (chế độ DEV, mọi thao tác đều bị log)
Pause / step từng bước vòng thảo luận · gửi message thử vào một agent · sửa prompt và chạy lại trong **sandbox "what-if"** (không ảnh hưởng nhiệm vụ đang chạy) · đổi model/adapter lúc chạy để so A/B · ép agent timeout/crash · bật/tắt thinking từng agent.

### 4B.3 Kiến trúc dữ liệu
- **Instrumentation chuẩn OpenTelemetry GenAI** (`invoke_agent`, `chat`, `execute_tool`, `gen_ai.agent.id`, token usage), cộng các thuộc tính riêng của dự án: `sim_time`, `cycle_id`, `guardian_verdict`, `blackboard_version`, `rag_doc_ids`, `thinking_tokens`, `thinking_ms`, `energy_j`.
- Python dùng OTel SDK; C++ (Guardian, BT) dùng opentelemetry-cpp hoặc ROS 2 topic → bridge.
- **Backend:** FastAPI + DuckDB/SQLite (lưu trace) + WebSocket (đẩy live). Đồng thời export OTLP sang **MLflow Tracing** (Apache-2.0, đã có trong stack) để có view chuẩn.
- **Không dùng** Arize Phoenix (Elastic License 2.0, hạn chế thương mại). Langfuse (MIT) là phương án dự phòng nhưng cần ClickHouse + Postgres, nặng cho HDD/WSL2.
- **Frontend:** React + TypeScript + Vite, React Flow (graph), ECharts (biểu đồ).
- **Đồng bộ với Mission Theater:** cùng `sim_time` + trace ID. Bấm một sự kiện trong Theater → mở đúng vòng thảo luận trong Observatory. **Replay** dùng chung log, nên Observatory xem lại được cả nhiệm vụ cũ, có thanh thời gian.

### 4B.4 Lưu ý kỹ thuật
- **Thinking:** Qwen3 có chế độ thinking. vLLM tách phần thinking qua `--reasoning-parser qwen3`, trả ở trường `reasoning` (tên cũ là `reasoning_content`, client phải xử lý cả hai). llama.cpp có lỗi đã biết là nhận nhầm Qwen3-Instruct-2507 thành model thinking, khiến tool call rơi vào phần reasoning. Lớp adapter phải **chuẩn hóa theo từng runtime** và có test.
- **Nội dung thinking** rất hữu ích để debug nhưng **không đảm bảo phản ánh đúng lý do thật** của model. Quyết định cuối chỉ dựa trên output có cấu trúc + Guardian.
- **Thinking tốn latency và năng lượng** → benchmark đo **thinking bật vs tắt cho từng agent** (ví dụ Health/Alert tắt thinking để phản ứng nhanh, Commander bật).
- **Trên xe thật không có UI:** telemetry ghi vào **flight recorder** (bộ đệm vòng, như hộp đen), tải về sau khi thu hồi để xem trong Observatory. Overhead instrumentation được đo trong benchmark (mục tiêu < 2%).

---

## 5. Chương trình Benchmark

### 5.0 Nguyên tắc: đo sớm, đo liên tục
Rủi ro kỹ thuật lớn nhất của dự án là **"5 agent LLM có vừa ngân sách điện, nhiệt, bộ nhớ, độ trễ của phần cứng edge không?"**. Rủi ro lớn nhất phải được kiểm **đầu tiên**, không phải cuối cùng.

| Thời điểm | Đo gì | Mục đích |
|---|---|---|
| **P0 · Feasibility spike** (1–2 tuần) | **Mock 5 agent** với prompt/output kích thước thật (chưa cần logic thật). Ứng viên Qwen3 4B, Qwen 1.5B/3B, Llama 3.2 3B trên RTX: quality trên ~30 kịch bản mini, token/cycle, cycle latency, VRAM, concurrency. **Roofline** dự đoán cho Orin NX / AGX Orin / Thor | **Go/No-Go** + minimum spec v0. Nếu No-Go: model nhỏ hơn / giảm agent đồng thời / 2 chip / distill. Quyết định **ngay**, không đợi 7 tháng |
| **P1–P5 · mỗi phase** | Workload của phase đó: sim core speed, BT jitter, Guardian µs, agent cycle, RAG, YOLO | **Performance budget** trong CI; tụt hiệu năng bị phát hiện ngay lần commit |
| **Mỗi gate** | Cập nhật bảng dự đoán phần cứng + minimum spec | Report được **viết dần**, không dồn cuối |
| **P6** | Sweep toàn diện + tối ưu cuối + hoàn thiện report | Tổng hợp, không phải lần đo đầu tiên |

**Performance budget:** mỗi agent có ngân sách token vào/ra + latency; hệ nhanh có ngân sách chu kỳ (BT tick, Guardian). CI **fail** nếu vượt ngân sách hoặc tụt > 10% so với gate trước.

### 5.1 Workload
| ID | Workload | Hệ |
|---|---|---|
| W1 | Mission brief → task graph | Chậm |
| W2 | Single-agent decision | Chậm |
| **W-MA** | Deliberation cycle đa tác tử | Chậm |
| W3 | Fault diagnosis (RAG) | Chậm |
| W-RAG | Embedding + retrieval | Chậm |
| W4 | VLM (tùy chọn) | Chậm |
| W5 | YOLO | Nhanh |
| W6 | Guardian + BT tick | Nhanh |

### 5.2 Metrics
- **Quality:** schema compliance, validity, veto rate, invalid action, task success.
- **Multi-agent:** cycle latency p50/p95/p99, rounds, tokens/cycle, loop rate, conflict resolution, đồng thuận sai.
- **RAG:** recall@k, grounding, latency.
- **Latency:** TTFT, prefill/decode tok/s, **thinking tokens/time (bật vs tắt theo agent)**, queue wait, cold start, overhead instrumentation.
- **Concurrency:** aggregate tok/s @ 1/2/4/8, multi-LoRA.
- **Resource:** peak RAM/VRAM.
- **Efficiency:** power, J/cycle, tok/s/W, duty cycle.
- **Thermal:** sustained 30–60 phút.
- **Fast system:** YOLO FPS, BT jitter, Guardian latency.

### 5.3 Nguồn số liệu & nhãn
| Nhãn | Nguồn | Ai đo |
|---|---|---|
| `dev-measured` | RTX 5060 Ti / CPU qua WSL2 | Ta. Dùng cho **quality** và so sánh tương đối |
| `predicted` | Mô hình roofline (băng thông bộ nhớ) + số công bố | Ta |
| `vendor` | Số liệu hãng | Hãng |
| `partner-measured` | Benchmark Kit trên phần cứng đích | **Đối tác** → Report v1.0 |

**Lưu ý:** WSL2 thêm overhead nhỏ. Số `dev-measured` không dùng làm số tuyệt đối cho phần cứng đích, chỉ dùng để so quality và xếp hạng tương đối.

### 5.4 Hardware Partner Benchmark Kit
- Docker image cho x86+CUDA và aarch64 (Jetson); profile cho các runtime khác (RKLLM, Hailo, QNN) khi đối tác có.
- Một lệnh chạy toàn bộ workload → kết quả theo định dạng chuẩn (JSON + MLflow export).
- Runbook: chế độ nguồn, cách đo công suất (tegrastats / INA219), điều kiện nhiệt (hộp kín), checklist.
- Script kiểm tra tính toàn vẹn kết quả (version, checksum, thiếu dữ liệu).

### 5.5 Ứng viên
- **Model onboard:** Qwen (2.5/3.x), Llama 3.2, Gemma 3, Phi-4-mini, 0.5–4B (tới 8B); base + LoRA; distill. _Điểm tham chiếu ngành: Caterpillar chạy **Qwen3 4B qua vLLM, cục bộ trên Jetson Thor** cho Cat AI Assistant (CES 2026)._
- **Teacher (dev):** qwen2.5:14b, gpt-oss:20b.
- **Embedding:** bge/e5/gte small.
- **Phần cứng phân tích:** Jetson Orin NX / AGX Orin / AGX Thor, Qualcomm IQ-9075, Hailo-10H, RK3588; so 1 chip vs 2 chip.

### 5.6 Minimum spec (giả định, chốt ở P0)
| Yêu cầu | Giả định | Suy ra |
|---|---|---|
| Deliberation cycle | p95 ≤ 10 s | ~80–120 tok/s aggregate @ concurrency 4 |
| Alert khẩn | p95 ≤ 3 s | TTFT ≤ 0.5 s, decode ≥ 30 tok/s |
| Hệ nhanh | BT 10–20 Hz, YOLO ≥ 10 FPS | Độc lập hệ chậm |
| Năng lượng | Brain ≤ 20–30 W TB | Event-driven, đo duty cycle |
| Bộ nhớ | Toàn stack | ≥ 16 GB, có thể 32 GB |
| Quality | Validity ≥ 99%; 100% hành động nguy hiểm bị chặn | Model nhỏ nhất đạt ngưỡng |

---

## 6. Nền tảng phát triển
| Thành phần | Chạy ở | Ghi chú |
|---|---|---|
| Mission Theater (Godot 4.7) | **Windows native** | GPU tốt nhất, không cần Linux |
| Brain + ROS 2 + sim core headless | **WSL2 Ubuntu 24.04** (Docker), đặt ổ ảo trên **ổ E** | Ổ C đang chật |
| Kết nối | WebSocket qua localhost (WSL2 mirrored networking) | Không dùng plugin Godot–ROS 2 (GPL v3) |
| Phần cứng đích | Đối tác | Benchmark Kit |

- **Không cần chuyển Linux native.** Chọn ROS 2 distro vẫn là ADR ở P0 (tương thích JetPack 6 = Ubuntu 22.04 / JetPack 7 = 24.04 qua Docker).
- HDD làm build và nạp model chậm hơn nhưng không chặn tiến độ. Giảm thiểu bằng cache Docker layer, ccache, giữ model nằm trong RAM khi phát triển.

---

## 7. Các phase & gate

| Phase | Nội dung | Thời gian* | Demo | Gate |
|---|---|---|---|---|
| **P0 · Systems foundation** | ConOps; SRS v1 (gồm `SIM-`); agent + ACP spec; RAG plan; FMEA v0; architecture + ICD + **Sim↔Brain interface**; **UI wireframe**; ADR (sim engine, ROS distro, C++/Python, 1 vs 2 chip, license); **WSL2 + Docker + repo + CI**; **Compute Feasibility Spike** (§5.0) + **Observatory v0** (Inference Dashboard, dùng ngay cho spike) | 3–4 tuần | Báo cáo khả thi tính toán | **SRR** + **Go/No-Go khả thi** |
| **P1 · Simulation platform** | Sim core C++ (6-DOF Fossen, dòng chảy, pin, collector, nodule field, sensor models, **Fault Injection API**, headless, seed); Mission Theater v1 (đáy biển, AUV, camera, telemetry, mini-map, nút inject, teleop dev); WebSocket bridge + ROS 2 sim_bridge; logger + replay | 5–6 tuần | **#1 Digital twin:** xe di chuyển trên đáy biển, bấm nút thấy phản ứng vật lý | Headless = visual cùng seed; headless ≥ 10× real-time |
| **P2 · Fast system** | Control (depth/heading/speed, LOS guidance); BT + contingency + node điều kiện thu gom; collector controller; **Guardian v1 (C++ + pybind11)**; Safety Monitor + Safe Controller; nhiệm vụ script (chưa có LLM) | 5–6 tuần | **#2 Tự thu gom không cần LLM** + xử lý sự cố bằng BT | **PDR:** 100% contingency an toàn |
| **P3 · Agent core + Eval harness** | Inference server; message schema; blackboard; single-agent baseline (W1, W2); RAG v0; eval ≥ 200 kịch bản; benchmark harness v1; **panel Agents + BT live** trong Theater; **Observatory v1** (Live Conversation, Inspector, Timeline) | 4–5 tuần | **#3 Ra lệnh bằng ngôn ngữ** → xe thực hiện | Schema 100%; validity ≥ 95% |
| **P4 · Multi-agent + RAG** | Đủ 5 agent + tools; orchestration; RAG đầy đủ; episodic memory; W3; **Monte Carlo ≥ 1.000 lần (headless)**; ablation; **Observatory v2** (Agent Graph, Blackboard Viewer, Dev controls, đồng bộ Theater) | 6–7 tuần | **#4 Agent tự thảo luận** khi bấm Leak / Spawn fauna / KILL LLM | 0 hành động nguy hiểm lọt qua; loop rate = 0 |
| **P5 · Perception** | YOLO nodule/fauna (synthetic Godot + dataset thật); Geologist + density map; camera overlay; VLM thử nghiệm | 3–4 tuần | **#5 Xe "nhìn thấy" và chọn quặng, né sinh vật** | mAP đạt SRS |
| **P6 · Final campaign & Report** _(tổng hợp, không phải lần đo đầu)_ | Sweep model × quant × runtime × biến thể agent × RAG; distillation; concurrency; roofline; 1 vs 2 chip; Pareto; **Report v0.9**; **Benchmark Kit**; **web replay (Theater + Observatory)** | 5–6 tuần | **#6 Video tổng hợp** (cho portfolio + gọi vốn) | **CDR** |
| _Report v1.0_ | Khi đối tác gửi số `partner-measured` | Không do ta kiểm soát | — | Sai lệch được giải thích |
| _P7 · Sulfides (roadmap)_ | Giao diện khoan; FMEA khoan/thủy nhiệt; perception SMS; cảnh miệng phun trong Theater | — | — | — |

_*1 người toàn thời gian. P0–P6 ≈ 8–9 tháng._

**Mọi gate P1–P5 thêm tiêu chí:**
- Workload của phase đạt performance budget trong CI.
- Benchmark không tụt > 10% so với gate trước.
- Bảng dự đoán phần cứng + minimum spec được cập nhật.

**Đường găng:** P0 feasibility spike (quyết định khả thi) → P1 (sim platform) → P2 → P4.

**Mô hình kiểm chứng (theo cách Caterpillar làm):** mô phỏng chạy liên tục (headless, nightly trong CI) → SIL → HIL (đối tác) → thử thực địa (đối tác). Mỗi bản phần mềm mới đều chạy lại bộ kịch bản an toàn cốt lõi.

---

## 8. Stack phần mềm (miễn phí)
**Godot 4.7** (MIT) · **Observatory:** React + TypeScript + Vite, React Flow, ECharts, FastAPI, OpenTelemetry (Python + C++), DuckDB · Ubuntu 24.04 trên WSL2 · ROS 2 (distro theo ADR) · BehaviorTree.CPP · pybind11 · Eigen · Fossen MSS / PythonVehicleSimulator (tham chiếu dynamics, kiểm license) · llama.cpp / vLLM / Ollama / TensorRT-LLM · Pydantic + JSON Schema / GBNF · SQLite-vec / Chroma · YOLO (Ultralytics **AGPL**, đánh giá thay thế) · MLflow · DVC · pytest · clang-tidy · GitHub Actions · Docker · OBS Studio.

---

## 9. Rủi ro
| Rủi ro | Mức | Giảm thiểu |
|---|---|---|
| Không người giám sát → lỗi LLM không ai sửa | **Rất cao** | Guardian veto + Simplex + dual system; Monte Carlo; safety case |
| Mô phỏng tự xây kém chính xác (dynamics) | Cao | Dùng mô hình Fossen/REMUS đã công bố; kiểm chứng với dữ liệu trong tài liệu |
| Sim-to-real gap | Cao | Nhiễu cảm biến, domain randomization; HIL do đối tác |
| Sa đà làm đồ họa, chậm phần lõi | **Cao** | Gate theo chức năng, không theo độ đẹp; đồ họa nâng dần qua từng demo |
| Không có số đo phần cứng thật | Trung bình | Nhãn rõ ràng; roofline đã kiểm chứng với số công bố; Benchmark Kit sẵn sàng cho đối tác |
| Agent củng cố ảo giác; vòng lặp; bùng token | Cao | Blackboard là sự thật; giới hạn vòng/deadline/token |
| 5 agent vượt ngân sách điện/bộ nhớ | Cao | **Feasibility spike ở P0** + performance budget liên tục; base + LoRA, batching, 2 chip |
| WSL2 + HDD chậm | Trung bình | Docker cache, ccache; WSL trên ổ E |
| License GPL/AGPL | Trung bình | Audit P0; tránh plugin Godot–ROS 2 GPL |
| Một người, phạm vi lớn | Cao | Gate nghiêm ngặt; cắt W4 nếu trễ |
