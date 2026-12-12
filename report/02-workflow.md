# Nháp Hùng · Phạm vi và workflow

[Thống nhất chung](01-diagnosis.md) · [Phạm vi](../docs/02-khoa-pham-vi.md) · [Can thiệp](../docs/04-thiet-ke-can-thiep.md)

> **Trạng thái:** nhóm chưa chốt tình huống ở phút 12, nên Hùng đề xuất tình huống dưới đây và nhóm đồng ý chọn nó. Nhóm trưởng chép mục "Đề xuất thống nhất chung" sang bảng đầu [file 01](01-diagnosis.md). A1, A2 là giả thuyết nguyên nhân để nhóm trưởng xác nhận hoặc sửa ở phút 40. M1–M3 là gợi ý để Hiệp chốt công thức và ngưỡng trong [file 03](03-measurement.md).

## Đề xuất thống nhất chung

| Nội dung | Đề xuất |
|---|---|
| Công cụ AI và chức năng | **Claude Code** (tab Code trong ứng dụng Claude desktop). Chức năng dùng: đọc đề, rubric và repo của nhóm, soạn nháp Markdown, đối chiếu chéo giữa các file. |
| Nhóm người dùng và mục tiêu | Ba thành viên nhóm BaBan (học viên K5 · L3 · Track 1) khi làm lab nhóm trên một fork chung. Mục tiêu là nộp đúng hạn một bài đạt rubric, trong đó phần nháp của mỗi người ghép được vào bài mà nhóm trưởng không phải viết lại. |
| W1 | Soạn phần nháp cá nhân có Claude Code hỗ trợ, đẩy lên `main` |
| W2 | Ghép phần nháp, QA và nộp bản cuối |
| Triệu chứng quan sát được ở bước nào | Bước ghép của W2: nhóm trưởng sửa lại nội dung các phần nháp đã được đánh dấu "hoàn thiện", sát giờ nộp |
| Đơn vị quan sát, quy tắc tính và loại ca | Một **phần nháp**: một file hoặc một mục được giao cho đúng một người trong một lab nhóm (xem quy tắc tính ở dưới) |
| Bằng chứng có thể chia sẻ | Lịch sử git công khai của các fork lab nhóm trước. Chỉ trích vai trò, giờ commit, mã commit và số dòng đổi, không trích nội dung cá nhân |

## Phạm vi và triệu chứng

**Công cụ:** Claude Code. Trong lab Day25, nhóm dùng ba trợ lý AI (Codex, Gemini, Claude Code, theo bảng khai AI trong TEAM.md của fork Day25). Bài này chỉ phân tích và thử can thiệp với Claude Code. Phần nháp soạn bằng công cụ khác vẫn được đếm trong số đo ở W2, nhưng ghi rõ công cụ để tách khi phân tích.

**Người dùng và người liên quan:**

| Vai trò | Ai | Liên quan thế nào |
|---|---|---|
| Người dùng chính | Người soạn phần nháp (cả ba thành viên) | Dùng Claude Code soạn phần được giao trong W1 |
| Người nhận đầu ra | Nhóm trưởng | Nhận phần nháp, ghép vào `dashboard-v2.md` và `decision-memo.md` trong W2 |
| Người kiểm số liệu | Hiệp (QA theo [phân công](../PHAN_CONG.md)) | Kiểm công thức, mẫu số, kỳ đo, ngưỡng ở phút 85–100 |
| Người quyết định cuối | Nhóm trưởng | Quyết định nộp và nộp link fork lên LMS |

**Triệu chứng:** ở bước ghép (W2), nhóm trưởng sửa lại nội dung các phần nháp mà người soạn đã commit là "hoàn thiện", và việc này dồn vào giờ cuối trước hạn 23:59. Dấu hiệu nhìn được trong git log: sau commit cuối của người soạn, có commit của người khác đổi nội dung chính của phần đó (số liệu, mã tham chiếu, kết luận), không chỉ đổi định dạng.

**Quan sát ban đầu (chưa phải baseline):**

| Nguồn | Điều thấy được | Giới hạn |
|---|---|---|
| Fork Day25 của nhóm, commit `5d05f0d` lúc 23:08 ngày 11/12 | Commit chốt bài của nhóm trưởng đổi cả **4/4** file bài nhóm (`01`–`04` trong `report/team/`), tổng 87 dòng thêm và 97 dòng xóa, **51 phút** trước hạn 23:59. Ví dụ: phần CP3 được commit "hoàn thiện" lúc 20:12 (`d49368b`), đến 23:08 bị đổi 29 dòng thêm, 34 dòng xóa. | Một lab, 4 phần. Chưa đọc từng diff để tách sửa nội dung với rút gọn câu chữ. |
| Fork Day25, commit `97eaa03` lúc 22:32 → `49e5247` lúc 22:40 | Phần CP2 commit "Complete" xong, 8 phút sau phải sửa số liệu dẫn từ Day24 (cách diễn đạt kịch bản xấu, thời gian hoàn vốn) và bổ sung nguồn trích. | Người soạn tự sửa, chưa rõ lỗi do AI soạn hay do người chép số. |
| Fork Day13 (L3B), commit `0df4ea8` lúc 21:48 | Người QA sửa "simulated labels, A4/scope refs, and stop-rule count" trong hai file nhóm sau khi các phần được nộp lúc 17:28–17:41. | Nhóm khác thành phần; chỉ dùng làm tín hiệu cùng loại lỗi: mã tham chiếu và số đếm lệch. |
| Repo Day26 này, lúc viết nháp | Bảng "Thống nhất chung" trong file 01 vẫn trống sau phút 12, trong khi file 02 và 03 cần mã W#, A#, M# từ bảng đó. | Quan sát trong buổi, không phải số đo. |

**Một ca được tính thế nào:**

- **Ca** = một phần nháp giao cho một người trong một lab nhóm. Mẫu số = số phần nháp được giao trong lab đó.
- **Ca phải sửa khi ghép** = sau commit cuối của người soạn, có commit của người khác đổi số liệu, mã W#/A#/M#, nguồn hoặc kết luận của phần đó.
- **Không tính là sửa:** đổi định dạng, thêm link, sửa chính tả, thêm file PDF xuất ra, sửa TEAM.md.
- **Loại khỏi mẫu:** phần không giao cho riêng ai (README, TEAM.md); phần người soạn không dùng AI (ghi riêng để so sánh).
- **Ca trùng:** một phần bị sửa nhiều lần vẫn tính một ca; ghi thêm số lần sửa ở cột ghi chú.

| Mã và tên | Bắt đầu, người nhận | Đầu vào và nguồn | Đầu ra, người nhận và tiêu chuẩn hoàn thành | Ngoài phạm vi |
|---|---|---|---|---|
| W1 · Soạn phần nháp cá nhân có Claude Code hỗ trợ | Bắt đầu khi bảng [phân công](../PHAN_CONG.md) giao file nháp và nhóm chốt bảng thống nhất chung (mốc phút 12). Người nhận việc: người được giao file. | Đề và hướng dẫn trong `docs/`, [rubric](../RUBRIC.md), bảng thống nhất chung trong file 01, bằng chứng đã ẩn danh được phép dùng. Claude Code chỉ đọc repo và dữ liệu đã ẩn danh. | File nháp `report/0X-*.md` đẩy lên `main` trước phút 80. Người nhận: nhóm trưởng. **Xong khi:** qua 5 mục kiểm tra trước khi bàn giao (mục Kiểm soát), có dòng "Đã kiểm" cuối file và đã nhắn nhóm trưởng. | Phần nháp của lab cá nhân; nội dung ngoài file được giao; soạn trực tiếp vào `dashboard-v2.md`. |
| W2 · Ghép phần nháp, QA và nộp | Bắt đầu khi nhóm trưởng nhận đủ tin nhắn bàn giao của W1, hoặc khi đến phút 80. Người nhận việc: nhóm trưởng; Hiệp QA số liệu. | Các file nháp 01–03 trên `main`, [hướng dẫn memo](../docs/06-memo-va-nop-bai.md), [checklist nộp](../SUBMISSION.md). | `report/dashboard-v2.md`, `report/decision-memo.md`, TEAM.md đầy đủ; link fork nộp trên LMS trước 23:59. **Xong khi:** qua checklist trong rubric, memo khớp dashboard và link mở được. | Chấm điểm của giảng viên; sửa sau hạn; nội dung kỹ thuật của tình huống trong bài (đó là việc của W1). |

## Workflow và can thiệp

Hai luồng giữ cùng điểm bắt đầu và điểm kết thúc để so trước/sau theo cùng đơn vị "phần nháp".

**AS-IS · cách nhóm đang làm (theo git log Day25 và buổi Day26):**

```mermaid
flowchart LR
    A["Phân công file nháp"] --> B["Mỗi người mở AI riêng,<br/>tự giải thích đề"]
    B --> C["AI soạn nháp,<br/>người soạn đọc lướt"]
    C --> D["Commit 'hoàn thiện'<br/>giờ khác nhau"]
    D --> E["Nhóm trưởng ghép,<br/>phát hiện lệch mã, số, nguồn"]
    E --> F["Nhóm trưởng tự viết lại<br/>sát hạn"]
    F --> G["Nộp"]
```

**TO-BE · cách làm mới:**

```mermaid
flowchart LR
    A["Phân công file nháp"] --> S["Bước 0: chốt bảng thống nhất<br/>+ quy ước trong CLAUDE.md (A1)"]
    S --> B["Claude Code soạn từ bảng thống nhất,<br/>gắn nguồn sau mỗi số"]
    B --> K{"Người soạn kiểm 5 mục<br/>trước khi bàn giao (A2)"}
    K -- "Đạt" --> H["Push + nhắn bàn giao<br/>trước phút 80"]
    K -- "Thiếu căn cứ" --> X["Ghi 'Chưa đo' + kế hoạch đo"] --> H
    H --> E{"Nhóm trưởng kiểm cổng<br/>phút 80–85"}
    E -- "Đạt" --> Q["Hiệp QA số liệu<br/>phút 85–100"] --> G["Ghép, memo, nộp"]
    E -- "Không đạt" --> R["Trả người soạn,<br/>hạn sửa 10 phút"] --> E
```

| W# | AS-IS theo từng bước | TO-BE và bước đổi theo A# | AI hỗ trợ gì, ai duyệt | Người phụ trách và điều kiện hoàn thành |
|---|---|---|---|---|
| W1 | 1. Nhận file nháp theo phân công. 2. Mỗi người mở trợ lý AI riêng (Day25 có 3 công cụ khác nhau), tự giải thích đề và tự đặt mã W#/A#/M#. 3. AI soạn nháp; người soạn đọc lướt rồi chỉnh câu chữ. 4. Commit "hoàn thiện", không có tiêu chuẩn chung về thế nào là xong, không báo ai. | **Đổi bước 2 (A1):** bước 0 mới: nhóm trưởng chốt bảng thống nhất chung trong file 01 và đẩy lên `main` trước phút 12. Một file `CLAUDE.md` ở gốc repo ghi quy ước nhóm (mã W#/A#/M#, đơn vị ca, quy tắc "Chưa đo", chỉ sửa file của mình); Claude Code tự đọc file này mỗi phiên. Người soạn `git pull` trước khi mở Claude Code. **Đổi bước 4 (A2):** chèn bước kiểm 5 mục trước khi bàn giao và tin nhắn bàn giao có cấu trúc (mục Kiểm soát). | Claude Code soạn nháp từ bảng thống nhất, gắn `[nguồn: …]` sau mỗi số và liệt kê chỗ chưa chắc ở cuối file. **Người soạn duyệt** từng số, từng mã trước khi push. Claude Code không tự đặt mã mới và không điền số không có nguồn. | **Người soạn** của từng file. Xong khi qua 5 mục kiểm tra, có dòng "Đã kiểm: <người>, <giờ>" cuối file và đã gửi tin nhắn bàn giao. Hùng giữ mẫu kiểm tra và `CLAUDE.md`. |
| W2 | 1. Nhóm trưởng chờ các phần đến vào giờ khác nhau (Day25: 18:42 đến 22:44). 2. Ghép và tự phát hiện lệch mã, số, nguồn. 3. Tự viết lại phần lệch (Day25: đổi cả 4/4 file lúc 23:08). 4. Nộp. | **Đổi bước 2–3 (A2):** nhóm trưởng kiểm cổng 5 phút cho mỗi file ở phút 80–85. Không đạt thì **trả lại người soạn** với dòng lỗi cụ thể thay vì tự viết lại. Hiệp QA số liệu, mẫu số và ngưỡng ở phút 85–100. Nhóm trưởng chỉ sửa câu chữ khi ghép, không đổi số hoặc kết luận nếu chưa báo người soạn. | Claude Code đối chiếu chéo ba file: liệt kê mã W#/A#/M# bị lệch, số không có nguồn, ô còn trống. **Nhóm trưởng duyệt** danh sách và giao sửa; AI không tự sửa số hoặc kết luận. | **Nhóm trưởng**. Xong khi checklist rubric đạt đủ, memo khớp dashboard và link fork mở được trước 23:59. Hiệp ký xác nhận QA số liệu trong file 03. |

## Kiểm soát và bàn giao

**Kiểm soát ở ba thời điểm:**

| Thời điểm | Kiểm soát | Người phụ trách | Dấu hiệu theo dõi |
|---|---|---|---|
| Trước khi Claude Code xử lý | Bảng thống nhất chung đã có trên `main`; `CLAUDE.md` đúng phiên bản. Chỉ đưa vào dữ liệu đã ẩn danh; không dán tên người, email, dữ liệu thô. Chưa có bảng thống nhất thì **không bắt đầu soạn phần có mã**: soạn trước phần mô tả và để trống mã. | Nhóm trưởng (bảng), Hùng (`CLAUDE.md`), người soạn (dữ liệu đầu vào) | Commit bảng thống nhất trước phút 12; `git pull` trước phiên soạn |
| Khi có đầu ra AI | Người soạn chạy **5 mục kiểm tra trước khi bàn giao**: (1) không còn ô trống hay chữ "điền" mẫu (lệnh kiểm ở dưới bảng); (2) mã W#/A#/M# đều có trong bảng thống nhất; (3) mỗi số có nguồn kiểm được hoặc ghi **Chưa đo** kèm người đo, cách đo, ngày dự kiến; (4) không có dữ liệu định danh; (5) đối chiếu đúng các dòng rubric của mình. Câu nghe hợp lý nhưng không có nguồn thì **chặn**: xóa hoặc ghi thành giả thuyết kèm cách kiểm. | Người soạn | Dòng "Đã kiểm" cuối file; số mục không đạt khi nhóm trưởng kiểm cổng |
| Sau khi dùng đầu ra | Nhóm trưởng kiểm cổng ở phút 80–85; Hiệp QA số liệu ở phút 85–100. Lỗi phát hiện sau ghép được ghi một dòng vào "Nhật ký sửa khi ghép" cuối `dashboard-v2.md` (file, loại lỗi, ai sửa). Một loại lỗi lặp lại ở hai lab liên tiếp thì Hùng thêm quy tắc chặn vào `CLAUDE.md` và mục kiểm tra. | Nhóm trưởng, Hiệp, Hùng | Số dòng trong nhật ký sửa; loại lỗi lặp lại |

Lệnh kiểm mục (1), chạy trong Git Bash ở thư mục repo; không in ra dòng nào là đạt:

```bash
grep -nE '\[điền\]|\| *\|' report/0X-*.md
```

**Bàn giao W1 → W2:**

- **Khi nào:** ngay sau khi qua 5 mục kiểm tra, chậm nhất phút 80.
- **Người gửi → người nhận:** người soạn → nhóm trưởng. Kênh: nhóm chat của lab.
- **Thông tin tối thiểu:** tên file và mã commit; mã W#/A#/M# đã dùng; danh sách chỗ ghi "Chưa đo" hoặc giả thuyết; điều người soạn chưa chắc.
- **Hạn phản hồi:** nhóm trưởng trả lời "nhận" hoặc "trả lại + dòng lỗi" trong 5 phút. Người soạn sửa xong trong 10 phút.

**Ngoại lệ và đường lui:**

| Ngoại lệ | Điều kiện chuyển | Người gửi → nhận | Xử lý | Khi quá hạn hoặc AI sai |
|---|---|---|---|---|
| Thiếu bằng chứng | Không có nguồn cho một số hoặc một nhận định | Người soạn → nhóm trưởng (ghi trong tin nhắn bàn giao) | Ghi **Chưa đo** hoặc "giả thuyết", kèm người đo, cách đo, ngày dự kiến | Không được để AI điền số ước lượng thay vào |
| AI trả sai nghe hợp lý | Số, mã hoặc trích dẫn không khớp với nguồn khi kiểm mục (2) hoặc (3) | Người soạn tự xử lý; nếu là lỗi ở file người khác → báo nhóm trưởng | Xóa nội dung sai, soạn lại từ nguồn; ghi loại lỗi vào nhật ký | Lỗi lọt qua cổng: Hiệp chặn ở QA, trả người soạn; quá phút 100 thì nhóm trưởng thay bằng "Chưa đo" chứ không tự đặt số mới |
| Claude Code không dùng được | Hết lượt dùng, mất mạng, lỗi phiên | Người soạn → nhóm trưởng | Soạn tay theo khung bảng sẵn trong file nháp; vẫn chạy 5 mục kiểm tra | Trễ quá phút 80: báo nhóm trưởng để dời phần đó sang người khác hoặc ghép bản đang có, đánh dấu chỗ thiếu |
| Người soạn trễ phút 80 | Chưa có tin nhắn bàn giao lúc phút 80 | Nhóm trưởng → người soạn | Nhắc một lần, gia hạn đến phút 90 | Sau phút 90 nhóm trưởng ghép bản mới nhất trên `main` và ghi rõ phần chưa hoàn thiện trong memo |
| Mã giữa các file mâu thuẫn | Claude Code hoặc nhóm trưởng thấy cùng mã A#/M# mang nghĩa khác nhau | Nhóm trưởng → các người soạn liên quan | Bảng thống nhất trong file 01 là bản gốc; file lệch phải sửa theo | Không thống nhất được trong 5 phút: nhóm trưởng quyết định và ghi lý do |

**Thử ba ca trên luồng TO-BE (phút 85–100):**

| Ca | Diễn biến trên TO-BE | Luồng có chặn đúng không |
|---|---|---|
| Ca chuẩn | Bảng thống nhất có từ phút 12; Claude Code soạn đủ, mọi số có nguồn hoặc ghi Chưa đo; qua 5 mục; bàn giao phút 70; nhóm trưởng nhận trong 5 phút; Hiệp QA không có lỗi. | Có. Nhóm trưởng chỉ ghép, không sửa nội dung. |
| Ca thiếu dữ liệu | Không có baseline cho tỷ lệ ca phải sửa. Người soạn ghi **Chưa đo**, người đo Hiệp, cách đo là đọc diff các lab trước, kèm ngày dự kiến; bàn giao ghi rõ chỗ này. | Có. Bước kiểm mục (3) chặn việc điền số đoán. |
| Ca AI trả sai nghe hợp lý | Claude Code viết "nhóm trưởng đổi 6/6 file ở Day25" trong khi git log cho thấy 4/4 file bài nhóm. Người soạn kiểm mục (3) bằng `git show --stat`, sửa lại và ghi nhật ký. Nếu người soạn bỏ sót, Hiệp kiểm mẫu số ở QA và trả lại. | Có, với hai lớp chặn. Rủi ro còn lại: cả hai lớp đều bỏ sót. M2 theo dõi rủi ro này. |

**Gợi ý chỉ số cho Hiệp (chốt công thức và ngưỡng trong [file 03](03-measurement.md)):**

| Mã | Cấp | Gợi ý | A# |
|---|---|---|---|
| M1 | Sản phẩm | Tỷ lệ tiêu chí rubric đạt "Đủ" trong bài nộp (tự chấm trước khi nộp, đối chiếu điểm thật khi có) | A1, A2 |
| M2 | Workflow | Tỷ lệ phần nháp phải sửa nội dung khi ghép = số ca phải sửa ÷ số phần nháp được giao (quy tắc tính ở trên) | A2 |
| M3 | Workflow | Số phút từ phút 0 đến khi bảng thống nhất chung có trên `main` | A1 |

**Giả thuyết nguyên nhân để nhóm trưởng xác nhận ở phút 40:**

- **A1 · Workflow:** không có điểm chốt chung trước khi soạn. Mỗi người cho AI tự giải thích đề và tự đặt mã, nên các phần lệch nhau khi ghép. Căn cứ: bảng thống nhất của Day26 còn trống sau phút 12; Day13 phải sửa "A4/scope refs" sau khi ghép. Cách kiểm giải thích khác: nếu các phần lệch cả khi đã có bảng thống nhất, thì nguyên nhân nằm ở bước kiểm đầu ra (A2), không phải ở việc chốt chung.
- **A2 · Tin cậy:** không có bước kiểm đầu ra AI trước khi bàn giao, nên lỗi số và nguồn chỉ lộ ra ở bước ghép. Căn cứ: CP2 Day25 phải sửa số 8 phút sau commit "Complete"; nhóm trưởng Day25 đổi cả 4/4 file lúc 23:08. Cách kiểm giải thích khác: nếu đọc diff thấy nhóm trưởng chủ yếu rút gọn câu chữ chứ không đổi số hay mã, thì triệu chứng do khác văn phong chứ không do AI sai. Khi đó A2 yếu đi và cần đổi can thiệp.

## Lộ trình

Ngày 30/60/90 tính từ hôm nay (12/12/2026) và áp dụng cho các lab nhóm tiếp theo của nhóm. Nếu khóa học có ít lab nhóm hơn, áp dụng cho dự án cuối khóa. Đây là mốc triển khai đề xuất, không phải hạn nộp lab.

| Ngày | Việc cần xong | Người phụ trách | Dữ liệu và M# | Điều kiện qua | Nếu không qua |
|---|---|---|---|---|---|
| 30 (đến 11/01/2027) | Đo baseline M2 từ git log của các lab nhóm đã nộp (Day17, Day19, Day25, Day26), theo quy tắc tính ở trên. Viết `CLAUDE.md` và mẫu 5 mục kiểm tra. Áp dụng TO-BE cho ít nhất một lab nhóm mới. | Hiệp (baseline), Hùng (`CLAUDE.md`, mẫu kiểm), nhóm trưởng (bảng thống nhất trước phút 12) | M2 baseline: **Chưa đo**, Hiệp đọc diff từng commit sau commit cuối của người soạn, xong trước 19/12/2026. M3 của lab thử. | Có baseline M2 với mẫu số rõ; lab thử có bảng thống nhất trước phút 12 và 3/3 file có dòng "Đã kiểm". | Baseline cho thấy rất ít ca phải sửa → triệu chứng không đủ lớn, **dừng** can thiệp và báo nhóm. Không làm được bảng thống nhất trước phút 12 → đổi sang nhóm trưởng soạn sẵn bảng trước buổi lab. |
| 60 (đến 10/02/2027) | Chạy TO-BE ở mọi lab nhóm trong kỳ; ghi nhật ký sửa khi ghép mỗi lab; sửa `CLAUDE.md` theo lỗi lặp lại. | Nhóm trưởng (cổng kiểm, nhật ký), Hiệp (QA, tính M2), Hùng (cập nhật quy tắc) | M2 mỗi lab so với baseline; nhật ký sửa theo loại lỗi; M3 | M2 giảm so với baseline theo ngưỡng Hiệp chốt, và người soạn chạy đủ 5 mục kiểm ở mọi file. | M2 không giảm nhưng các mục kiểm vẫn được chạy → mục kiểm chưa bắt đúng lỗi, Hùng sửa danh sách kiểm theo nhật ký. Người soạn bỏ bước kiểm → nhóm trưởng trả lại mọi file thiếu dòng "Đã kiểm". |
| 90 (đến 12/03/2027) | So M1 (kết quả rubric) và M2 với baseline; chốt người giữ `CLAUDE.md` và mẫu kiểm; quyết định có giữ cách làm này cho dự án cuối khóa không. | Nhóm trưởng (quyết định), Hiệp (số liệu), Hùng (tài liệu quy trình) | M1, M2, M3 của cả kỳ | M2 đạt target, M1 không giảm, không có lỗi số liệu nào lọt vào bài nộp → **Tiếp tục**, dùng cho dự án cuối khóa. | M2 đạt nhưng M1 giảm → **Sửa**: ưu tiên chất lượng, rà lại phần nào bị cắt bớt khi kiểm. Cả M1 và M2 không cải thiện → **Dừng** quy trình mới, quay về cách cũ và ghi bài học. |

**Tự kiểm phần của Hùng theo rubric:**

- [x] P1: 1 công cụ, 1 nhóm người dùng, 2 workflow có điểm bắt đầu, đầu ra và ngoài phạm vi.
- [x] P2: chỉ rõ ai (nhóm trưởng), bước nào (ghép trong W2), dấu hiệu (commit sửa nội dung sau commit cuối của người soạn), cách tính một ca.
- [x] T1: AS-IS/TO-BE theo cùng đơn vị, bước đổi gắn A1/A2, ranh giới người–AI, owner.
- [x] T2: kiểm soát ba thời điểm, điều kiện chuyển, người nhận, hạn và đường lui khi AI sai hoặc không dùng được.
- [x] T3: mỗi mốc có việc, người, dữ liệu, điều kiện qua và hành động nếu không qua.
- [ ] Chờ nhóm trưởng xác nhận A1, A2 và Hiệp chốt M1–M3 rồi sửa lại mã nếu khác.

Đã kiểm: Hùng, 12/12/2026. Mọi số trong file lấy từ git log công khai của các fork lab nhóm; số chưa đo ghi **Chưa đo**.
