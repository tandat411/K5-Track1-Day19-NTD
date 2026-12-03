# Group Feedback Synthesis — Nhóm NTD (Case 5)

> Tổng hợp dữ kiện thực nghiệm từ **3 phiên kiểm thử độc lập** với các người dùng đã tham gia phỏng vấn Ngày 17 ([`2A202603645`](prototype-feedback-2A202603645.md), [`2A202603602`](prototype-feedback-2A202603602.md), [`2A202603603`](prototype-feedback-2A202603603.md)) để rút ra quy luật hành vi lặp lại, chốt **một Next Change** sắc bén và ghi nhận các ẩn số **Still Unproven**.

---

## 1. Bảng Tổng Hợp Phản Hồi Toàn Đội (Group Feedback Synthesis)

*(Ghi chú đối chiếu nhãn: Tất cả các phương án dưới đây đã được quy đổi về bộ chuẩn chung **Option A = Đạt (`datmlt.html`)**, **Option B = Ngọc (`stickysync_v7_nhi_u_l_n_nh_c.html`)**, **Option C = Trân (`prototype-NguyenTranTuTran.html`)**; ký hiệu thứ tự test gốc trong từng file `data/` được chú thích kèm theo trong ngoặc).*

| Nội dung đối chiếu | Feedback 1 (Tester của TV 1 — Đạt `2A202603645`) | Feedback 2 (Tester của TV 2 — Ngọc `2A202603602`) | Feedback 3 (Tester của TV 3 — Trân `2A202603603` — Vũ Gia Linh) | Quy luật lặp lại (Pattern) hoặc Điểm đối lập |
| :--- | :--- | :--- | :--- | :--- |
| **First Action: Điểm chạm đầu tiên** | - **Option A (Đạt):** Bấm chức năng ghi chú, hẹn giờ nhắc; nhìn các card note đầu tiên.<br>- **Option B (Ngọc):** Nhìn giao diện chính và các card; bấm tạo ghi chú và thanh tìm kiếm.<br>- **Option C (Trân):** Nhìn tiêu đề, thống kê, ví dụ mẫu; bấm tạo ghi chú và nút Add (`+`). | - **Option A (Đạt):** Bấm nút **Ghi chú mới** để tạo.<br>- **Option B (Ngọc):** Bấm nút tạo.<br>- **Option C (Trân):** Quan sát màn hình rồi bấm **Bắt đầu ngay**. | - **Option A (Đạt):** Hiểu icon/nút chính, vào tạo phiếu note đầu tiên.<br>- **Option B (Ngọc):** Hiểu icon/button, bấm vào nút tạo phiếu.<br>- **Option C (Trân):** Nhấn nút **Bắt đầu** trên màn hình giới thiệu. | **Pattern:** Trên bảng thẻ trực diện (A, B), cả 3 tester đều chạm ngay vào **nút tạo ghi chú / các card chính**; riêng ở Option C có màn hình giới thiệu nên tester đều dừng quan sát rồi bấm **Bắt đầu / Bắt đầu ngay** trước. |
| **Major Breakdown: Điểm tắc nghẽn lớn nhất** | - **Option A:** Checkbox không rõ nghĩa, lịch nhắc cố định `9:00 AM`, thiếu gom nhóm tag.<br>- **Option C:** Lúng túng giữa *"Việc cần làm"* / *"Gom việc ngay"*, *"Ghi nhanh"* / *"Việc và nhắc"* / `+`, *"Kho"* / *"Tìm"*; giao diện rườm rà, nhiều màn hình giống nhau. | - **Option B:** Gõ viết tắt `"mk"` không ra `"mật khẩu"`; bối rối khi chọn giờ/phút rồi mới bấm *"Thêm lần nhắc"*.<br>- **Option C:** Nhập nhiều khung giờ chỉ tạo 1 lượt nhắc; **AI tìm Slide không ra kết quả**.<br>- **Option A:** Không viết lại đầy đủ chữ viết tắt, thiếu nhiều lần nhắc. | - **Option A:** Không tìm được lịch/email cũ, không lên lịch được; bỏ qua đối chiếu viết tắt/nguồn.<br>- **Option B:** Chưa tạo nhắc ngay tức thì (*"không có lập tức"*); bỏ qua đối chiếu phần 2.<br>- **Option C:** Giao diện nhiều chi tiết rối mắt, lúng túng lên lịch task nhanh, **không xem lại được email**, không cần AI tạo từ khóa viết tắt. | **Pattern:** (1) Đa màn hình/nhiều lớp (C) gây rối mắt và nhầm lẫn nhãn chức năng; (2) Khựng ở khâu hẹn nhắc (giờ ngược, thiếu nhắc lập tức/nhiều mốc); (3) Điểm gãy khi tìm lại ngữ cảnh cũ (**`"mk"`**, **Slide bằng AI**, **Email cũ**) và người dùng bỏ qua đối chiếu bản gốc. |
| **Control Taken: Cách người dùng lấy lại quyền kiểm soát** | - **Option A:** Xoá card và tạo lại; hoàn tác (`undo`) thao tác vừa thực hiện.<br>- **Option B & C:** Không ghi nhận thao tác phục hồi riêng trong phiên. | - **Option B:** Tự chuyển từ viết tắt `"mk"` sang gõ đầy đủ `"mật khẩu"` trên thanh search.<br>- **Option C:** Thiết lập thủ công thêm khi tự động chỉ tạo 1 lượt nhắc.<br>- **Option A:** Mở chỉnh sửa trực tiếp ghi chú để tìm tính năng nhiều lần nhắc. | - **Option A:** Dùng nút tick **Đã xong** (nhưng không có luồng quay về đối chiếu gốc/đặt lịch).<br>- **Option B:** Thao tác trơn tru, tự chỉnh ngày/giờ trên lịch trình *"Hôm nay"*.<br>- **Option C:** Bị khựng ở hẹn task nhanh & mở email nên chọn chuyển sang ưu tiên giao diện đơn giản của Option B. | **Pattern:** Khi AI/tìm kiếm không ra hoặc bắt thiếu mốc nhắc, người dùng tự cứu bằng cách **đổi sang gõ từ đầy đủ (`"mk"` → `"mật khẩu"`), xoá/undo hoặc nhập tay thêm**; khi giao diện quá rối (C), họ **rời bỏ để chọn giao diện gọn (B)**. |
| **Selected Option: Phương án được chọn** | **Option C — Trân** *(nhãn gốc `[ B ]`)*<br>*(đề xuất Option C nên dùng UI của Option B — Ngọc)* | **Option B — Ngọc** *(nhãn gốc `[ A ]`)*<br>*(đề xuất cải thiện chọn giờ và tích hợp AI như Option C)* | **Option B — Ngọc** *(nhãn gốc `Prototype 2`)*<br>*(ghép thêm Trợ lý AI & thanh thông tin nhanh từ Option C, `"mai"` & tick Đã xong từ Option A)* | **Pattern hội tụ (không đếm phiếu thô):** 2/3 tester chọn **Option B (Ngọc)** và tester còn lại khen Option B có UI đẹp nhất; cả 3 phiên đều không chọn nguyên xi 1 bản mà hội tụ về **UI gọn của B + AI/tìm nhanh có chọn lọc**. *(Đối lập nhỏ: Tester của Đạt chấp nhận UI rối của C để lấy đủ tính năng, còn 2 tester kia ưu tiên sự đơn giản của B).* |
| **Key Trade-off: Sự đánh đổi then chốt** | Chấp nhận **tính năng hơi thừa, giao diện rối mắt và nhiều màn hình trùng nhau** của Option C để đổi lấy sự **đầy đủ tính năng** (hồ sơ, từ điển, nút `+`) thay vì UI đẹp nhưng ít tính năng của Option B. | Chấp nhận **thao tác thủ công thêm** do giao diện chọn giờ/phút của Option B chưa rõ ràng để đổi lấy **giao diện dễ theo dõi nguồn trích dẫn và hỗ trợ nhiều lần nhắc** đúng nhu cầu. | Chấp nhận **tạm thiếu đặt nhắc tức thì, Trợ lý AI và thanh thông tin nhanh** ở Option B để đổi lấy **sự đơn giản, dễ xài, thân thuộc** (*"Hôm nay"*, màu note, chỉnh ngày/giờ), từ chối sự rối mắt và *AI tạo từ khóa viết tắt* ở Option C. | **Điểm cân bằng cốt lõi:** Người dùng sẵn sàng chịu thêm vài thao tác tay nếu giữ được **UI đơn giản dễ kiểm soát (B)**, nhưng không chấp nhận đánh đổi bằng **giao diện nhiều tab rối mắt** hay phải **quản lý từ điển viết tắt AI**. |

---

## 2. Quy luật hành vi lặp lại qua 3 phiên (Repeated Patterns)

Thay vì chỉ đếm lựa chọn bề mặt (2/3 chọn Option B, 1/3 chọn Option C nhưng đề xuất lấy UI của Option B), nhóm bóc tách **4 quy luật hành vi thực chất**:

1. **Giao diện thẻ giấy nhớ gọn, quen thuộc (Option B) áp đảo mô hình đa tab nhiều tính năng (Option C):**
   - Cả 3 tester đều phản hồi tích cực về sự trực quan của giao diện thẻ màu (2 tester chọn dùng trực tiếp, tester còn lại đánh giá UI đẹp nhất và muốn đem sang bản kia).
   - Ngược lại, ở Option C, 2/3 tester (Đạt và Linh) gặp tình trạng **rối mắt và nhầm lẫn giữa các màn hình/nút bấm gần nghĩa** (*"Việc cần làm"* vs *"Gom việc ngay"*, *"Kho"* vs *"Tìm"*, *"Ghi nhanh"* vs *"Việc và nhắc"*). Tính năng nhiều hơn không bù lại được chi phí nhận thức khi màn hình quá chật.
2. **Người dùng bỏ qua kiểm tra minh chứng viết tắt và không muốn quản lý "Từ điển AI":**
   - Trong phiên của Trân (và không ghi nhận đọc minh chứng ở phiên của Đạt), tester **bỏ qua hoàn toàn** bước đối chiếu nhãn nguồn (*Obsidian, Zalo, Thư viện ảnh*) và bản gốc viết tắt để thao tác nhanh. Vũ Gia Linh khẳng định thẳng: **không cần AI tạo từ khóa viết tắt vì sẽ không dùng đến**.
   - Tuy vậy, ở phiên của Ngọc, khi tester gõ `"mk"` trên thanh tìm kiếm lại **không tìm ra `"mật khẩu"`** nên phải tự sửa thành `"mật khẩu"`. Điều này cho thấy viết tắt cần được xử lý **âm thầm ở tầng tìm kiếm/nhận diện** thay vì bắt người dùng duyệt hoặc dạy từ điển.
3. **Nhu cầu hẹn nhắc tức thì + nhiều mốc giờ bị cản bởi thao tác ngược hoặc thiếu tính năng:**
   - Tester phiên Ngọc cần nhiều lần nhắc cho một việc (nên lúng túng ở Option A chỉ có 1 nút nhắc, và hụt hẫng ở Option C khi gõ nhiều giờ chỉ nhận 1 mốc), thích cơ chế **tự nhắc trước hạn 1 tiếng**, nhưng bối rối trước bước *chọn giờ/phút xong mới bấm "Thêm lần nhắc"* ở Option B.
   - Tester phiên Trân thích Option A ở điểm nhập `"mai"` tự hiểu thành *"ngày mai"* và tick *Đã xong*, nhưng thấy Option B **chưa tạo nhắc lập tức** ngay lúc gõ.
4. **Điểm gãy trong tác vụ tìm lại ngữ cảnh cũ (Slide & Email):**
   - Tester phiên Ngọc phát hiện **AI tìm Slide không ra kết quả** ở Option C dù note Slide tồn tại (trong khi thanh search thường ở Option A lại tìm thấy).
   - Tester phiên Trân không tìm được email cũ ở Option A và **bị khựng, không xem lại được nội dung email** ở Option C.

---

## 3. Quyết định Next Change (Một thay đổi tập trung cho vòng lặp sau)

Nhóm **không** vội coi một phương án nào đã hoàn chỉnh để phát hành, mà chốt **01 quyết định Next Change hợp nhất có chọn lọc trên nền Option B (`StickySync v7`)**:

> **Giữ nguyên bố cục thẻ giấy nhớ màu & lịch trình *"Hôm nay"* của Option B làm giao diện chính (loại bỏ mô hình 4 tab và cắt bỏ tính năng quản lý "Từ điển từ khóa viết tắt AI" ở Option C), đồng thời thực hiện 3 điều chỉnh tập trung vào đúng điểm gãy đã quan sát:**
> 1. **Nhập & hẹn nhắc tức thì, trực quan nhiều mốc:** Hỗ trợ nhận diện từ khóa thời gian tự nhiên khi gõ (`"mai"` → *ngày mai*, `"17h"` → *nhắc trước 1 tiếng*, nhiều mốc giờ trong 1 note) kèm tick **Đã xong** trực tiếp trên thẻ, và sửa lại cụm chọn ngày/giờ nhắc theo chiều tự nhiên (gợi ý sẵn chip giờ + chạm là thêm, không bắt chọn giờ rồi mới bấm *"Thêm lần nhắc"*).
> 2. **Tìm kiếm thông minh hiểu viết tắt ngầm & mở xem lại rõ nguồn Email/Slide:** Nâng cấp thanh tìm kiếm hiện tại (và/hoặc nút Trợ lý AI gọn một chạm ngay trên thanh search, không tách tab riêng) để gõ `"mk"` tìm ra `"mật khẩu"`, tìm ra **Slide** chính xác, và cho phép **mở xem lại rõ ràng nội dung email/ảnh gốc** chỉ với 1 chạm.
> 3. **Giảm nhiễu đối chiếu bắt buộc:** Vẫn lưu nguồn (*Obsidian, Zalo, Thư viện ảnh*) và bản gốc ở lớp chi tiết khi cần kiểm chứng/khôi phục, nhưng không ép người dùng phải đọc hay bấm xác nhận sửa viết tắt trên màn hình chính.

---

## 4. Những ẩn số Still Unproven sau 3 phiên

1. **Giới hạn độ đơn giản khi thêm AI & tìm kiếm nhanh:** Nếu gắn thêm nút **Trợ lý AI** và thanh thao tác hẹn giờ nhanh vào nền giao diện thẻ màu của Option B, giao diện có giữ được sự *"đơn giản, dễ xài"* như Vũ Gia Linh và tester của Đạt kỳ vọng hay lại bắt đầu gây rối mắt?
2. **Xử lý viết tắt ngầm vs hiển thị trực tiếp:** Nếu chỉ giải mã viết tắt ngầm ở tầng tìm kiếm (`"mk"` → `"mật khẩu"`) và nhận diện thời gian (`"mai"`, `"t5"`), thì với các ghi chú viết tắt bộc phát khác (như `"nhắn H gửi sl t5"`), người dùng khi mở lại sau vài ngày có tự đọc hiểu được không nếu không có AI viết lại câu?
3. **Cách hiển thị thông tin nhạy cảm & email cũ:** Khi tìm ra **mật khẩu email** hoặc **email cũ**, người dùng thích xem nội dung trực tiếp ngay trên kết quả tìm kiếm hay thích cơ chế che mặc định rồi bấm 1 chạm để mở xem?
4. **Độ chính xác khi tự bắt nhiều mốc nhắc:** Khi hệ thống tự tạo nhắc trước hạn 1 tiếng hoặc tách nhiều mốc giờ từ câu tự do, tỷ lệ bắt nhầm hoặc thông báo dồn dập có làm người dùng tắt luôn thông báo (lặp lại lỗi *miss* việc ở Ngày 17) hay không?
