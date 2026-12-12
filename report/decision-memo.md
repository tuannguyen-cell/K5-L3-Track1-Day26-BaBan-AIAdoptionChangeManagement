# Memo quyết định · BaBan · 12/12/2026

**Sửa cách bàn giao trước khi thử Claude Code.** Nhóm chưa có số đo để kết luận công cụ làm giảm việc sửa bài. Đến 19/12, nhóm trưởng sẽ quyết định có thử quy trình mới hay không dựa trên ba phần Day26.

Khi ghép bài, nhóm trưởng gặp hai cách hiểu M1. Bản quy ước chung còn trống ở commit `86670c9` (A1). Cùng phiên bản ấy, bản đo lường đã qua tự kiểm vẫn coi 11/13 là đạt 85% (A2). Hiệp đã sửa thành 12/13 ở `09ded07`. Lần tự sửa này không tính vào M2. Những dấu vết đó cho thấy cần kiểm tra khâu bàn giao, chưa xác định được lỗi đến từ AI.

Theo Readiness Check, nhóm trưởng sẽ đưa phạm vi và đơn vị ca lên nhánh chính trong 12 phút đầu, sau đó cập nhật mã theo từng mốc. Theo chuỗi kiểm soát tin cậy, người soạn thử hai giá trị sát ngưỡng, Hiệp tính lại độc lập và trả lỗi cho tác giả trước khi ghép.

**Việc tiếp theo.** Trước 19/12/2026, Hiệp đối chiếu từng bản bàn giao với bản cuối. Nếu không phần nào bị người khác sửa nội dung chính (M2 = 0/3), dừng đề xuất thêm bước kiểm. Nếu có ít nhất một phần, đủ dữ liệu và bảo đảm quyền chia sẻ, Hùng chuẩn bị mẫu kiểm để thử trong nhóm. Thiếu dấu vết thì đo bổ sung.

Ngày 30, M4 cần đạt ít nhất 70% để duy trì thử cùng các điều kiện trong [dashboard](dashboard-v2.md). Ngày 90 chỉ mở rộng khi có ít nhất hai lab, sáu ca và điểm LMS xác nhận. M1 phải đạt ít nhất 85% và không giảm, M2 giảm còn tối đa 25%, M3 không quá 12 phút mỗi lab, M4 ít nhất 80%. Vi phạm bảo mật buộc dừng ngay dù bài hoàn thành nhanh hơn.

## Sử dụng AI

Nhóm trưởng dùng Codex để phân công, soạn chẩn đoán và tổng hợp dashboard, memo. Bản tổng hợp giữ hai giả thuyết A1/A2, đối chiếu lịch sử Git và loại số file thay đổi ở Day25 khỏi phép tính M2. Hiệp dùng Antigravity rà cấu trúc và mã chỉ số, giữ bốn chỉ số, sửa phép quy đổi M1 và thử hai phía ngưỡng M1, M2, M4. Phần khai báo của Hùng đang chờ xác nhận.
