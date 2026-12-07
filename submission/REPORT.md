# LAB 21 · LoRA SFT trên Qwen3-0.6B

- **Sinh viên** — Dương Văn Công · MSSV 2A202603468 · Lớp L3A · Bài cá nhân
- **Thực nghiệm** — LogiX · `Qwen/Qwen3-0.6B` · Colab T4 · Adapter tự train (`live`)
- **Repo bài nộp** — `K5-L3A-Track3-Day21-DuongVanCong-2A202603468-LoRASFT`
- **Link adapter và GGUF** — [Tệp mô hình trên Hugging Face](https://huggingface.co/duongcong/lab21-qwen3-0.6b-logix/tree/main)

## 1 · Mask audit
Ở quyết định 3/4 của task `A-0002`, mask `decision` tính loss trên lời gọi `assign_vehicle` và token kết thúc `<|im_end|>`, tổng cộng 37/1194 token (3,1%). Kết quả tra cứu và các lượt trước chỉ làm ngữ cảnh, vì dữ liệu quan sát do môi trường cung cấp. Prompt inference là prefix của dòng train ở quyết định được audit.

## 2 · Train
Pool LogiX có 1.058 trajectory. Sau khi lọc theo verdict PASS còn 782 trajectory và sau khi bỏ trùng còn 727 trajectory trên cả hai contract. Riêng contract tool-call tạo 1.040 dòng train, với 34.400/1.118.648 token được tính loss (3,08%). Kiểm tra theo `task_id` xác nhận các dòng này thuộc split train.

Cấu hình LoRA dùng `r=16`, `α=32`, target `all-linear`, learning rate `2e-4` và 1 epoch. Batch size là 1 với effective batch size 8. Run cập nhật 10.092.544 tham số, hoàn thành 130 bước trên 1.040 dòng trong 614,3 giây (10,2 phút).
Training loss giảm từ 0,6448 ở bước 5 xuống 0,0039 ở bước 130, cho thấy model khớp tốt hơn với các token đích trên tập train. Khả năng hoàn thành task được đánh giá riêng trên dev bằng checker ở CP3.

## 3 · Base vs adapted trên cùng dev task IDs (k = 3)

Bộ dev dùng 20 task cho mỗi contract, 3 lượt mỗi task. Trong hai prompt của base, few-shot đạt `pass^3` 0.35 và zero-shot đạt 0.15 trên tool-call. Tất cả lượt đánh giá chạy trực tiếp trên Colab T4.

| | prompt | pass^k | tokens / solved |
|---|---|---|---|
| base (prompt tốt nhất) | few | 0.35 | 10.588 |
| adapted | zero | 1.00 | 3.052 |
| regression SQL: base → adapted | few cho cả hai | 0.15 → 0.25 | — |

Trên các task tool-call đã đo, adapter đạt `pass^3` cao hơn baseline few-shot 65 điểm phần trăm và dùng ít hơn 71,2% token trên mỗi lượt PASS. Trên các task SQL đã đo, `pass^3` tăng 10 điểm phần trăm khi cả hai model dùng cùng prompt few-shot.

## 4 · Export
| file | MB | pass^k |
|---|---|---|
| trước export (HF) | — | 1.00 |
| `n21-f16.gguf` | 1198,2 | 0.95 |
| `n21-Q8_0.gguf` | 639,4 | 0.95 |
| `n21-Q4_K_M.gguf` | 396,7 | 0.95 |

Trên cùng 20 task tool-call với 3 lượt mỗi task, cả ba bản GGUF giảm 5 điểm phần trăm so với HF. GGUF chứa chat template, và Q4_K_M có dung lượng nhỏ nhất trong ba bản với cùng `pass^3` quan sát được.

## 5 · Giới hạn đánh giá
Mỗi contract được đo trên 20 task dev với 3 lượt mỗi task, nên kết quả chỉ phản ánh tập con đã chạy. F16 và hai bản quantize có cùng điểm tổng hợp, nên phép đo chưa cho biết quantization ảnh hưởng thế nào đến từng task.
