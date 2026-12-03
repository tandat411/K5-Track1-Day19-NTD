# Prototype Links — Nhóm NTD (Case 5: Gom việc từ ghi chú)

> Cả 3 micro-prototype đều là ứng dụng web tĩnh đơn tệp (`.html`), có sẵn dữ liệu mẫu chung (bối cảnh **20:00 tối**, các nguồn **Điện thoại / Obsidian PC / Zalo / Thư viện ảnh / Giọng nói**) để người dùng tự mở và thực hiện trọn vẹn bộ nhiệm vụ mà không cần cài đặt hay giải thích miệng.

---

## Danh sách 3 Micro-Prototype (Option A / B / C)

| Phương án | Tên Prototype | Mức tự trị Người – AI | Người phụ trách | File trong repo | Link GitHub / Trải nghiệm trực tiếp |
| :--- | :--- | :--- | :--- | :--- | :--- |
| **Option A** | **StickyNotes** — Bảng giấy nhớ gom việc & gợi ý nhẹ | **Thấp** *(Human-Led)* | Mai Lâm Tấn Đạt (`2A202603645`) | [datmlt.html](prototype/datmlt.html) | [Xem mã nguồn](https://github.com/tandat411/K5-Track1-Day19-NTD/blob/main/prototype/datmlt.html) · [Mở chạy trực tiếp (HTMLPreview)](https://htmlpreview.github.io/?https://github.com/tandat411/K5-Track1-Day19-NTD/blob/main/prototype/datmlt.html) |
| **Option B** | **StickySync v7** — Giấy nhớ đa kênh & Nhiều lần nhắc | **Trung bình** *(Mixed-Initiative)* | Phạm Thị Hồng Ngọc (`2A202603602`) | [stickysync_v7_nhi_u_l_n_nh_c.html](prototype/stickysync_v7_nhi_u_l_n_nh_c.html) | [Xem mã nguồn](https://github.com/tandat411/K5-Track1-Day19-NTD/blob/main/prototype/stickysync_v7_nhi_u_l_n_nh_c.html) · [Mở chạy trực tiếp (HTMLPreview)](https://htmlpreview.github.io/?https://github.com/tandat411/K5-Track1-Day19-NTD/blob/main/prototype/stickysync_v7_nhi_u_l_n_nh_c.html) |
| **Option C** | **NoteFlow** — Soạn Note hợp nhất & Trợ lý AI toàn hệ thống | **Cao** *(AI-Proactive Copilot)* | Nguyễn Trần Tú Trân (`2A202603603`) | [prototype-NguyenTranTuTran.html](prototype/prototype-NguyenTranTuTran.html) | [Xem mã nguồn](https://github.com/tandat411/K5-Track1-Day19-NTD/blob/main/prototype/prototype-NguyenTranTuTran.html) · [Mở chạy trực tiếp (HTMLPreview)](https://htmlpreview.github.io/?https://github.com/tandat411/K5-Track1-Day19-NTD/blob/main/prototype/prototype-NguyenTranTuTran.html) |

*(Lưu ý: Trước khi nộp bài, repo `K5-Track1-Day19-NTD` phải được đặt ở chế độ **Public** để Giảng viên và Trợ giảng mở được cả link GitHub lẫn link HTMLPreview; hoặc tải trực tiếp 3 tệp trong thư mục `prototype/` để mở bằng trình duyệt).*

---

## 3 Nhiệm vụ mẫu dùng chung khi kiểm thử (Test-Ready Tasks)

Cả 3 prototype dùng chung kịch bản bối cảnh lúc **20:00 tối** và cho phép tester tự hoàn thành cùng một bộ tác vụ:

1. **Task 1 — Tạo ghi chú nhanh & hẹn nhắc:** Ghi nhanh một việc cần làm có chữ viết tắt hoặc thời gian tự nhiên (ví dụ: `"nhắn H gửi sl t5"`, `"mua đồ lẩu 6h"`, `"nộp báo cáo 17h mai"`) hoặc thử ảnh/giọng nói mẫu, sau đó đặt lịch nhắc.
2. **Task 2 — Tìm lại ghi chú cũ nằm rải rác:** Tìm lại **mật khẩu email** hoặc **ảnh slide bài giảng (`IMG_4021.JPG`)** trong danh sách/thanh tìm kiếm.
3. **Task 3 — Kiểm tra & chỉnh sửa khi chưa đúng ý:** Xem lại thông tin trích xuất/nguồn hoặc thay đổi giờ nhắc, số lần nhắc, đánh dấu hoàn thành hoặc khôi phục lại mẫu ban đầu.

---

## Bảng quy đổi ký hiệu trong các file khảo sát thô (`data/`)

Trong quá trình chạy test độc lập, mỗi thành viên đánh nhãn thứ tự trải nghiệm khác nhau trong file ghi chú thô tại `data/`. Bảng dưới đây giúp đối chiếu chính xác về bộ chuẩn **Option A / B / C** của nhóm:

| Phiên thử nghiệm | File dữ liệu gốc | Ký hiệu là **Option A** *(Đạt)* | Ký hiệu là **Option B** *(Ngọc)* | Ký hiệu là **Option C** *(Trân)* |
| :--- | :--- | :--- | :--- | :--- |
| Phiên của Đạt (`2A202603645`) | [Khảo sát - Đạt.md](data/Kh%E1%BA%A3o%20s%C3%A1t%20-%20%C4%90%E1%BA%A1t.md) | Prototype A — Đạt | Prototype C — Ngọc | Prototype B — Trân |
| Phiên của Ngọc (`2A202603602`) | [Khảo sát - Ngọc.md](data/Kh%E1%BA%A3o%20s%C3%A1t%20-%20Ng%E1%BB%8Dc.md) | Prototype C — Đạt | Prototype A — Ngọc | Prototype B — Trân |
| Phiên của Trân (`2A202603603`) | [Khảo sát - Trân.md](data/Kh%E1%BA%A3o%20s%C3%A1t%20-%20Tr%C3%A2n.md) | Prototype 1 — Đạt | Prototype 2 — Ngọc | Prototype 3 — Trân |
