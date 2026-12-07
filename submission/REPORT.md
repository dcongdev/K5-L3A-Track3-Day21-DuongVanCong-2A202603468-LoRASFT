# LAB 21 · Báo cáo (1 trang)

Nhóm: [điền tên thành viên] · Máy train: Colab T4 · Adapter: live, tự train
Đường: LogiX · Model: `Qwen/Qwen3-0.6B`
Repo: [điền tên repo theo SUBMISSION.md] · Thành viên và đóng góp: xem `TEAM.md`
Link adapter / GGUF: [điền link HF hoặc Drive]

## 1 · Mask audit
Ở quyết định 3/4 của task `A-0002`, mask `decision` tính loss trên lời gọi `assign_vehicle` và token kết thúc `<|im_end|>`, tổng cộng 37/1194 token (3,1%). Kết quả tra cứu và các lượt trước chỉ làm ngữ cảnh, vì dữ liệu quan sát do môi trường cung cấp. Prompt inference là prefix của dòng train ở quyết định được audit.

## 2 · Train
Pool LogiX có 1.058 trajectory. Sau khi lọc theo verdict PASS còn 782 trajectory và sau khi bỏ trùng còn 727 trajectory trên cả hai contract. Riêng contract tool-call tạo 1.040 dòng train, với 34.400/1.118.648 token được tính loss (3,08%). Kiểm tra theo `task_id` xác nhận các dòng này thuộc split train.

Cấu hình LoRA dùng `r=16`, `α=32`, target `all-linear`, learning rate `2e-4` và 1 epoch. Batch size là 1 với effective batch size 8. Run cập nhật 10.092.544 tham số, hoàn thành 130 bước trên 1.040 dòng trong 614,3 giây (10,2 phút).
Training loss giảm từ 0,6448 ở bước 5 xuống 0,0039 ở bước 130, cho thấy model khớp tốt hơn với các token đích trên tập train. Khả năng hoàn thành task được đánh giá riêng trên dev bằng checker ở CP3.

## 3 · Base vs adapted trên cùng dev task / benchmark item IDs (k = [số])

| | prompt | pass^k | tokens / solved |
|---|---|---|---|
| base (prompt tốt nhất) | [điền mode] | [số] | [số] |
| adapted | zero | [số] | [số] |
| regression: contract còn lại | base → adapted | [số] → [số] | |

Kết luận: [viết: train có thắng prompt mạnh nhất không, trên contract nào, đổi lại cái gì]

## 4 · Export
| file | MB | pass^k |
|---|---|---|
| trước export (HF) | — | [số] |
| [điền file] | [số] | [số] |

[viết 1–2 câu: export có làm mất gì không? template có nằm trong GGUF không?]

## 5 · Điều chúng tôi chưa chắc
[viết: giới hạn của phép đo: số task, k, một seed, máy khác nhau …]
