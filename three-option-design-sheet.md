# Three-Option Design Sheet — Nhóm NTD (Case 5: Gom việc từ ghi chú)

> Tài liệu thiết kế ba nguyên mẫu tương tác Người – AI đối lập có khả năng so sánh khoa học trên cùng một bối cảnh và giả thuyết vấn đề từ Lab Ngày 17.

---

## 1. Dấu vết thực chứng từ Ngày 17 & Hypothesis Problem (5 thành tố)

### 1.1. Bằng chứng thực tế kế thừa từ Lab Ngày 17

Từ 3 cuộc phỏng vấn thực tế tại repo [`K5-Track1-Day17-NTD`](https://github.com/tandat411/K5-Track1-Day17-NTD):
1. **Phỏng vấn của Mai Lâm Tấn Đạt (`2A202603645` — User: Đạt):** Với việc diễn ra ngay trong ngày (soạn đồ cần mua ăn lẩu), user tự nhớ mở app Ghi chú điện thoại để xem lại; nhưng với thông tin cất lâu ngày (mật khẩu email) thì *"không biết là mình lưu ở đâu, mình nốt nào, nốt bên điện thoại, máy tính hay là mình gửi cho ai, tin nhắn cho ai đấy"*, đồng thời phải chụp ảnh slide khi giảng nhanh.
2. **Phỏng vấn của Phạm Thị Hồng Ngọc (`2A202603602` — User: Sinh viên ẩn danh):** Tách ghi chú theo thiết bị — việc nhanh ghi trên app Ghi chú điện thoại (có nhắc nhở), việc quan trọng ghi trên **Obsidian ở máy tính** (phải tự nhớ mở ra xem). User từng bị **bỏ sót (miss) việc** vì thi thoảng máy không hiện thông báo hoặc quên bật thông báo.
3. **Phỏng vấn của Nguyễn Trần Tú Trân (`2A202603603` — User: Vũ Gia Linh, lớp H201):** Chỉ dùng app Ghi chú mặc định trên iPhone (không dùng laptop), có mở xem lại trong ngày, nhưng thói quen viết tắt bộc phát (*"nghĩ tới đâu thì ghi tới đó"*) khiến nhiều lần mở lại *"thấy không biết là mình viết gì luôn"*.

### 1.2. Phát biểu Hypothesis Problem chuẩn 5 thành tố (điểm tựa Ngày 19)

1. **Đối tượng (Who):** Sinh viên hoặc người đi làm trẻ thường xuyên ghi chú vội trong ngày bằng chữ (viết tắt, không dấu), ảnh chụp slide/giấy note, giọng nói hoặc tin nhắn tự gửi qua điện thoại, Zalo và Obsidian trên máy tính.
2. **Tình huống (When & Where):** Khi đang bận học, họp hoặc chuyển tiếp giữa nhiều đầu việc, người dùng ghi vội để tạm yên tâm rồi đến tối (~20:00) hoặc lúc cần xử lý mới mở lại để rà soát và thực hiện.
3. **Vấn đề & Bằng chứng (What & Evidence):** Dù chủ động mở lại ghi chú ngắn hạn trong ngày (Đạt, Linh), người dùng vẫn gặp 3 điểm gãy thực tế: (a) **không giải mã được chữ viết tắt của chính mình** (Linh), (b) **thất lạc nơi lưu** khi rải rác nhiều kênh/thiết bị như mật khẩu hoặc ảnh slide (Đạt), và (c) **bỏ sót (miss) việc** do máy tính (Obsidian) không tự nhắc hoặc điện thoại quên/lỗi thông báo (phỏng vấn của Ngọc).
4. **Cơ chế giả định (Why / Mechanism):** Nếu hệ thống gom ghi chú đa nguồn về một nơi, hỗ trợ làm rõ chữ viết tắt, nhận diện thời gian hạn chót và đặt nhắc việc — **nhưng phân minh quyền chủ động giữa Người và AI** (giữ bản gốc, cho phép sửa/chọn lịch nhắc và thoát hiểm khi AI hiểu sai) — người dùng sẽ tìm đúng việc và không trễ hạn mà vẫn tin cậy công cụ.
5. **Ẩn số cần kiểm chứng (Still Unproven trước khi test):**
   - Người dùng mong muốn AI can thiệp ở mức nào: **gợi ý nhẹ thụ động** (Option A), **tự chuẩn hóa + tự bắt lịch nhắc kèm đối chiếu bản gốc** (Option B), hay **trợ lý AI chủ động gộp đa phương thức, từ điển cá nhân và tự gom việc buổi tối** (Option C)?
   - Khi thao tác nhanh, người dùng có thực sự kiểm tra lại **nhãn nguồn / bản gốc viết tắt** hay sẽ bỏ qua bước đối chiếu?
   - Sự đánh đổi giữa **đầy đủ tính năng AI** và **độ gọn nhẹ, quen thuộc của giao diện** nghiêng về phía nào?

---

## 2. Bối cảnh & Dữ liệu dùng chung (70% Shared Context)

Để 3 phương án so sánh công bằng (Cổng 4 — Test-ready), cả 3 nguyên mẫu dùng chung khung bối cảnh:
- **Thời điểm giả lập:** **20:00 tối**, sinh viên mở app để rà soát lại các ghi chú phát sinh trong ngày và tìm thông tin cũ cần dùng.
- **Các nguồn dữ liệu gom về:** `Điện thoại`, `Obsidian (PC)`, `Zalo`, `Thư viện ảnh (Slide / Note tay)`, `Giọng nói`.
- **Bộ dữ liệu mẫu dùng chung:**
  1. Ghi chú công việc từ Obsidian PC: *"Báo cáo nhóm 17h mai"*
  2. Ghi chú viết tắt vội từ Điện thoại / Zalo: *"nhắn H gửi sl t5"* và *"mua đồ lẩu 6h"*
  3. Ảnh chụp slide bài giảng `IMG_4021.JPG` (có nội dung & hạn Thứ 6)
  4. Ghi chú giọng nói về lịch học / xin đổi lịch thuyết trình
  5. Ghi chú thông tin lưu lâu ngày: **Mật khẩu email**
- **3 Nhiệm vụ kiểm thử thống nhất:**
  - *Task 1:* Tạo một ghi chú mới (chữ viết tắt, ảnh hoặc thoại) và thiết lập lịch nhắc.
  - *Task 2:* Tìm lại thông tin cũ (mật khẩu email hoặc ảnh slide `IMG_4021`).
  - *Task 3:* Kiểm tra kết quả hệ thống phân tích/nhắc và sửa lại nếu chưa đúng ý.

---

## 3. Phân kỳ 3 Phương án (Option A · B · C) & Human–AI Decision Table

### 3.1. Bảng so sánh cơ chế & mức độ tự trị Người – AI

| Chiều so sánh | **Option A — StickyNotes** (`datmlt.html`) | **Option B — StickySync v7** (`stickysync_v7_nhi_u_l_n_nh_c.html`) | **Option C — NoteFlow** (`prototype-NguyenTranTuTran.html`) |
| :--- | :--- | :--- | :--- |
| **Phụ trách** | Mai Lâm Tấn Đạt (`2A202603645`) | Phạm Thị Hồng Ngọc (`2A202603602`) | Nguyễn Trần Tú Trân (`2A202603603`) |
| **Mức tự trị AI** | **Thấp (Human-Led Assistive Board):** AI chỉ gợi ý bên dưới, con người tự bấm chấp nhận hoặc tự sửa. | **Trung bình (Mixed-Initiative):** Hệ thống tự chuẩn hóa chữ + tự bắt 1 mốc nhắc ban đầu, nhưng giữ bản gốc và trao toàn quyền thêm/bật/tắt nhiều mốc nhắc. | **Cao (AI-Proactive Copilot):** AI chủ động gộp Chữ + Ảnh OCR + Thoại vào 1 note, dịch/thêm dấu, học từ điển cá nhân, tự gom việc 20:00–21:00 và có Chat AI ra lệnh. |
| **Xử lý viết tắt** | Hiển thị khung *Viết tắt · Gợi ý* với nút **Dùng gợi ý** / **Tự sửa**; không tự ghi đè chữ gốc. | Tự chuẩn hóa lỗi dấu/viết tắt khi lưu (`sl → slide`, `6h tối → 18:00 tối`) kèm danh sách cặp từ đã đổi và nút xem lại **bản gốc**. | AI tự thêm dấu / dịch Anh–Việt và gợi ý lưu vào **Từ điển viết tắt cá nhân** 1 chạm ở tab *Hồ sơ AI*. |
| **Lịch nhắc & Gom việc** | Gom thẻ theo nhóm *Hôm nay / Ngày mai / Trong tuần / Đã hoàn thành*; 1 nút bật/tắt **Đặt nhắc** trên mỗi thẻ. | Tự bắt mốc nhắc (`Tự bắt`) + cho phép thêm **nhiều lần nhắc** trên 1 note (chip nhanh *+ Trước hạn 1 tiếng*, *+ Hôm nay 20:00*... hoặc chọn ngày/giờ), có banner *Nhắc sau 15p*. | Khối **Gom việc 20:00 – 21:00** (*Gom ngay*), tách riêng tab *Việc & Nhắc*, chọn nhiều lịch nhắc & lặp lại, kèm chế độ *Tắt thông báo (DND)*. |
| **Tìm kiếm & Lưu trữ** | Thanh tìm kiếm trực tiếp theo chữ, gợi ý, nguồn và tên file ảnh. | Thanh tìm kiếm đa trường (không dấu/có dấu) + filter chip (*Có nhắc hẹn, Obsidian PC, Điện thoại, Giọng nói, Có ảnh/File*) + ẩn/hiện mật khẩu. | Tab *Kho & Tìm* riêng kết hợp hỏi ngôn ngữ tự nhiên với AI (*"Tuần này còn việc gì?"*, *"Việc nào chưa nhắc?"*) và lọc nguồn. |
| **Hình thái giao diện** | Bảng web phân nhóm theo thời gian, card đơn giản tối thiểu thao tác. | Khung mobile pastel 2 cột dạng giấy nhớ quen thuộc, trực quan theo màu sắc và trạng thái. | Khung iPhone 4 tab đầy đủ (*Ghi chú & Gom việc*, *Việc & Nhắc*, *Kho & Tìm*, *Hồ sơ AI*) + Trợ lý AI toàn hệ thống. |

### 3.2. Human–AI Decision Table (4 Trụ cột Human Control — Cổng 3)

| Phương án | **Expectation** *(Người dùng biết trước AI sẽ làm gì)* | **Agency** *(Người dùng giữ quyền quyết định)* | **Evidence** *(Minh chứng để kiểm tra)* | **Recovery** *(Đường thoát hiểm / sửa sai)* |
| :--- | :--- | :--- | :--- | :--- |
| **Option A — StickyNotes** *(Đạt)* | Thấy rõ tiêu đề *"20:00 tối · Đã gom ghi chú từ Điện thoại, Obsidian và Zalo"*; khung gợi ý tách biệt khỏi nội dung gốc. | Không có thay đổi nào tự áp dụng nếu không bấm **Dùng gợi ý** hoặc **Đặt nhắc**; tự tick **Đã xong**. | Tag nguồn + loại nhập (`Điện thoại · Chữ`, `Obsidian · Chữ`), tên file `IMG_4021.JPG`, văn bản gốc giữ nguyên phía trên gợi ý. | Nút **Tự sửa**, nút **Sửa** (chỉnh nội dung, thời điểm, giờ nhắc), nút **Xoá**, và **Khôi phục mẫu**. |
| **Option B — StickySync v7** *(Ngọc)* | Phân biệt rõ badge **`Tự bắt`** (xanh lá) và **`Tự chọn`** (xanh dương) trong từng lần nhắc; mật khẩu mặc định che kín. | Người dùng tự bật/tắt checkbox từng lần nhắc, thêm/xóa bất kỳ mốc giờ nào, ghim note, chọn màu, hoặc bấm **Nhắc sau 15p** trên banner. | Giữ nguyên **bản gốc thô** (`raw`) và liệt kê chi tiết các cặp từ đã đổi (`changes`), xem được preview ảnh OCR và nhãn nguồn (`Obsidian · PC`, `Zalo`). | Chuyển về xem/dùng **bản gốc** khi dịch sai ý, xóa/chỉnh từng lần nhắc riêng lẻ, chỉnh sửa note và nút **Reset mẫu**. |
| **Option C — NoteFlow** *(Trân)* | Màn hình giới thiệu 3 vai trò AI trước khi *Bắt đầu ngay*; hiển thị badge trạng thái (`VI tắt → Đã thêm dấu`, `Tiếng Anh → Tiếng Việt`) và khung *Gom việc 20:00 – 21:00*. | Người dùng chạm xác nhận từ điển cá nhân, chọn/bỏ mốc nhắc, kích hoạt **Tắt thông báo (DND)** hoặc dùng Chat AI khi cần. | Hiển thị nguồn (*Điện thoại, Ảnh Scan, Obsidian, Thoại*), badge xử lý ngôn ngữ và chi tiết thẻ đính kèm. | Có nút **Hoàn tác (Undo)**, bật **DND** để ngừng toàn bộ thông báo, chỉnh/xóa quy tắc từ điển trong *Hồ sơ AI*, hoặc sửa từng thẻ. |

---

## 4. Phân công đóng góp vào bộ thiết kế 3 Option

- **Mai Lâm Tấn Đạt (`2A202603645`):** Thiết kế **Option A (StickyNotes)** theo hướng giữ quyền kiểm soát tối đa cho người dùng; xác định ranh giới để hệ thống chỉ gợi ý mở rộng viết tắt và nhận diện từ khóa thời gian nhẹ (`"mai"`, `t5`), tránh tự động ghi đè ghi chú gốc.
- **Phạm Thị Hồng Ngọc (`2A202603602`):** Thiết kế **Option B (StickySync v7)** theo hướng bán tự động cân bằng trên giao diện giấy nhớ pastel 2 cột; bổ sung cơ chế **nhiều lần nhắc trên một ghi chú** (`Tự bắt` vs `Tự chọn`), mô phỏng Push Banner + Trung tâm thông báo, và giữ **bản gốc + log các cặp từ đã chuẩn hóa** làm minh chứng đối chiếu.
- **Nguyễn Trần Tú Trân (`2A202603603`):** Thiết kế **Option C (NoteFlow)** theo hướng AI chủ động hợp nhất đa phương thức (Chữ + Ảnh OCR + Thoại vào 1 note), xây dựng **Từ điển viết tắt cá nhân**, luồng **Gom việc 20:00 – 21:00**, ẩn bảo mật mật khẩu, chế độ DND/Undo và **Trợ lý AI toàn hệ thống** để kiểm chứng giới hạn mong muốn tự trị của người dùng.
