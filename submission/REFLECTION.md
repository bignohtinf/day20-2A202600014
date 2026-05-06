# Reflection — Lab 20 (Personal Report)

**Họ Tên:** _Chu Thành Thông_
**Cohort:** _A20_
**Ngày submit:** _2026-05-06_

---

## 1. Hardware spec (từ `00-setup/detect-hardware.py`)

- **OS:** Windows 11
- **CPU:** Intel (16 logical cores)
- **Cores:** 16 physical
- **CPU extensions:** AVX2
- **RAM:** 16 GB
- **Accelerator:** NVIDIA GeForce RTX 4060 Laptop GPU (8GB VRAM)
- **llama.cpp backend đã chọn:** CUDA
- **Recommended model tier:** TinyLlama-1.1B (Q4_K_M)

**Setup story** (≤ 80 chữ): 
Cài đặt trực tiếp trên Windows dùng llama-cpp-python với CUDA backend. Cần cấu hình `--n_gpu_layers 99` để tận dụng tối đa sức mạnh của RTX 4060. Đã cập nhật các script bench/load test sang port 8081 để khớp với cấu hình server đang chạy.

---

## 2. Track 01 — Quickstart numbers (từ `benchmarks/01-quickstart-results.md`)

| Model | Load (ms) | TTFT P50/P95 (ms) | TPOT P50/P95 (ms) | E2E P50/P95/P99 (ms) | Decode rate (tok/s) |
|---|--:|--:|--:|--:|--:|
| (Q4_K_M) | 1157 | 23 / 128 | 5.7 / 6.0 | 371 / 500 / 543 | 175.5 |
| (Q2_K)   | 682 | 19 / 63 | 6.0 / 6.2 | 390 / 405 / 407 | 166.4 |

**Một quan sát** (≤ 50 chữ): 
Q4_K_M cho tốc độ cực tốt trên GPU CUDA (~175 tok/s). Dù Q2_K nhẹ hơn nhưng tốc độ decode thực tế không chênh lệch nhiều, thậm chí Q4 còn ổn định hơn. Nên ưu tiên Q4_K_M để có chất lượng phản hồi tốt nhất trên phần cứng này.

---

## 3. Track 02 — llama-server load test

| Concurrency | Total RPS | TTFB P50 (ms) | E2E P95 (ms) | E2E P99 (ms) | Failures |
|--:|--:|--:|--:|--:|--:|
| 10 | 2.01 | 3500 | 5100 | 5500 | 0 |
| 50 | 1.96 | 22000 | 25000 | 26000 | 0 |

**KV-cache observation**: Sử dụng llama-cpp-python server (FastAPI wrapper) nên không hỗ trợ endpoint /metrics để đo KV-cache tự động. Tuy nhiên, dựa trên độ trễ tăng vọt ở 50 users, có thể thấy hệ thống đã đạt ngưỡng bão hòa và các requests phải xếp hàng đợi xử lý.

---

## 4. Track 03 — Milestone integration

- **N16 (Cloud/IaC):** stub: localhost only
- **N17 (Data pipeline):** stub: in-memory dict
- **N18 (Lakehouse):** stub: SQLite
- **N19 (Vector + Feature Store):** stub: TOY_DOCS

**Nơi tốn nhiều ms nhất** trong pipeline (đo bằng `time.perf_counter` trong `pipeline.py`):

- embed: 0.1 ms (toy logic)
- retrieve: 0.1 ms
- llama-server: 3591.9 ms

**Reflection** (≤ 60 chữ): 
Bottleneck nằm hoàn toàn ở bước sinh văn bản (LLM decode). Tốc độ truy xuất và xử lý dữ liệu (retrieve) diễn ra gần như tức thì, trong khi model mất vài giây để hoàn thành câu trả lời, khớp với kỳ vọng về hệ thống phục vụ LLM trên máy đơn lẻ.

---

## 5. Bonus — The single change that mattered most

**Change:** Chuyển từ CPU Inference sang Full GPU Offloading với CUDA (`-ngl 99`).

**Before vs after**:
```
before (CPU estimate): ~12 tok/s
after (CUDA RTX 4060): 175.5 tok/s
speedup: ~14.6×
```

**Tại sao nó work**:
GPU RTX 4060 có băng thông bộ nhớ và số lượng nhân tính toán vượt trội so với CPU khi xử lý ma trận. Bằng cách đẩy toàn bộ layers của model lên VRAM, ta loại bỏ được độ trễ truyền tải dữ liệu giữa RAM và CPU, đồng thời tận dụng kiến trúc song song của CUDA để tăng tốc độ decode lên gấp hơn 14 lần.

---

## 6. Điều ngạc nhiên nhất
Ngạc nhiên nhất là dù tăng số lượng users lên gấp 5 lần (từ 10 lên 50), tổng Throughput (RPS) hầu như không đổi nhưng Latency lại tăng gấp gần 7 lần. Điều này minh họa rất rõ mô hình "hockey stick" trong latency taxonomy khi hệ thống bị quá tải.

---

## 7. Self-graded checklist

- [x] `hardware.json` đã commit
- [x] `models/active.json` đã commit
- [x] `benchmarks/01-quickstart-results.md` đã commit
- [x] `benchmarks/02-server-results.md` (hoặc CSV từ `record-metrics.py`) đã commit
- [x] Ít nhất 6 screenshots trong `submission/screenshots/` (xem `submission/screenshots/README.md`)
- [x] `make verify` exit 0 (chạy ngay trước khi push)
- [x] Repo trên GitHub ở chế độ **public**
- [x] Đã paste public repo URL vào VinUni LMS
