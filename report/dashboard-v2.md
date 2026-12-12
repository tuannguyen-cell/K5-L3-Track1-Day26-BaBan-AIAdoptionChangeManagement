# Dashboard Hành Động v2 · BaBan

**Sửa quy trình bàn giao trước khi thử Claude Code.** Nhóm cần xác định có bao nhiêu trong ba phần Day26 thực sự phải sửa sau bàn giao. Mốc quyết định đầu tiên là 19/12/2026. [Đọc memo](decision-memo.md).

[Nguồn chẩn đoán](01-diagnosis.md) · [Quy trình](02-workflow.md) · [Cách đo](03-measurement.md)

## Phạm vi và triệu chứng

Nhóm BaBan gồm ba học viên cùng làm lab trên một fork. Nhóm chọn **Claude Code** để thử hỗ trợ soạn Markdown và rà chéo. Mục tiêu là giảm phần nội dung phải sửa khi ghép, đồng thời giữ chất lượng theo rubric và nộp đúng hạn. Day26 là ca quan sát trước thử nghiệm. Nhóm trưởng dùng Codex, Hiệp dùng Antigravity, công cụ của Hùng chưa được xác nhận. Không quy lỗi trong bản nháp cho Claude Code khi chưa có bản sinh đầu tiên.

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

- **E1 · Day26, 12/12/2026, UTC+7.** Ở commit `c889177` (12:02), [bản workflow](02-workflow.md) đề xuất M1 cấp sản phẩm. Tới `86670c9` (12:13), [bản đo lường](03-measurement.md) đổi M1 sang workflow và thêm M4 cho đầu ra AI. Chạy `git show 86670c9:report/01-diagnosis.md` thấy bảng chung vẫn trống. Hai bản khi đó đều báo còn chờ đối chiếu. Đây là một lần lệch phiên bản trong repo, chưa biết nhóm đã thống nhất gì qua chat.
- **E2 · Day26, cùng bản 86670c9.** Đối chiếu dòng M1 với [rubric](../RUBRIC.md) gồm 13 tiêu chí. Bản đầu đã tự kiểm ghi 11/13 đủ 85%, trong khi 11 ÷ 13 = 84,62%. Cần ít nhất **12/13**. Hiệp đã sửa ở `09ded07`. Đây là một lỗi quy đổi kiểm lại được, chưa đủ để suy ra tỷ lệ lỗi của AI.
- **E3 · Day25, 11/12/2026.** Kiểm tra `git show --stat 5d05f0d` trên fork NhomFiveN thấy cả bốn file Markdown nhóm được sửa lúc 23:08, khoảng 51 phút trước hạn. Diff CP3 có đổi tiêu đề và rút gọn mô tả. CP2 được chính tác giả sửa ở `49e5247` sau `97eaa03`. Không mặc định cả bốn ca đều phải làm lại. Nhóm và đề khác Day26 nên chỉ dùng để kiểm tra giả thuyết dồn việc sát hạn.

## Khối A · Chẩn đoán và can thiệp

| Mã và điểm nghẽn | Nguyên nhân đề xuất và căn cứ | Khung phân tích và thay đổi | Người chịu trách nhiệm và dấu hiệu hoàn tất | Đo lại |
|---|---|---|---|---|
| A1 · Sẵn sàng, W1 → W2 phải thống nhất lại mã | E1 cho thấy thiếu một bản quy ước được cập nhật khi định nghĩa đổi. Người sau sửa đúng vẫn có thể để lại hai phiên bản cho người ghép. | Readiness Check. Mục tiêu giảm sửa đã rõ, điều kiện thiếu là bản chung có phiên bản, việc duy trì cần người cập nhật. Chốt W1/W2 và đơn vị ca trước phút 12, cập nhật A1/A2 ở phút 40 và M1–M4 trước phút 80. | Nhóm trưởng đẩy bảng lên main, Hùng giữ quy ước trong `CLAUDE.md` khi thử. Mỗi lượt bàn giao dẫn cùng phiên bản cho các mã đang dùng. | M3, M2, M4, M1 |
| A2 · Tin cậy, W1 → W2 phải tính lại ngưỡng | E2 cho thấy ghi tự kiểm chưa bảo đảm đã thử giá trị sát ngưỡng. Có thể chỉ là lỗi gõ. | Chuỗi kiểm soát tin cậy. Trước khi soạn, chốt mẫu số. Khi duyệt, tính lại một ca ngay dưới và một ca đạt ngưỡng. Sau bàn giao, QA độc lập kiểm lại trước khi ghép. | Người soạn ghi phép kiểm, Hiệp đối chiếu. Với M1 Day26, 11/13 phải trượt và 12/13 phải đạt. Nhóm trưởng chỉ nhận khi kết quả khớp. | M2, M1, M4 |

**Cách bác bỏ giả thuyết.** Hiệp phân loại lỗi sau mỗi lab. Nếu các bản dùng chung phiên bản vẫn lệch mã, kiểm lại cách diễn đạt định nghĩa A1. Nếu đã thử hai phía ngưỡng mà lỗi vẫn xuất hiện, so bản bàn giao với bản ghép để tìm lỗi sao chép ở W2 trước khi đổi cách kiểm W1.

**Quy ước mã dùng khi ghép.** M1 đo chất lượng bài cuối theo rubric, M2 đo phần phải sửa, M3 đo thời gian chốt phạm vi. Cả ba thuộc cấp workflow. M4 đo chất lượng bản Claude Code thô, thuộc cấp sản phẩm.

## Quy trình trước và sau can thiệp

| Luồng | Hiện tại | Đề xuất thử |
|---|---|---|
| W1 | Nhận file → tự diễn giải đề → soạn và tự rà → đẩy bản nháp, ghi phần còn chờ. | Nhận việc → lấy phiên bản chung A1 → Claude Code tạo nháp và đánh dấu chỗ thiếu nguồn → người soạn chấm bản thô trước khi sửa → kiểm A2 và bàn giao trước phút 80. |
| W2 | Nhận các phần → nhóm trưởng dò lệch mã, kiểm số và sửa khi tổng hợp → viết memo và nộp. | Claude Code liệt kê chỗ lệch, không tự sửa kết luận → nhóm trưởng phân loại trong phút 80–85 → Hiệp kiểm số phút 85–100 → người soạn sửa, nhóm trưởng duyệt, ghép và viết memo → kiểm link và nộp. |

### Kiểm soát và bàn giao

1. **Trước khi soạn.** Hùng giữ mẫu quy ước. Người soạn kiểm mã phiên bản và quyền chia sẻ, chỉ dùng dữ liệu ẩn danh. Khi chưa chốt mã, soạn trước phần mô tả. Nếu AI không phản hồi, dùng mẫu Markdown thủ công và ghi đúng công cụ.
2. **Khi có bản thô.** Người soạn ghi đạt/trượt từng mục trước khi sửa. Năm mục gồm không còn ô mẫu, mã khớp bảng chung, số có nguồn và phép tính đúng hoặc ghi “Chưa đo” kèm kế hoạch, không có dữ liệu định danh trái phép, đủ tiêu chí rubric được giao. Thiếu căn cứ thì bỏ nhận định hoặc ghi giả thuyết. Không đưa bản thô nhạy cảm lên Git.
3. **Bàn giao.** Sau khi sửa và kiểm lại, người soạn ghi “Đã kiểm” kèm giờ, gửi nhóm trưởng qua chat tên file, commit, phiên bản quy ước, công cụ, số và loại lỗi ban đầu, phần chưa đo. Nhóm trưởng phản hồi trong 5 phút. Nếu sai, trả đúng dòng cho tác giả sửa trong 10 phút. Thiếu bản lúc phút 80 thì nhắc một lần, tới phút 90 dùng bản an toàn gần nhất và ghi giới hạn.
4. **Sau bàn giao.** Hiệp tính lại các ngưỡng, báo nhóm trưởng trước phút 100. Nếu AI đưa số sai, chặn và đối chiếu nguồn. Quá hạn thì bỏ số chưa xác minh, ghi cách đo lại. Nhóm trưởng lưu loại sửa, người xử lý và kết quả kiểm. Lỗi lặp hai lab liên tiếp thì Hùng sửa quy ước trước buổi sau.

## Khối B · Đo lường

**M1–M4 đều chưa có baseline hoàn chỉnh.** Mọi ngưỡng dưới đây là đề xuất. Trước 19/12/2026, Hiệp kiểm tra ba phần 01–03 của **Day26** để lập baseline M1–M3. Chỉ Day26 được dùng làm mốc so sánh cho BaBan. Day25 là ví dụ tham khảo. M4 chỉ bắt đầu ghi ở lần thử đầu, dự kiến trước hoặc vào 11/01/2027.

### Cách đo lại

| Mã | Công thức và nguồn | Kỳ đo và người thực hiện |
|---|---|---|
| M1 · Workflow, chất lượng cuối | 100 × số tiêu chí “Đủ” / tổng tiêu chí rubric từng lab. Tách tự chấm và LMS. Không suy số tiêu chí từ tổng điểm. Day26 cần 12/13 để đạt ≥85%. | Hiệp ghi số đạt, tổng số, nguồn lúc phút 100–115 và cập nhật trong 3 ngày sau khi LMS trả kết quả. So cùng nguồn, lấy tỷ lệ gộp theo tổng tiêu chí của các lab tương đương. |
| M2 · Workflow, làm lại | 100 × số phần có người khác sửa số, mã, nguồn hoặc kết luận sau bàn giao / tổng phần được giao trong cùng nhóm đo. So commit bàn giao với bản ghép cả khi đổi file. Mỗi phần tính một lần. Loại sửa trình bày, tự sửa và thêm link thuần túy. | Trong 24 giờ sau hạn, Hiệp ghi file, vai trò giao và sửa, công cụ, commit, giờ, loại và số lần sửa. Thiếu mốc bàn giao thì chưa công bố tỷ lệ. Báo riêng số phần trả tác giả và số phần sửa trong giờ cuối để tránh che việc làm lại. |
| M3 · Workflow, chốt phạm vi | Số phút từ giờ bắt đầu lab đến commit đầu trên main đủ công cụ, nhóm, W1/W2, triệu chứng và đơn vị ca. Không chờ mã A và M. | Day26 có commit `86b26ba` lúc 12:20:26 UTC+7, chưa xác minh giờ bắt đầu. Nhóm trưởng ghi giờ bắt đầu và commit, Hiệp kiểm phút 20 và cuối buổi. Thiếu giờ ghi chưa rõ, hết buổi chưa chốt ghi không hoàn thành. Báo từng lab, từ 3 lab thêm trung vị và lớn nhất. |
| M4 · Sản phẩm, bản AI thô | 100 × số bản Claude Code đầu tiên đạt 5/5 / tổng bản Claude Code đầu tiên của các phần trong kỳ. Một bản mỗi phần trước sửa. Ghi thêm trung vị số lỗi mỗi bản. | Người soạn ghi 5 kết quả, số và loại lỗi trước phút 80. Hiệp tổng hợp phút 85–100 từ phiếu bàn giao. Không chấm ngược bản đã sửa, không tính Codex vào M4. |

Mẫu số bằng 0 ghi N/A. Công khai số thiếu quan sát, không coi là đạt. M2 báo riêng Claude Code và toàn nhóm, so cùng quy tắc trước/sau, cộng tử và mẫu qua các lab thay vì lấy trung bình tỷ lệ. Nếu không xác định được công cụ ở kỳ gốc, chỉ kết luận về quy trình chung. Chỉ xét mở rộng khi đủ dữ liệu đối chiếu.

### Mục tiêu và phản ứng sau từng lab

| Mã | Mục tiêu mở rộng | Khi chưa đạt |
|---|---|---|
| M1 | ≥85% và không giảm so với baseline cùng nguồn | Hiệp truy tiêu chí mất điểm. Dưới 70% thì nhóm trưởng tạm ngừng triển khai thêm để rà bài trước lab kế. |
| M2 | ≤25%, thấp hơn baseline, giảm tương đối ít nhất 50% nếu baseline >50%, không sửa nội dung trong giờ cuối và không có ca sửa ở lab gần nhất | Nhóm trưởng trả lỗi cho tác giả, Hùng cập nhật mục kiểm bị bỏ sót. Trên 50% hai lab liên tiếp thì tạm dừng cách ghép mới để chẩn đoán lại. |
| M3 | ≤12 phút ở mọi lab thử | Nhóm trưởng soạn sẵn bảng cho buổi sau. Nếu quá 20 phút hoặc không hoàn thành hai buổi liên tiếp, rút gọn bảng về các trường tính M3. |
| M4 | ≥80%, trung vị dưới 2 lỗi mỗi bản, không bịa số hoặc lộ định danh | Hùng sửa hướng dẫn. Dưới 50% hoặc tái diễn lỗi nghiêm trọng thì giới hạn AI ở dựng khung và rà chéo, người viết số liệu. |

## Luật quyết định và lộ trình

**Dừng được xét trước.** Khi có dữ liệu chia sẻ trái phép, dừng chia sẻ và xử lý theo [quy định](../RULES.md). Nếu lọt số bịa vào bài nộp hoặc M4 dưới 50% hai lab liên tiếp kèm lỗi bịa số tái diễn, nhóm trưởng dừng AI ở phần số liệu, chuyển sang soạn tay. Hiệp ghi sự cố, Hùng sửa quy tắc. Chỉ thử lại khi cả ba xác nhận đã xử lý trước lab kế tiếp.

**Ngày 19/12/2026.** Nhóm trưởng và Hiệp rà mẫu gốc. M2 ≤15% (0/3 phần Day26) trên mẫu đủ so sánh thì **Dừng** quy trình bổ sung vì ít ca cần sửa. Thiếu căn cứ thì **Sửa**, đo bổ sung. Nếu M2 >15% (ít nhất 1/3 phần), có dữ liệu đối chiếu và đủ điều kiện bảo mật thì cho thử hẹp với ba người để thu M4.

| Mốc | Điều kiện Tiếp tục và người quyết định | Nếu không qua |
|---|---|---|
| 30 ngày · 11/01/2027 | Hùng chuẩn bị quy ước, Hiệp tổng hợp ít nhất một lab thử. Nhóm trưởng duy trì thử nếu cả 3 phần đã kiểm, M3 ≤12 phút, M2 giảm và ≤25%, M1 tự chấm ≥85% và không giảm, M4 ≥70% (3/3 nếu có ba bản thô), trung vị dưới 2 lỗi và không sự cố. | Sửa đúng mục chưa đạt rồi đo lại ở lab kế. M4 từ 70% đến dưới 80% chỉ đủ duy trì thử, Hùng vẫn phải sửa hướng dẫn. |
| 60 ngày · 10/02/2027 | Hiệp đối chiếu từng lab, Hùng cập nhật kiểm soát. Nhóm trưởng giữ thử nếu đạt điều kiện ngày 30 và M4 ≥80%. | Sau hai vòng sửa, nếu M2 gộp >50% và đồng thời M1 không cải thiện hoặc ở mức dưới 70% thì dừng quy trình mới, trở lại ghép thủ công. Các trường hợp còn lại sửa và kiểm lại ngày 90. |
| 90 ngày · 12/03/2027 | Nhóm trưởng chỉ mở rộng sang dự án cuối khóa khi đạt cả bốn mục tiêu, không sự cố, có ít nhất 2 lab với kết quả LMS theo tiêu chí, ít nhất 6 phần có quan sát Claude Code và đủ người vận hành. Hiệp kiểm lại sau mốc dự án đầu tiên. | Áp dụng lại luật dừng ngày 60. Nếu chỉ thiếu cỡ mẫu hoặc điểm thật và đã đạt điều kiện duy trì thì tiếp tục thử hẹp, xét lại ở lab kế tiếp. |

Ngoài các trường hợp dừng và tiếp tục nêu trên, chọn **Sửa**. Ưu tiên an toàn, rồi M1, M4, M2, M3. Ví dụ, chốt sớm và ít phải sửa vẫn không đủ để mở rộng nếu chất lượng bài cuối giảm.

**Kiểm tra sát ngưỡng trước khi duyệt.** Với sáu phần, M2 có 1/6 = 16,67% đạt mức ≤25%, còn 2/6 = 33,33% trượt. Với M4 ngày 90, 4/6 = 66,67% trượt và 5/6 = 83,33% đạt. Đây là ví dụ thử công thức, chưa phải số đo.

## Nhật ký sửa khi ghép Day26

| Nguồn | Điều chỉnh trong bản tổng hợp | Trạng thái |
|---|---|---|
| 02 và 03 | Thống nhất M1 cấp workflow, thêm M4 cấp sản phẩm theo đề xuất của Hiệp. | Nhóm trưởng cần xác nhận phiên bản với hai tác giả. |
| 03, dòng M1 | Đổi ví dụ 11/13 thành 12/13 cho ngưỡng 85%. | Hiệp đã sửa và thử lại trong `09ded07`. Đây là tác giả tự sửa, không tính là ca bị người khác sửa. |

Hai dòng trên ghi thay đổi biên tập. Chưa tính vào M2 khi chưa xác nhận mốc bàn giao và công cụ của từng phần.
