# Khảo sát - Ngọc

- **Họ tên người phỏng vấn:** Phạm Thị Hồng Ngọc (`2A202603602`) · **Tester / Bối cảnh:** …………………………………………….

---

## Prototype A — Ngọc

| Tiêu điểm quan sát hành vi | Ghi chép chi tiết hành vi thực tế (Fact-First) |
| :--- | :--- |
| **First Action (Hành động đầu tiên):** Tester bấm vào đâu, nhìn vào đâu đầu tiên? | Bấm nút tạo. |
| **Hesitation (Điểm do dự, dừng lại hoặc hiểu sai):** Chỗ nào khiến tester lúng túng hoặc hiểu lầm? | - Người dùng có thói quen viết tắt. Hỏi xác nhận (confirm) lại ở bước chọn giờ nhắc.<br>- **Task 2:** Gõ trực tiếp trên thanh tìm kiếm. Viết tắt `"mk"` không ra kết quả, nhưng gõ đầy đủ `"mật khẩu"` thì tìm thấy.<br>- **Task 3:** Chưa hiểu ngay phần lịch hẹn nhắc, cần thiết kế rõ hơn. Chọn thời gian nhắc xong mới bấm *"Thêm lần nhắc"* gây bối rối (confuse). Giao diện/thiết kế chọn giờ và phút hơi khó hiểu. |
| **Evidence Checking (Minh chứng được đọc hay bỏ qua):** Tester có kiểm tra nguồn trích dẫn / cảnh báo không? | Người dùng có quan sát các nguồn trích dẫn. |
| **Control & Recovery (Cách sửa sai hoặc lấy lại quyền kiểm soát):** Tester dùng nút nào để khắc phục khi thấy kết quả chưa ưng ý? | Thử gõ đầy đủ `"mật khẩu"` thay vì viết tắt `"mk"` khi tìm kiếm không ra kết quả. |
| **Selected Option (Phương án được tester lựa chọn):** | Option **[ A ]** |
| **Trade-offs (Lý do chọn và sự đánh đổi chấp nhận):** Tester sẵn sàng hy sinh điều gì để chọn phương án này? | Chấp nhận thao tác thủ công thêm do giao diện chọn giờ và phút chưa rõ ràng. |
| **Counter-evidence (Dữ kiện đi ngược lại kỳ vọng ban đầu của nhóm):** Có phát hiện nào bất ngờ làm nhóm 'vỡ mộng'? | Thói quen viết tắt của người dùng làm tính năng tìm kiếm không trả về kết quả. |

---

## Prototype B — Trân

| Tiêu điểm quan sát hành vi | Ghi chép chi tiết hành vi thực tế (Fact-First) |
| :--- | :--- |
| **First Action (Hành động đầu tiên):** Tester bấm vào đâu, nhìn vào đâu đầu tiên? | Quan sát màn hình và bấm **Bắt đầu ngay**. |
| **Hesitation (Điểm do dự, dừng lại hoặc hiểu sai):** Chỗ nào khiến tester lúng túng hoặc hiểu lầm? | - **Nhận xét:** Người dùng thấy hợp lý khi note tự động để lịch nhắc trước 1h trước mốc sự kiện mà người dùng note.<br>- **Thêm nhắc nhiều lần:** Người dùng gõ tạo mới note và ghi nhắc nhiều khung giờ thay vì tự thiết lập nhưng app chỉ ghi nhận 1 lượt nhắc, người dùng vẫn phải thiết lập thủ công thêm (người dùng nhập các lịch nhắc thêm nhưng ứng dụng chỉ ghi chứ chưa hiện thành mốc giờ cụ thể). |
| **Evidence Checking (Minh chứng được đọc hay bỏ qua):** Tester có kiểm tra nguồn trích dẫn / cảnh báo không? | **Tìm email và slide:** Người dùng sử dụng tính năng AI để nhờ tìm luôn. Phần slide AI không trả về kết quả như mong muốn dù có note Slide. *(Lưu ý ở bản A: người dùng có quan sát các nguồn).* |
| **Control & Recovery (Cách sửa sai hoặc lấy lại quyền kiểm soát):** Tester dùng nút nào để khắc phục khi thấy kết quả chưa ưng ý? | Thực hiện thiết lập thủ công thêm khi tính năng ghi nhắc tự động chưa tạo đủ các mốc giờ. |
| **Selected Option (Phương án được tester lựa chọn):** | Option **[ A ]** |
| **Trade-offs (Lý do chọn và sự đánh đổi chấp nhận):** Tester sẵn sàng hy sinh điều gì để chọn phương án này? | Cần cải thiện phần giao diện chọn giờ, có thể tích hợp thêm AI như bản B. |
| **Counter-evidence (Dữ kiện đi ngược lại kỳ vọng ban đầu của nhóm):** Có phát hiện nào bất ngờ làm nhóm 'vỡ mộng'? | Tính năng AI tìm kiếm không trả về kết quả như mong muốn đối với nội dung slide dù đã có ghi chú. |

---

## Prototype C — Đạt

| Tiêu điểm quan sát hành vi | Ghi chép chi tiết hành vi thực tế (Fact-First) |
| :--- | :--- |
| **First Action (Hành động đầu tiên):** Tester bấm vào đâu, nhìn vào đâu đầu tiên? | Bấm vào nút **Ghi chú mới** để tạo. |
| **Hesitation (Điểm do dự, dừng lại hoặc hiểu sai):** Chỗ nào khiến tester lúng túng hoặc hiểu lầm? | - Viết tắt và app không viết lại đầy đủ.<br>- **Phần slide:** Gõ thanh tìm kiếm và tìm thấy luôn.<br>- Chưa có tính năng thiết lập nhiều lần nhắc, người dùng mở sửa 1 ghi chú và không thấy. |
| **Evidence Checking (Minh chứng được đọc hay bỏ qua):** Tester có kiểm tra nguồn trích dẫn / cảnh báo không? | Người dùng không thấy thông tin minh chứng do ứng dụng không viết lại đầy đủ từ viết tắt. |
| **Control & Recovery (Cách sửa sai hoặc lấy lại quyền kiểm soát):** Tester dùng nút nào để khắc phục khi thấy kết quả chưa ưng ý? | Mở chỉnh sửa trực tiếp ghi chú để tìm tính năng thiết lập nhiều lần nhắc. |
| **Selected Option (Phương án được tester lựa chọn):** | Option **[ A ]** |
| **Trade-offs (Lý do chọn và sự đánh đổi chấp nhận):** Tester sẵn sàng hy sinh điều gì để chọn phương án này? | Cần cải thiện phần giao diện chọn giờ, có thể tích hợp thêm AI như bản B. |
| **Counter-evidence (Dữ kiện đi ngược lại kỳ vọng ban đầu của nhóm):** Có phát hiện nào bất ngờ làm nhóm 'vỡ mộng'? | Ứng dụng chưa hỗ trợ thiết lập nhiều lần nhắc trong một ghi chú khiến người dùng bối rối. |
