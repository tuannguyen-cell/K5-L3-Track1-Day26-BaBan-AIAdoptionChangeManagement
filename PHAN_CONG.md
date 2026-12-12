# BaBan · Phân công lab Day26

Mỗi người sửa file nháp riêng trên cùng fork. Nhóm trưởng giữ giờ, ghi các thống nhất chung và ghép bản nộp. Vai trò nhóm trưởng tạm giao cho người điều phối ban đầu.

| Người | File nháp | Công việc theo [rubric](RUBRIC.md) |
|---|---|---|
| Nhóm trưởng | [01-diagnosis.md](report/01-diagnosis.md) | Quét 5 vùng, bằng chứng, nguyên nhân, framework, ghép Khối A và viết memo (C1–C3, M1–M2, 35 điểm) |
| Hùng | [02-workflow.md](report/02-workflow.md) | Phạm vi, triệu chứng, AS-IS/TO-BE, can thiệp, kiểm soát, bàn giao và lộ trình (P1–P2, T1–T3, 40 điểm) |
| Hiệp | [03-measurement.md](report/03-measurement.md) | Nguồn dữ liệu, Khối B, ngưỡng quyết định và QA toàn bài (D1–D3, 25 điểm) |

## Lịch 120 phút

| Phút | Nhóm trưởng | Hùng | Hiệp |
|---|---|---|---|
| 0–12 | Ghi thống nhất vào đầu file 01 | Chốt cùng nhóm hai workflow W1, W2 và triệu chứng | Chốt cùng nhóm cách tính một ca và bằng chứng được phép dùng |
| 12–40 | Quét 5 vùng, tìm bằng chứng và chọn framework | Viết phạm vi và AS-IS | Rà nguồn, trường dữ liệu, cách lấy mẫu và chuẩn bị bảng đo |
| 40–43 | Chốt A1, A2 nếu có | Xác nhận bước cần đổi và hướng can thiệp | Xác nhận cách kiểm chứng thay đổi |
| 43–65 | Viết phần chẩn đoán Khối A | Viết TO-BE, kiểm soát, bàn giao | Đề xuất mã M1, M2…, công thức và ngưỡng |
| 65–80 | Chuẩn bị memo và danh sách nhóm | Lập lộ trình 30–60–90 ngày | Hoàn thiện Khối B và luật quyết định |
| 80–85 | Cùng rà từng A# | Đối chiếu can thiệp với W# | Xác nhận mỗi A# có M# và hành động |
| 85–100 | Ghép dashboard v2 | Thử ca chuẩn, thiếu dữ liệu và AI trả sai | Kiểm tra công thức, mẫu số, kỳ đo và ngưỡng |
| 100–115 | Viết memo theo dashboard | Phản biện tính khả thi và kiểm tra đường lui | Đối chiếu memo với dashboard và rubric |
| 115–120 | Đẩy bản cuối, nộp link fork lên LMS | Mở thử bản cuối trên GitHub | Kiểm tra link và checklist |

## Cách bàn giao

- Chạy `git pull --ff-only origin main` trước khi bắt đầu trên nhánh main. Mỗi người chỉ thêm file của mình vào commit. Sau khi commit, chạy `git pull --rebase origin main` rồi `git push origin main`.
- Chia sẻ ngay mã W#, A#, M# khi đã thống nhất. Đẩy bản nháp trước phút 80 để nhóm trưởng ghép bài. Sau phút 85, báo trực tiếp cho nhóm trưởng nếu sửa phần đã ghép.
- Khi thiếu bằng chứng, ghi giả thuyết và cách kiểm tra. Số chưa đo ghi **Chưa đo**, kèm người đo, cách đo và ngày dự kiến. Chỉ đưa dữ liệu đã ẩn danh và được phép chia sẻ lên repo.
- Mỗi người tự viết họ tên, MSSV, việc đã làm, minh chứng và điều đã học rồi gửi nhóm trưởng tổng hợp vào [TEAM.md](TEAM.md) để tránh cùng sửa một file.

## Ghép bản nộp

Nhóm trưởng ghép vào `report/dashboard-v2.md` theo thứ tự phạm vi và triệu chứng (02), quét 5 vùng (01), Khối A (01 và 02), workflow, kiểm soát và lộ trình (02), Khối B và luật quyết định (03).

Viết `report/decision-memo.md` theo [hướng dẫn memo](docs/06-memo-va-nop-bai.md), ghi cách dùng và kiểm tra AI ở cuối memo. Gắn link hai sản phẩm trong README, kiểm tra TEAM.md và [hướng dẫn nộp](SUBMISSION.md). Nộp một link fork trước 23:59 ngày làm lab (UTC+7).
