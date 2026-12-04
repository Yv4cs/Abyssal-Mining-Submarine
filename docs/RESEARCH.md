# Research Notes — Underwater Mining Drone Brain

_Cập nhật: 03/12/2026. Số liệu vendor được ghi rõ là "vendor"; chỉ số độc lập ghi "độc lập". Tất cả cần được đo lại trong chương trình benchmark của dự án._

---

## 1. Ngành khai thác đáy biển
| Hệ thống | Kiểu xe | Điều khiển | AI |
|---|---|---|---|
| TMC + Allseas (Hidden Gem) | Xe bánh xích, **có cáp** 5.000 m + riser 4.300 m | Điều khiển từ tàu, chế độ tay/tự động | Điều khiển/định vị. Mục tiêu thương mại Q4/2027 |
| Impossible Metals (Eureka) | **Tự hành không dây**, lơ lửng trên đáy | Tự hành | AI thị giác chọn quặng, né sinh vật. Lấy quặng thành công >4.000 m (11/2026) |
| MOBY Robotics, Pliant/MIT C-Ray | Đàn robot nhỏ | Tự hành, phối hợp | Nhận diện + né sinh vật |

→ Chưa hệ thống thương mại nào dùng LLM. Dự án định vị ở mảng **xe tự hành không dây + bộ não có LLM**, cạnh tranh trực tiếp hướng Impossible Metals.

## 2. LLM trong xe tự hành dưới nước
| Công trình | LLM làm gì | Rút ra |
|---|---|---|
| OceanChat (2023), OceanPlan (2024) | Lệnh ngôn ngữ → kế hoạch + replanning | GPT-4, chỉ mô phỏng (HoloOcean) |
| Word2Wave (ICRA 2025) | Lệnh → waypoint | Model rất nhỏ (T5-Small) đủ cho dịch lệnh |
| KG + RAG + Behavior Tree (2025) | LLM sinh Behavior Tree | Thiếu knowledge graph → ảo giác tăng |
| UROSA – Heriot-Watt (2025–26) | Multi-agent LLM trong ROS 2 | Safety parser + layered design; code mở |
| Cognitive architecture (AUV Symp. 2026) | Ontology + nhiều LLM | GPT-OSS tốt nhất planning; Qwen2.5 tốt nhất phân loại nhiệm vụ |
| LASSA (2026) | Fault recovery khi mất liên lạc | Physical solver kiểm tra output LLM; hallucination là rào cản chính |
| DREAM (2025) | VLM điều hướng khám phá | Chạy trên robot thật |

**Mẫu chung:** LLM (deliberative) → Behavior Tree (executive) → control/perception (reactive), luôn có lớp kiểm tra tất định ở giữa.

## 3. Ràng buộc vật lý
### 3.1 Liên lạc
- Acoustic: tối đa ~10 kbps @ ~1 km (thực tế thấp hơn), trễ cao, mất gói.
- Optical: ~100 Mbps @ ≤100 m, cần nước trong. RF: vô dụng ngoài ~1 m.
- → Xe tự hành không dây phải **tự quyết khi mất liên lạc**; LLM trạm chỉ can thiệp qua tin nhắn nén.

### 3.2 Năng lượng (AUV)
- Hotel load điển hình 30–80 W (máy tính, sonar, đèn); cảm biến định vị (INS/DVL/USBL) 10–50 W.
- Ví dụ: pack 1.500 Wh → ~9.7 h chỉ đẩy; thêm hotel 30–80 W → ~7–8 h.
- → Mỗi 10 W thêm cho "bộ não" ≈ 80 Wh/8 h ≈ **5% năng lượng nhiệm vụ**. Năng lượng/quyết định (J) là metric bắt buộc.
- Vỏ chịu áp kín → **tản nhiệt thụ động**, nguy cơ throttling → phải đo hiệu năng **bền vững** (sustained), không chỉ peak.

### 3.3 Phần cứng inference edge (số liệu đã công bố)
| Phần cứng | Công suất | Model | Decode tok/s | Nguồn |
|---|---|---|---|---|
| Jetson Orin NX 16GB | ~10–25 W (Super Mode cao hơn) | Llama 3.2 3B INT4 | 40.4 → 45.8 (Super) | NVIDIA, MLC |
| | | Llama 3.1 8B INT4 | 20.5 → 22.8 | NVIDIA, MLC |
| Jetson AGX Thor | ~40–130 W | Llama 3.1 8B (concurrency 1) | 41.3 | NVIDIA |
| | | Qwen3-30B-A3B | 61 (vendor) / ~53 (forum) | NVIDIA / forum |
| Jetson AGX Orin 64GB | 15–60 W | Qwen3-30B-A3B-AWQ | ~41.5 | forum |
| Hailo-10H (M.2) | ~2–2.5 W | Qwen2-1.5B | 9.45 (vendor) | Hailo |
| | ~1.87 W (cả hệ RPi5) | Qwen2.5-1.5B 4-bit | 6.9 (độc lập) | arXiv 2603.23640 |
| Rockchip RK3588 (NPU 6 TOPS) | thấp (chưa có số đo) | DeepSeek-R1-Distill-Qwen-1.5B | ~15 | Radxa |
| | | Phi-3 3.8B | ~6.5 | Radxa |
| Qualcomm IQ-9075 (100 TOPS) | chưa có số đo | Llama 2 7B | 22 (vendor) | Qualcomm |

**Nhận xét kỹ thuật:**
- Decode LLM bị giới hạn bởi **băng thông bộ nhớ**: tok/s ≈ BW hiệu dụng / số byte trọng số mỗi token. Ví dụ Orin NX 102 GB/s, model 3B INT4 ≈ 2 GB → trần lý thuyết ~50 tok/s; đo được 40–46 → khớp. Mô hình này dùng để **dự đoán** hiệu năng phần cứng chưa mua.
- Số liệu vendor thường lạc quan hơn đo độc lập 30–40% (Hailo: 9.45 vs 6.9).
- Thiếu dữ liệu công suất đo độc lập cho hầu hết board → đây chính là giá trị của report.

### 3.4 Mô phỏng
- HoloOcean 2.0: Unreal, ROS 2 bridge, có nghiên cứu HIL. Stonefish: fidelity cao, ROS 2 chưa rõ, **giấy phép GPL** (lưu ý cho startup). DAVE: ngừng phát triển.

### 3.5 Thị giác
- YOLO/Faster R-CNN cho nodule: YOLOv7-PMN (2025), YOLOv5 trên hyperspectral (Peru Basin), Loureiro et al. 2025 (detection + segmentation). BM-YOLO cho sinh vật đáy (mAP50 82.4% trên DUO). Cần kiểm tra dataset có công khai không.

### 3.6 Thực tiễn ngành: Caterpillar
- **Kiểm chứng 3 lớp (autonomous haulage):**
  1. Mỏ ảo chạy 24/7 với ~120 xe tự hành + 30 xe có người lái + >100 xe phụ trợ. **90–95% chức năng được kiểm trong mô phỏng** trước khi ra hiện trường.
  2. HIL/SIL, rồi xe thu nhỏ (SUV gắn cảm biến).
  3. Proving ground Tucson: phần mềm mới gửi tới **hằng ngày/hằng tuần**, mỗi bản đều kiểm lại tính năng cốt lõi + an toàn.
- Hợp tác Applied Intuition (2022) cho kiểm thử ảo.
- **CES 2026 (Caterpillar + NVIDIA):** Cat AI Assistant chạy **Qwen3 4B qua vLLM, cục bộ, không cần cloud** trên Jetson Thor (demo trên máy xúc Cat 306); giọng nói qua NVIDIA Riva. Autonomy dựa trên Thor được mô tả là hướng tương lai, chưa phải sản phẩm.
- **Bài học cho dự án:** model 4B chạy cục bộ là lựa chọn của ngành; mô phỏng chạy liên tục là xương sống của kiểm chứng.
- **Cảnh báo từ nghiên cứu 2026:** Jetson Orin 32GB **không chứa nổi** toàn bộ stack model cho bài toán mobile manipulation → phải kiểm khả thi bộ nhớ sớm.

Nguồn: [Caterpillar autonomy legacy](https://www.caterpillar.com/en/news/caterpillarNews/2026/autonomy-expertise.html) · [IM Mining – Cat virtual mine](https://im-mining.com/?p=87690) · [Applied Intuition](https://www.appliedintuition.com/press-releases/caterpillar) · [NVIDIA blog CES 2026](https://blogs.nvidia.com/blog/caterpillar-ces-2026) · [Caterpillar press release](https://www.caterpillar.com/en/news/corporate-press-releases/h/cat-nvidia-collab.html) · [Orin memory study](https://arxiv.org/html/2603.18284v1) · [CMU robotics workload benchmark](https://www.cs.cmu.edu/~18742/papers/Bakhshalipour2023.pdf)

---

## 4. Nguồn
**LLM + AUV:** [OceanChat](https://arxiv.org/pdf/2309.16052) · [OceanPlan](https://arxiv.org/html/2403.15369v1) · [Word2Wave](https://arxiv.org/html/2409.18405v2) · [DREAM](https://arxiv.org/html/2509.13666v2) · [LASSA](https://arxiv.org/html/2605.09494) · [KG+BT](https://arxiv.org/html/2507.20370v1) · [UROSA](https://arxiv.org/html/2507.23735v2) · [LLM+RL shared autonomy](https://arxiv.org/html/2509.05042v1) · [Cognitive architecture](https://researchportal.hw.ac.uk/en/publications/a-cognitive-architecture-for-shared-autonomy-in-auv-operations/) · [BT cho AUV](https://arxiv.org/pdf/1811.00426) · [BT pipeline inspection](https://arxiv.org/pdf/2402.04045)

**Ngành:** [TMC/Allseas](https://www.oedigital.com/news/495212-tmc-allseas-wet-test-robotic-nodule-collector-vehicle-in-port-of-rotterdam) · [Hidden Gem specs](https://www.allseas.com/sites/d10p.allseas.com/files/2026-02/hidden-gem-vessel-specs-2026.pdf) · [Impossible Metals](https://www.bairdmaritime.com/offshore/undersea-mining/ai-guided-deep-sea-mining-robot-tested-in-the-pacific-ocean) · [IEEE Spectrum](https://spectrum.ieee.org/autonomous-robots-could-mine-the-deep-seafloor)

**Phần cứng:** [Jetson benchmarks](https://developer.nvidia.com/embedded/jetson-benchmarks) · [TensorRT Edge-LLM](https://nvidia.github.io/TensorRT-Edge-LLM/latest/user_guide/performance/performance-benchmarks.html) · [Thor vs Orin forum](https://forums.developer.nvidia.com/t/performance-comparison-of-qwen3-30b-a3b-awq-on-jetson-thor-vs-orin-agx-64gb/345449) · [ServeTheHome Thor](https://www.servethehome.com/nvidia-jetson-agx-thor-developer-kit-blackwell-for-robotics/3/) · [Hailo-10H blog](https://hailo.ai/blog/bringing-generative-ai-to-the-edge-llm-on-hailo-10h/) · [Edge LLM sustained load (arXiv 2603.23640)](https://arxiv.org/html/2603.23640) · [RKLLM Radxa](https://docs.radxa.com/en/rock5/rock5b/app-development/rkllm_deepseek_r1) · [RKLLM CNX](https://cnx-software.com/2025/02/09/deepseek-rockchip-rk3588-npu-ai-acceleration-15-tokens-per-second) · [Qualcomm IQ-9075](https://www.qualcomm.com/products/internet-of-things/robotics-processors/iq9-series/iq-9075)

**Liên lạc, năng lượng, mô phỏng, thị giác:** [Underwater comms survey](https://mdpi-res.com/d_attachment/jmse/jmse-13-01505/article_deploy/jmse-13-01505.pdf) · [Subsea power systems](https://melon-robotics.github.io/melon-wiki/subsea-robotics/power-systems/) · [MIT 2.017 AUV power](https://ocw.mit.edu/courses/2-017j-design-of-electromechanical-robotic-systems-fall-2009/16502c29ccc3b3e44e23b485b000d2e9_MIT2_017JF09_p24.pdf) · [Simulator review](https://arxiv.org/html/2504.06245v1) · [HoloOcean HIL](https://arxiv.org/html/2511.07687v1) · [SMaRCSim](https://arxiv.org/html/2506.07781v1) · [Nodule DL eval](https://www.mdpi.com/2077-1312/13/2/344) · [YOLOv7-PMN](https://www.ncbi.nlm.nih.gov/pmc/articles/PMC11933300/) · [Hyperspectral nodules](https://www.mdpi.com/2077-1312/12/2/333)
