# BaBan · Chẩn đoán và quy ước chung

## Phạm vi và triệu chứng

Nhóm BaBan gồm ba học viên cùng làm lab trên một fork. Nhóm chọn **Claude Code** để thử hỗ trợ soạn Markdown và rà chéo. Mục tiêu là giảm phần nội dung phải sửa khi ghép, đồng thời giữ chất lượng theo rubric và nộp đúng hạn. Day26 là ca quan sát trước thử nghiệm. Nhóm trưởng dùng Codex để chuẩn bị bài này. Không quy lỗi trong bản nháp cho Claude Code khi chưa có bản sinh đầu tiên.

| Mã | Bắt đầu và đầu vào | Đầu ra và ranh giới |
|---|---|---|
| W1 · Soạn phần cá nhân | Người soạn nhận phân công, đọc đề, rubric, quy ước chung và bằng chứng được phép dùng. | Bàn giao một phần có mã commit cho nhóm trưởng. Không gồm bài cá nhân độc lập hoặc công việc ghép. |
| W2 · Ghép, kiểm tra và nộp | Nhóm trưởng nhận đủ bản bàn giao hoặc tới phút 80. Hiệp nhận các bảng cần kiểm. | Dashboard, memo và TEAM.md khớp nhau, link fork mở được và LMS xác nhận nộp trước 23:59 UTC+7. Không gồm chấm điểm hoặc sửa sau hạn. |

**Triệu chứng.** Khi ghép W2, nhóm trưởng phải đối chiếu và sửa lại định nghĩa chỉ số hoặc ngưỡng trong các phần đã ghi “Đã kiểm”. Đo riêng những lần sửa trong 60 phút trước hạn để kiểm tra liệu công việc có dồn về cuối buổi.

**Một ca** là một phần được giao cho một người trong một lab, nhận diện bằng lab, đường dẫn và mục. Hai phần cùng file chỉ tách khi đã phân công riêng từ đầu. Ghi công cụ thực dùng. Tách nhóm Claude Code, công cụ khác, chưa rõ và soạn tay. Không tính README, TEAM.md hay PDF xuất ra.

## Quét năm vùng

| Vùng | Tín hiệu và đánh giá | Cần kiểm thêm |
|---|---|---|
| Sẵn sàng | Có tín hiệu. Đã có phân công và ba mẫu, nhưng bảng chung còn trống khi hai bản nháp đã lên nhánh chính. | Có thỏa thuận ngoài Git không, cả ba có dùng được Claude Code trong buổi thử không? |
| Workflow | Có tín hiệu. Cùng mã M1 được xếp vào hai cấp khác nhau khi ghép. | Phân biệt thay đổi có chủ ý sau phản biện với lỗi hiểu sai quy ước. |
| Con người | Chưa đủ dữ liệu. Hai người đã ghi tự kiểm và nêu phần còn chờ nhau. | Hỏi từng người họ dựa vào bản quy ước nào. Chưa suy ra thiếu kỹ năng hay động lực. |
| Tin cậy | Có tín hiệu. Ví dụ quy đổi ngưỡng M1 sai dù đã ghi tự kiểm. | Kiểm phép tính trên bản AI thô và bản đã duyệt riêng để biết lỗi phát sinh ở đâu. |
| Đo lường | Có tín hiệu. Git lưu thời điểm và nội dung sửa, nhưng không ghi đủ giờ bắt đầu, công cụ và phiên bản AI thô. | Đối chiếu giờ lab, mốc bàn giao, nguồn điểm và các ca thiếu dữ liệu trước khi tính tỷ lệ. |

## Bằng chứng và cách kiểm lại

- **E1 · Day26, 12/12/2026, UTC+7.** Ở commit `c889177` (12:02), [bản workflow](02-workflow.md) đề xuất M1 cấp sản phẩm. Tới `86670c9` (12:13), [bản đo lường](03-measurement.md) đổi M1 sang workflow và thêm M4 cho đầu ra AI. Chạy `git show 86670c9:report/01-diagnosis.md` thấy bảng chung vẫn trống. Hai bản đều báo còn chờ đối chiếu. Đây là một lần lệch phiên bản trong repo, chưa biết nhóm đã thống nhất gì qua chat.
- **E2 · Day26, cùng bản 86670c9.** Đối chiếu dòng M1 với [rubric](../RUBRIC.md) gồm 13 tiêu chí. Bản đã tự kiểm ghi 11/13 đủ 85%, trong khi 11 ÷ 13 = 84,62%. Cần ít nhất **12/13**. Đây là một lỗi quy đổi kiểm lại được, chưa đủ để suy ra tỷ lệ lỗi của AI.
- **E3 · Day25, 11/12/2026.** Kiểm tra `git show --stat 5d05f0d` trên fork NhomFiveN thấy cả bốn file Markdown nhóm được sửa lúc 23:08, khoảng 51 phút trước hạn. Diff CP3 có đổi tiêu đề và rút gọn mô tả. CP2 được chính tác giả sửa ở `49e5247` sau `97eaa03`. Không mặc định cả bốn ca đều phải làm lại. Nhóm và đề khác Day26 nên chỉ dùng để kiểm tra giả thuyết dồn việc sát hạn.

## Khối A · Chẩn đoán và can thiệp

| Mã và điểm nghẽn | Nguyên nhân đề xuất và căn cứ | Khung phân tích và thay đổi | Người chịu trách nhiệm và dấu hiệu hoàn tất | Đo lại |
|---|---|---|---|---|
| A1 · Sẵn sàng, W1 → W2 phải thống nhất lại mã | E1 cho thấy thiếu một bản quy ước được cập nhật khi định nghĩa đổi. Người sau sửa đúng vẫn có thể để lại hai phiên bản cho người ghép. | Readiness Check. Mục tiêu giảm sửa đã rõ, điều kiện thiếu là bản chung có phiên bản, việc duy trì cần người cập nhật. Chốt W1/W2 và đơn vị ca trước phút 12, cập nhật A1/A2 ở phút 40 và M1–M4 trước phút 80. | Nhóm trưởng đẩy bảng lên main, Hùng giữ quy ước trong `CLAUDE.md` khi thử. Mỗi lượt bàn giao dẫn cùng phiên bản cho các mã đang dùng. | M3, M2, M4, M1 |
| A2 · Tin cậy, W1 → W2 phải tính lại ngưỡng | E2 cho thấy ghi tự kiểm chưa bảo đảm đã thử giá trị sát ngưỡng. Có thể chỉ là lỗi gõ. | Chuỗi kiểm soát tin cậy. Trước khi soạn, chốt mẫu số. Khi duyệt, tính lại một ca ngay dưới và một ca đạt ngưỡng. Sau bàn giao, QA độc lập kiểm lại trước khi ghép. | Người soạn ghi phép kiểm, Hiệp đối chiếu. Với M1 Day26, 11/13 phải trượt và 12/13 phải đạt. Nhóm trưởng chỉ nhận khi kết quả khớp. | M2, M1, M4 |

**Cách bác bỏ giả thuyết.** Hiệp phân loại lỗi sau mỗi lab. Nếu các bản dùng chung phiên bản vẫn lệch mã, kiểm lại cách diễn đạt định nghĩa A1. Nếu đã thử hai phía ngưỡng mà lỗi vẫn xuất hiện, so bản bàn giao với bản ghép để tìm lỗi sao chép ở W2 trước khi đổi cách kiểm W1.

**Quy ước mã dùng khi ghép.** M1 đo chất lượng bài cuối theo rubric, M2 đo phần phải sửa, M3 đo thời gian chốt phạm vi. Cả ba thuộc cấp workflow. M4 đo chất lượng bản Claude Code thô, thuộc cấp sản phẩm.

## Bàn giao để rà chéo

- Hùng đối chiếu A1/A2 với W1/W2, cập nhật M1 và M4 trong lộ trình. Phút 80–85 dành cho cả ba file, cần phân loại nhanh rồi chuyển phần kiểm số cho Hiệp.
- Hiệp kiểm lại phép tính M1, tách ngưỡng M4 để duy trì thử (≥70% ở ngày 30) và mở rộng (≥80% ở ngày 90). Xác định rõ khi nào thiếu mẫu chỉ chặn mở rộng.
- Nhóm trưởng xác nhận mốc bàn giao, công cụ thực dùng và nguồn bằng chứng với từng người. Chưa dùng số file thay đổi làm tỷ lệ M2.
