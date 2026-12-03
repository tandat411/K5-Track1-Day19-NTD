# Lab Ngày 19 — Nhóm NTD

> **Kho lưu trữ bài thực hành Ngày 19 (K5 - Track 1): Three Prototypes, One Next Change**  
> Thành viên nhóm xem chi tiết tại [TEAM.md](TEAM.md). Repo Ngày 17 đối chiếu: [K5-Track1-Day17-NTD](https://github.com/tandat411/K5-Track1-Day17-NTD).

---

## 1. Case của nhóm

- **Case lựa chọn (giữ nguyên từ Ngày 17):** **Case 5 — Ghi chú: Gom việc từ ghi chú**
- **Bài toán gốc (Solution directive):** Trong app ghi chú, người dùng ghi nhanh bằng chữ, ảnh chụp hoặc tin nhắn thoại. Mỗi tối, AI đọc các ghi chú mới trong ngày để: (1) tìm những câu có dạng việc cần làm; (2) đoán hạn chót nếu ghi chú có nhắc ngày giờ; (3) gom thành danh sách việc cần làm, xếp theo hạn; (4) đặt nhắc việc cho từng mục.
- **Thành viên nhóm NTD** *(chi tiết tại [TEAM.md](TEAM.md)):*
  - **Mai Lâm Tấn Đạt** — `2A202603645`
  - **Phạm Thị Hồng Ngọc** — `2A202603602`
  - **Nguyễn Trần Tú Trân** — `2A202603603`

---

## 2. Hypothesis Problem (Chuẩn 5 thành tố — Điểm tựa Ngày 19)

Kế thừa trực tiếp bằng chứng thực tế từ 3 cuộc phỏng vấn Ngày 17 (Đạt tự mở note việc trong ngày nhưng thất lạc mật khẩu lưu đa kênh; người tham gia của Ngọc tách ghi chú điện thoại với Obsidian PC và từng *miss* việc do lỗi/quên bật thông báo; Vũ Gia Linh chỉ dùng iPhone Notes, có xem lại trong ngày nhưng viết tắt tự phát đến mức không đọc ra chữ của mình):

1. **Đối tượng (Who):** Sinh viên hoặc người đi làm trẻ thường xuyên ghi chú vội trong ngày bằng chữ (viết tắt, không dấu), ảnh chụp slide/giấy note, thoại hoặc tin nhắn tự gửi trên điện thoại, Zalo và Obsidian máy tính.
2. **Tình huống (When & Where):** Khi đang bận học, họp hoặc chuyển giữa nhiều đầu việc, người dùng ghi nhanh để tạm yên tâm, rồi đến tối (~20:00) hoặc lúc cần xử lý mới mở lại rà soát.
3. **Vấn đề & Bằng chứng (What & Evidence):** Dù *có* chủ động mở lại ghi chú ngắn hạn trong ngày (Đạt, Linh), người dùng vẫn gặp 3 điểm gãy: (a) **không giải mã được chữ viết tắt của chính mình** (*"mở ra thấy không biết là mình viết gì luôn"* — Linh), (b) **không nhớ đã lưu ở đâu** giữa điện thoại, máy tính và tin nhắn với thông tin lưu lâu ngày như mật khẩu hoặc ảnh slide (Đạt), và (c) **bỏ sót (miss) việc** do Obsidian PC không tự nhắc hoặc điện thoại không hiện/quên bật thông báo (phỏng vấn của Ngọc).
4. **Cơ chế giả định (Why / Mechanism):** Nếu hệ thống gom ghi chú đa nguồn về một nơi, hỗ trợ làm rõ chữ viết tắt, nhận diện hạn chót và đặt nhắc việc — **đồng thời bảo đảm quyền kiểm soát cho người dùng** (giữ bản gốc, tự chọn/sửa lịch nhắc, dễ thoát hiểm khi AI sai) — người dùng sẽ tìm đúng việc và không trễ hạn mà không bị mất quyền chủ động.
5. **Ẩn số cần kiểm chứng (Unknowns):** (1) Người dùng thực sự muốn mức tự trị AI nào (gợi ý thụ động, tự chuẩn hóa + nhiều lần nhắc kèm bản gốc, hay trợ lý AI chủ động đa tab); (2) Họ có kiểm tra lại nguồn/bản gốc khi thao tác nhanh hay bỏ qua; (3) Độ đầy đủ tính năng AI có làm giao diện bị rối mắt so với thẻ giấy nhớ đơn giản không.

---

## 3. Three Solution Options

Cả 3 nguyên mẫu dùng chung **70% bối cảnh** (20:00 tối, 5 nguồn *Điện thoại / Obsidian PC / Zalo / Thư viện ảnh / Giọng nói*, cùng bộ dữ liệu mẫu *Báo cáo nhóm 17h mai*, *nhắn H gửi sl t5*, *mua đồ lẩu 6h*, *IMG_4021.JPG*, *Mật khẩu email* và 3 tác vụ kiểm thử chung), nhưng phân kỳ rõ rệt về **mức độ tự trị Người – AI**. Chi tiết thiết kế & bảng 4 trụ cột Human Control xem tại [three-option-design-sheet.md](three-option-design-sheet.md) và link mở chạy tại [prototype-link.md](prototype-link.md).

- **Option A — StickyNotes (`datmlt.html`) · Tự trị thấp (Human-Led Assistive Board):**
  - *Cơ chế:* Bảng giấy nhớ phân nhóm theo thời điểm (*Hôm nay / Ngày mai / Trong tuần / Đã hoàn thành*). Hệ thống nhận diện từ khóa thời gian nhẹ (`"mai"`, `t5`, `17h`) và chỉ hiển thị khung *Viết tắt · Gợi ý* với nút **Dùng gợi ý** / **Tự sửa**, không tự ghi đè chữ gốc; người dùng tự bật/tắt 1 nút **Đặt nhắc**, tick **Đã xong**, sửa hoặc xóa.
  - *Trải nghiệm:* [prototype/datmlt.html](prototype/datmlt.html) · [GitHub](https://github.com/tandat411/K5-Track1-Day19-NTD/blob/main/prototype/datmlt.html) · [HTMLPreview](https://htmlpreview.github.io/?https://github.com/tandat411/K5-Track1-Day19-NTD/blob/main/prototype/datmlt.html)

- **Option B — StickySync v7 (`stickysync_v7_nhi_u_l_n_nh_c.html`) · Tự trị trung bình (Mixed-Initiative):**
  - *Cơ chế:* Giao diện mobile thẻ giấy nhớ pastel 2 cột, hỗ trợ nhập Chữ, Ảnh/File (OCR scan) và Giọng nói. Hệ thống tự chuẩn hóa lỗi dấu/viết tắt (`sl → slide`, `6h tối → 18:00 tối`) nhưng **lưu bản gốc thô (`raw`) + danh sách cặp từ đã đổi** để đối chiếu/khôi phục; tự bắt mốc nhắc (`Tự bắt`) và cho phép thêm/bật/tắt **nhiều lần nhắc trên một ghi chú** (`Tự chọn`, chip *+ Trước hạn 1 tiếng*), kèm banner *Nhắc sau 15p* và ẩn/hiện mật khẩu.
  - *Trải nghiệm:* [prototype/stickysync_v7_nhi_u_l_n_nh_c.html](prototype/stickysync_v7_nhi_u_l_n_nh_c.html) · [GitHub](https://github.com/tandat411/K5-Track1-Day19-NTD/blob/main/prototype/stickysync_v7_nhi_u_l_n_nh_c.html) · [HTMLPreview](https://htmlpreview.github.io/?https://github.com/tandat411/K5-Track1-Day19-NTD/blob/main/prototype/stickysync_v7_nhi_u_l_n_nh_c.html)

- **Option C — NoteFlow (`prototype-NguyenTranTuTran.html`) · Tự trị cao (AI-Proactive Copilot):**
  - *Cơ chế:* Ứng dụng 4 tab (*Ghi chú & Gom việc*, *Việc & Nhắc*, *Kho & Tìm*, *Hồ sơ AI*). Một ghi chú gộp Chữ + Ảnh OCR + Thoại; AI chủ động thêm dấu/dịch Anh–Việt, học **Từ điển viết tắt cá nhân** 1 chạm, tự **Gom việc 20:00 – 21:00**, chọn nhiều lịch nhắc & lặp lại, ẩn mật khẩu, nút *Hoàn tác (Undo)* / *DND* và **Trợ lý AI toàn hệ thống** để hỏi đáp hoặc ra lệnh tạo note/đặt nhắc hàng loạt.
  - *Trải nghiệm:* [prototype/prototype-NguyenTranTuTran.html](prototype/prototype-NguyenTranTuTran.html) · [GitHub](https://github.com/tandat411/K5-Track1-Day19-NTD/blob/main/prototype/prototype-NguyenTranTuTran.html) · [HTMLPreview](https://htmlpreview.github.io/?https://github.com/tandat411/K5-Track1-Day19-NTD/blob/main/prototype/prototype-NguyenTranTuTran.html)

---

## 4. Đóng góp của từng thành viên

- **Mai Lâm Tấn Đạt (`2A202603645`):** Phụ trách thiết kế và xây dựng **Option A — StickyNotes** (`datmlt.html`) đại diện cho cực *Human-Led* (AI chỉ gợi ý, con người quyết định toàn bộ). Trong **Human–AI Decision Table**, Đạt đóng góp cơ chế tách biệt văn bản gốc với dòng gợi ý, nút *Tự sửa* / *Sửa* / *Xoá* / *Reset mẫu* và chuẩn hóa bộ dữ liệu mẫu chung (20:00 tối, 5 nguồn) dùng chung cho cả nhóm. Ngoài ra, Đạt trực tiếp điều phối phiên kiểm thử với tester cùng tên từ Ngày 17 ([prototype-feedback-2A202603645.md](prototype-feedback-2A202603645.md)) và hỗ trợ tổng hợp, cấu trúc lại kho lưu trữ chung của nhóm trên GitHub.
- **Phạm Thị Hồng Ngọc (`2A202603602`):** Phụ trách thiết kế và xây dựng **Option B — StickySync v7** (`stickysync_v7_nhi_u_l_n_nh_c.html`) đại diện cho cực *Mixed-Initiative* với giao diện giấy nhớ pastel 2 cột và cơ chế đa lần nhắc. Trong **Human–AI Decision Table**, Ngọc thiết kế ranh giới minh bạch giữa lịch **`Tự bắt`** và **`Tự chọn`**, lưu trữ **`raw` + `changes`** để người dùng đối chiếu hoặc quay về bản gốc, cơ chế ẩn/hiện mật khẩu và nút *Nhắc sau 15p* trên Push Banner. Ngọc trực tiếp điều phối phiên kiểm thử độc lập với sinh viên từ Ngày 17 ([prototype-feedback-2A202603602.md](prototype-feedback-2A202603602.md)) và rà soát đối chiếu dữ kiện chéo cho nhóm.
- **Nguyễn Trần Tú Trân (`2A202603603`):** Phụ trách thiết kế và xây dựng **Option C — NoteFlow** (`prototype-NguyenTranTuTran.html`) đại diện cho cực *AI-Proactive* hợp nhất đa phương thức (Chữ + Ảnh OCR + Thoại) và Trợ lý AI toàn hệ thống. Trong **Human–AI Decision Table**, Trân đóng góp màn hình giới thiệu *Expectation*, badge trạng thái chuyển đổi ngôn ngữ, cơ chế *Undo*, chế độ *Tắt thông báo (DND)* và quản lý *Từ điển viết tắt cá nhân*. Trân điều phối phiên kiểm thử độc lập với Vũ Gia Linh (lớp H201 — [prototype-feedback-2A202603603.md](prototype-feedback-2A202603603.md)), viết phần tổng kết 4 tầng tư duy mẫu mực và cùng đồng đội chốt *Next Change* dựa trên bằng chứng phản chứng.

---

## 5. Dữ liệu kiểm thử & Bài học

*(Chi tiết đầy đủ xem tại [group-feedback-synthesis.md](group-feedback-synthesis.md) và 3 phiếu ghi từng phiên).*

### 5.1. Tóm tắt dữ kiện quan sát từ 3 phiên độc lập

- **Phiên của Đạt (`2A202603645` — Tester: Đạt · [Xem phiếu](prototype-feedback-2A202603645.md)):** Tester thấy Option A còn sơ sài (checkbox chưa rõ nghĩa, lịch cố định `9:00 AM`, thiếu tag phân loại); thích **UI đẹp nhất của Option B** (search hoạt động ổn); và chọn **Option C** vì đầy đủ tính năng (hồ sơ, từ điển, nút `+`) dù lúng túng với các màn hình trùng lặp (*"Việc cần làm"* / *"Gom việc ngay"*, *"Kho"* / *"Tìm"*) và đề xuất Option C nên có UI như Option B.
- **Phiên của Ngọc (`2A202603602` — Tester: Sinh viên ẩn danh · [Xem phiếu](prototype-feedback-2A202603602.md)):** Tester **chọn Option B** và có kiểm tra các nguồn trích dẫn; tuy nhiên gõ viết tắt `"mk"` trên thanh search không ra `"mật khẩu"`, và lúng túng ở bước chọn giờ/phút rồi mới bấm *"Thêm lần nhắc"*. Với Option C, tester thấy tự nhắc trước 1h hợp lý nhưng nhập nhiều giờ chỉ nhận 1 lượt và **hỏi AI tìm Slide không ra kết quả**; với Option A, search Slide ra ngay nhưng thiếu nhiều lần nhắc và không mở rộng chữ viết tắt.
- **Phiên của Trân (`2A202603603` — Tester: Vũ Gia Linh · [Xem phiếu](prototype-feedback-2A202603603.md)):** Tester bỏ qua phần đối chiếu viết tắt và nhãn nguồn ở các bản; chê Option A không lên lịch được và không tìm được email cũ (dù thích tick *Đã xong* và hiểu `"mai"` → *"ngày mai"*); chê Option C nhiều chi tiết rối mắt, không xem lại được email và khẳng định **không cần AI tạo từ khóa viết tắt**; cuối cùng **ưu tiên chọn Option B** để dùng hằng ngày vì đơn giản, thân thuộc (lịch *"Hôm nay"*, màu note), đề xuất ghép thêm Trợ lý AI và thanh thông tin/hẹn giờ nhanh từ Option C.

### 5.2. Bảng Tổng Hợp Phản Hồi Toàn Đội (Group Feedback Synthesis)

| Nội dung đối chiếu | Feedback 1 (Tester của TV 1 — Đạt) | Feedback 2 (Tester của TV 2 — Ngọc) | Feedback 3 (Tester của TV 3 — Trân — Linh) | Quy luật lặp lại (Pattern) hoặc Điểm đối lập |
| :--- | :--- | :--- | :--- | :--- |
| **First Action: Điểm chạm đầu tiên** | Nhìn các card đầu tiên / tiêu đề & thống kê; bấm tạo ghi chú, hẹn giờ, thanh tìm kiếm và nút `+`. | Bấm nút tạo / **Ghi chú mới** (A, B); quan sát màn hình rồi bấm **Bắt đầu ngay** (C). | Hiểu icon/button và bấm tạo phiếu (A, B); bấm **Bắt đầu** trên màn hình giới thiệu (C). | **Pattern:** Ở bảng trực diện (A, B) chạm ngay nút tạo/card; ở C đều dừng đọc màn hình chào rồi mới bấm *Bắt đầu*. |
| **Major Breakdown: Điểm tắc nghẽn lớn nhất** | Checkbox chưa rõ, nhắc cố định `9:00 AM` (A); các màn hình/nút giống nhau gây rối mắt ở C. | Tìm `"mk"` không ra & chọn giờ ngược bước (B); AI tìm Slide không ra (C); thiếu nhiều lần nhắc (A). | Không tìm được email/lịch (A); chưa nhắc tức thì (B); rối mắt, không xem lại được email (C); bỏ qua đối chiếu gốc. | **Pattern:** C gây rối mắt vì nhiều tab/nút gần nghĩa; luồng hẹn giờ bị khựng; điểm gãy ở tìm `"mk"`, tìm Slide, xem Email và bỏ qua đối chiếu. |
| **Control Taken: Cách người dùng lấy lại quyền kiểm soát** | Xoá card tạo lại và hoàn tác (`undo`) ở A. | Tự gõ `"mật khẩu"` thay cho `"mk"` (B); đặt nhắc thủ công thêm (C); mở sửa note tìm nhiều lần nhắc (A). | Dùng tick **Đã xong** (A); tự chỉnh ngày/giờ trên *"Hôm nay"* (B); bỏ giao diện rối (C) sang chọn bản gọn (B). | **Pattern:** Tự sửa bằng gõ đầy đủ, undo/xoá, đặt tay; hoặc chọn rời giao diện phức tạp (C) sang bản đơn giản (B). |
| **Selected Option: Phương án được chọn** | **Option C — Trân** *(nhãn gốc `[ B ]`)* *(xin ghép UI của B)* | **Option B — Ngọc** *(nhãn gốc `[ A ]`)* *(xin thêm AI từ C)* | **Option B — Ngọc** *(nhãn gốc `Prototype 2`)* *(ghép AI/thanh nhanh từ C, `"mai"` & Đã xong từ A)* | **Pattern hội tụ:** 2/3 chọn **Option B (Ngọc)** và tester còn lại khen UI B đẹp nhất; cả 3 đều muốn ghép **UI gọn của B + AI/hẹn nhanh có chọn lọc**. |
| **Key Trade-off: Sự đánh đổi then chốt** | Chịu UI rối mắt, nhiều màn hình trùng để lấy đủ tính năng của C. | Chịu thao tác tay thêm ở bước chọn giờ của B để có nhiều lần nhắc & nguồn minh bạch. | Chịu thiếu nhắc tức thì & Trợ lý AI ở B để lấy sự đơn giản, từ chối *AI tạo từ khóa viết tắt* ở C. | **Điểm cân bằng:** Chịu thêm ít thao tác tay nếu UI gọn nhẹ (B), nhưng không đánh đổi bằng UI rối nhiều tab hay phải quản lý từ điển AI. |

### 5.3. Quyết định Next Change & Still Unproven

| Hạng mục | Đúc kết của nhóm NTD |
| :--- | :--- |
| **Quyết định Next Change** | **Giữ giao diện thẻ giấy nhớ màu & lịch *"Hôm nay"* của Option B (`StickySync v7`) làm nền chính**, cắt bỏ mô hình 4 tab rối mắt và **loại bỏ tính năng quản lý "Từ điển từ khóa viết tắt AI"**; đồng thời: **(1)** cho phép nhập từ khóa thời gian tự nhiên (`"mai"`, `"17h"`) để tạo nhắc tức thì + tick *Đã xong* và sửa luồng chọn giờ/phút cho tự nhiên; **(2)** nâng cấp thanh tìm kiếm (kèm nút Trợ lý AI gọn một chạm) để tìm được từ tắt (`"mk"` ↔ `"mật khẩu"`), tìm đúng **Slide** và mở xem lại rõ ràng nội dung **Email cũ**. |
| **Still Unproven (Ẩn số)** | (1) Khi ghép Trợ lý AI và thanh hẹn giờ nhanh vào nền của Option B, app có còn giữ được sự đơn giản dễ dùng hay lại trở nên rối mắt? (2) Xử lý viết tắt ngầm ở tầng tìm kiếm có đủ giúp người dùng đọc hiểu lại các ghi chú viết tắt tự phát sau nhiều ngày không? (3) Với email cũ và mật khẩu, người dùng muốn xem trực tiếp khi tìm ra hay ẩn mặc định cần thêm một chạm xác nhận? |

---

## 6. AI Support Log

Chi tiết đầy đủ xem tại [ai-support-log.md](ai-support-log.md).

- **Công cụ sử dụng:** Các thành viên (**Mai Lâm Tấn Đạt**, **Phạm Thị Hồng Ngọc**, **Nguyễn Trần Tú Trân**) đều sử dụng **Antigravity / AI Coding Assistant** để dựng mã nguồn HTML đơn tệp cho 3 nguyên mẫu A/B/C, cấu trúc lại phiếu quan sát từ bản ghi thô và đối chiếu tổng hợp 3 phiên.
- **Khâu AI hỗ trợ hiệu quả:** Tạo nhanh 3 micro-prototype có thể bấm thử ngay với dữ liệu mẫu thống nhất 70% bối cảnh, mô phỏng OCR/thoại/push banner và hệ thống hóa bảng *Fact-First* + *4 tầng tư duy*.
- **Điểm sai sót của AI nhóm đã tự tay chỉnh sửa:**
  - *Trong quá trình thiết kế & test:* AI sinh nhiều màn hình/nút trùng nghĩa gây rối mắt (Option C), đặt luồng chọn giờ/phút trước nút *"Thêm lần nhắc"* gây bối rối và thiếu tìm kiếm viết tắt `"mk"` (Option B), hoặc để giờ nhắc mặc định cứng `9:00 AM` và thiếu mô tả checkbox (Option A) — nhóm giữ nguyên các lỗi thực tế này trong phản hồi thay vì tô hồng.
  - *Trong khâu tổng hợp:* AI dễ nhầm lẫn khi đọc các ký hiệu `Option [A]`, `Option [B]` khác nhau trong 3 file khảo sát thô tại `data/` (mỗi thành viên gán chữ cái theo thứ tự test riêng), nên nhóm đã tự rà soát theo tên nguyên mẫu (`Đạt`, `Ngọc`, `Trân`) và lập bảng quy đổi thống nhất xuyên suốt toàn bộ repo.
