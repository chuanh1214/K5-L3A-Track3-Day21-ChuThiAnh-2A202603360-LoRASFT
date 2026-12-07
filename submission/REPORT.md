# LAB 21 · Báo cáo cá nhân

Họ và tên: Chử Thị Ánh · MSSV: 2A202603360 · Lớp: L3A.
Máy: Colab Tesla T4 · Adapter: live, do tôi tự train.
Đường: LogiX · Model: Qwen/Qwen3-0.6B.
Repo: K5-L3A-Track3-Day21-ChuThiAnh-2A202603360-LoRASFT · Đóng góp cá nhân: xem TEAM.md.
Link adapter: [Adapter trên Drive](https://drive.google.com/file/d/1w-o0fQHhcfmkkjXy_OxHnbE56hOokzsL/view?usp=sharing)
Link GGUF: [Các file GGUF trên Drive](https://drive.google.com/drive/folders/1ZeS-wbolxxKcGKX-EnR7N22hEDD3JHU2?usp=drive_link)
Công cụ AI đã dùng: ChatGPT/Codex hỗ trợ hướng dẫn, đọc lỗi và soạn bản nháp báo cáo.

## 1 · Mask audit

Ở dòng mẫu, 37/1.194 token được tính loss, tương ứng khoảng 3,1%.
Phần supervised là quyết định tool-call cuối cùng và token kết thúc.
Tool result bị loại khỏi loss vì đây là observation từ môi trường,
không phải nội dung model cần học cách tạo ra.
Kiểm tra prefix inference của dòng quyết định trả về True.

## 2 · Dữ liệu và huấn luyện

Tôi sử dụng dữ liệu LogiX có sẵn. Pipeline lọc trajectory theo verdict,
khử trùng và tạo một dòng cho mỗi quyết định. Dữ liệu được chia theo
`task_id`; các dòng thuộc cùng task nằm trong cùng một split.
Pipeline kiểm tra không có dev task IDs trong tập train.

Config: r=16, α=32, dropout=0,05, target modules=all-linear,
lr=2e-4, epochs=1, effective batch=8, max_length=1536, seed=21.
Huấn luyện trên Tesla T4 với FP16, 1.040 dòng, 130 bước,
thời gian 707,4 giây (khoảng 11,8 phút).
Tỷ lệ token được tính loss trên tập train là 3,08%.

Loss ở lần ghi log đầu là 0,6456 và lần cuối là 0,0039.
Tôi không dùng loss để kết luận adapter tốt hơn base;
kết luận chất lượng dựa vào đánh giá dev ở bước 3.

## 3 · Base vs adapted trên cùng dev task IDs (k=3)

Tôi đánh giá base với prompt zero và few, chọn few làm baseline
vì đạt pass^3 cao hơn. Adapter được đánh giá với prompt zero.
Hai bên sử dụng cùng task IDs và cùng k=3.

| Model | Prompt | pass^3 | tokens / solved |
|---|---|---|---|
| Base tốt nhất | few | 0.35 | 9880 |
| Adapted | zero | 0.95 | 3010 |
| Regression SQL | base few → adapted few | 0.20 → 0.35 | 1593 → 1222 |

Trên 20 dev task tool-call, adapter tăng 60 điểm phần trăm pass^3
so với prompt tốt nhất của base và giảm khoảng 69,5% tokens/solved.
SQL pass^3 tăng từ 20% lên 35%; tôi chưa quan sát thấy suy giảm SQL
trên tập đã đánh giá. Các run đều được đánh giá live.

## 4 · Export và đánh giá lại

| Model | Dung lượng (MB) | pass^3 trên 20 task chung |
|---|---|---|
| Trước export (HF) | — | 0.95 |
| n21-f16.gguf | 1198.2 | 1.00 |
| n21-Q8_0.gguf | 639.4 | 1.00 |
| n21-Q4_K_M.gguf | 396.7 | 0.75 |

GGUF có chat template. Bước 3 đánh giá 20 task, bước 4 đánh giá
30 task. Script gặp KeyError khi ghép báo cáo do task IDs không khớp.
Tôi sử dụng mã hỗ trợ để khôi phục export.json bằng cách tính lại
từ kết quả per_task đã lưu trên 20 task chung, k=3;
các file kết quả gốc được giữ nguyên.

F16 và Q8_0 không giảm điểm trong phép đo này.
Q4_K_M giảm 20 điểm phần trăm so với HF.

## 5 · Giới hạn và điều tôi chưa chắc

Phép so sánh cuối chỉ bao gồm 20 task mỗi contract, k=3 và một
cấu hình train với seed=21. Sinh có lấy mẫu nên chênh lệch
95% và 100% chưa đủ để kết luận GGUF tốt hơn HF một cách ổn định.
Tôi chưa đánh giá nhiều seed hoặc benchmark ngoài LogiX,
nên kết quả chưa đại diện cho mọi tình huống thực tế.
