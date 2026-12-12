# BaBan · Day26

**Nhóm trưởng** Nguyễn Văn Tuấn

## Thành viên

| STT | Họ và tên | MSSV | Vai trò | Phân công |
|---:|---|---|---|---|
| 1 | Nguyễn Văn Tuấn | 2A202604121 | Nhóm trưởng | Chẩn đoán, tổng hợp dashboard, viết memo và điều phối nộp bài |
| 2 | Đoàn Anh Hùng | 2A202603880 | Thiết kế quy trình | Phạm vi, W1/W2, kiểm soát, bàn giao và lộ trình |
| 3 | Nguyễn Quang Hiệp | 2A202603509 | Đo lường và QA | Nguồn dữ liệu, Khối B, luật quyết định và kiểm tra số liệu |

## INDIVIDUAL

### NguyenVanTuan-2A202604121

- **Công việc đã làm** Phân công ba phần, rà năm vùng, đối chiếu lịch sử Git và phát hiện sai số khi quy đổi 85% sang số tiêu chí. Chốt A1/A2, thống nhất M1–M4 rồi tổng hợp dashboard và memo.
- **Minh chứng** [Phân công](PHAN_CONG.md), [chẩn đoán](report/01-diagnosis.md) ở `86b26ba`, [dashboard](report/dashboard-v2.md) và [memo](report/decision-memo.md).
- **Điều đã học** Khi thấy bốn file cùng được sửa sát hạn, cần đọc nội dung thay đổi và xác định ai sửa sau bàn giao. Đếm file sẽ gộp cả chỉnh tiêu đề hoặc rút gọn câu vào số ca phải làm lại.

### DoanAnhHung-2A202603880

- **Công việc đã làm** Đề xuất tình huống, mô tả luồng soạn và ghép bài, thiết kế năm mục kiểm tra, cách xử lý ngoại lệ và lộ trình 30–60–90 ngày.
- **Minh chứng** [Phạm vi và workflow](report/02-workflow.md) ở `c889177`.
- **Điều đã học** Chờ Hùng tự ghi nhận sau khi rà lại hai luồng công việc.

### NguyenQuangHiep-2A202603509

- **Công việc đã làm** Xác định đơn vị quan sát, phân loại công cụ, tách ba tầng đầu ra, xây dựng M1–M4 và luật quyết định. Sau rà chéo, sửa phép quy đổi M1, tách ngưỡng M4 theo mốc và giới hạn baseline ở Day26.
- **Minh chứng** [Khối B và luật quyết định](report/03-measurement.md) ở `86670c9` và `09ded07`.
- **Điều đã học** Cần tách chất lượng bản AI thô (M4), phần phải sửa khi ghép (M2) và kết quả cuối (M1). Thử giá trị hai phía sát ngưỡng trước khi bàn giao giúp tránh nhầm giữa 11/13 và 12/13.
