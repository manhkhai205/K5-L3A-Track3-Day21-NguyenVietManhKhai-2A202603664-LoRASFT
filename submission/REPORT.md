# LAB 21 · Báo cáo (1 trang)

Nhóm: Nguyễn Viết Mạnh Khải (cá nhân) · Máy: Colab T4 GPU (CP1–CP3 trên T4; CP4 llama-server chạy trên CPU của Colab) · Adapter: live do cá nhân train
Đường: LogiX (mặc định) · Model: Qwen/Qwen3-0.6B
Repo: K5-L3A-Track3-Day21-NguyenVietManhKhai-2A202603664-LoRASFT · Thành viên và đóng góp: xem `TEAM.md`
Link adapter / GGUF: https://drive.google.com/drive/folders/1BEaXFovcbu3B1KlFtHRk50GVEH8fAoG-?usp=sharing · Công cụ AI đã dùng: Antigravity (Gemini) — hỗ trợ tạo notebook Colab, xử lý lỗi OOM/disconnect và kiểm tra verify.py

## 1 · Mask audit
Trên dòng mẫu `A-0002` (decision 3/4), chỉ **37 / 1,194 token (3.1%)** ở quyết định cuối `<tool_call>…</tool_call><|im_end|>` mang loss; toàn bộ system prompt, câu hỏi user, lịch sử trước đó, `<tool_response>` và `<think>\n\n</think>` rỗng đều bị loại (`tool results supervised = False`). Lý do là `<tool_response>` là quan sát từ database chứ không phải đầu ra của model (train lên nó sẽ khiến model tự bịa kết quả tool), đồng thời tách mỗi quyết định thành một dòng để đảm bảo `prompt_alignment_ok = True` (so với chỉ 1/4 lượt khớp prefix khi render cả trajectory).

## 2 · Train
Config: r = 16, α = 32, target_modules = all-linear, lr = 2e-4, epochs = 1 (effective_batch = 8, fp16 trên Tesla T4; 10,092,544 / 606,142,464 tham số train = 1.67%) · rows: 1,040 (từ pool 1,058 → 782 PASS → 727 sau dedupe; split theo `task_id` 360 train / 60 dev, 0 leak; 34,400 / 1,118,648 token mang loss = 3.08%) · thời gian: 11.5 phút (692.4s, 130 steps).
Training loss giảm từ 0.6455 (step 5) xuống 0.0052 (step 130), cho thấy adapter khớp tốt định dạng/quyết định trên tập train, nhưng không dùng loss để kết luận hay chọn model vì loss không phản ánh lỗi gọi sai luật vận hành, thiếu grounded lookup hoặc hỏng tổng quát hoá trên dev.

## 3 · Base vs adapted trên cùng dev task / benchmark item IDs (k = 3, tất cả run đều `live`)

| | prompt | pass^k | tokens / solved |
|---|---|---|---|
| base (prompt tốt nhất) | few (4 ví dụ; `zero` chỉ đạt 0.07, 16,631 tok/solved) | 0.27 | 13,283 |
| adapted | zero | 0.98 | 3,434 |
| regression: contract B (SQL) | base (few) → adapted (few) | 0.17 → 0.35 | 1,816 → 1,250 |

Kết luận: LoRA SFT thắng áp đảo prompt mạnh nhất của base (`few`-shot) trên contract A (`pass^k` tăng từ **0.27 → 0.98**, tức 59/60 task PASS cả 3/3 lượt; `pass^1` tăng từ 0.30 → 0.99; chỉ trượt 2/3 lượt ở `A-0346` do thiếu `create_ticket`). Đổi lại lượng token tiêu thụ giảm **3.87×** (`13,283 → 3,434` tokens/solved) do prompt không còn 4 ví dụ (`1,920 → 1,056` prompt tokens/call) và không tốn token cho lượt hỏng. Trên contract B (SQL, không train), không có regression mà `pass^k` tăng từ **0.17 → 0.35** (`delta = +0.18`) nhờ kỷ luật output tăng mạnh (`format` từ 0.68 → 0.98, bỏ toàn bộ 58 lỗi thiếu đúng một khối ```` ```sql ````), dù vẫn còn lỗi logic truy vấn SQL.

## 4 · Export (30 dev task đầu, k = 3, `live`)
| file | MB | pass^k |
|---|---|---|
| trước export (HF · cùng 30 task) | — | 1.00 |
| n21-f16.gguf | 1198.2 | 1.00 |
| n21-Q8_0.gguf | 639.4 | 0.97 |
| n21-Q4_K_M.gguf | 396.7 | 1.00 |

Export sang GGUF và lượng tử hoá xuống `Q4_K_M` (396.7 MB, nhỏ hơn ~3× so với `f16`) không làm mất năng lực: `n21-f16.gguf` và `n21-Q4_K_M.gguf` giữ nguyên `pass^k = 1.00`, còn `n21-Q8_0.gguf` đạt `0.97` (`pass^1 = 0.9889`, chỉ trượt 1/90 lượt ở `A-0044` do nhiễu sampling ở `temperature = 0.7`). Chat template nằm đầy đủ trong file GGUF (`template_in_gguf = true`), giữ đúng `same_task_ids = true` và có gửi `enable_thinking=false` (`template_kwargs_sent = true`).

## 5 · Điều chúng tôi chưa chắc
Phép đo chỉ chạy trên 1 seed (`seed = 21`) và 1 cấu hình LoRA cố định trên bộ dữ liệu synthetic LogiX-VN (60 dev task cho CP3, slice 30 task đầu cho CP4, `k = 3`, `temperature = 0.7`); base chưa chạy `many`-shot (12 ví dụ) và CP3 chạy `--batch 4` để tránh CUDA OOM trên T4. Ở CP4, `llama-server` thực tế chạy trên CPU của Colab (~30–37 phút mỗi file) nên không kịp chạy thêm thử nghiệm bonus `--no-template-kwargs` trước hạn nộp.
