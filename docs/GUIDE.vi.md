# Auto Vibes: hướng dẫn chi tiết

[Về README](../README.vi.md) · [duckspace.net/auto-vibes](https://duckspace.net/auto-vibes/)

---

## Thêm từ Chrome Web Store

Mở **[trang Chrome Web Store](https://chromewebstore.google.com/detail/auto-meta-automation-for/bchhcfjoloinebjpbfklckgohpjehdmf)** bằng Google Chrome rồi bấm **Thêm vào Chrome**. Chrome tự cập nhật tiện ích. Tên đầy đủ hiện trên cửa hàng và trong `chrome://extensions` là **Auto Vibes x G-Labs Automation**.

---

## Đăng nhập &amp; chọn gói

Bạn cần hai tài khoản:

- **Tài khoản Vibes AI** (Facebook / Instagram) đăng nhập trên **vibes.ai** trong cùng trình duyệt - ảnh và video do *chính tài khoản Vibes của bạn* tạo, theo hạn mức của tài khoản đó.
- **Tài khoản Google** - bấm **Đăng nhập với Google** trong bảng điều khiển để tiện ích xác định gói bản quyền. Chưa đăng nhập thì không thể bắt đầu.

Gói **Basic** miễn phí **không chạy được việc tạo** trên Vibes AI - cần gói **Lite** trở lên. Gói chỉ trả cho công cụ tự động hoá, **không** có nghĩa là tạo không giới hạn. Gói không tự gia hạn.

| Gói | Bao gồm |
|---|---|
| **Lite** | Tạo ảnh &amp; video trên Vibes AI · 10 luồng · không giới hạn prompt · 10 tác vụ trong hàng chờ · 4 ảnh / 4 video mỗi prompt · mọi chế độ tham chiếu · tự thử lại lỗi · chỉ dùng cho tiện ích |
| **Plus** | Mọi thứ của Lite + ứng dụng máy tính G-Labs Studio (gói Plus) |
| **Max** | Mọi thứ của Plus · hàng chờ không giới hạn, tối đa 1000 luồng · G-Labs Studio gói Max, gồm máy chủ Webhook API |

Gói có thời hạn 1 tháng, 6 tháng hoặc 1 năm. Mua ngay trong tiện ích: bấm **huy hiệu gói** ở thanh trên → **Nâng cấp**. Xem giá và thanh toán ngay tại đó. Thanh toán xong đợi 1-3 phút rồi bấm **Làm mới trạng thái**. Nâng Plus → Max giữa kỳ chỉ tính phần chênh theo số ngày còn lại.

Đã có gói **Plus / Max của G-Labs Studio**? Đăng nhập cùng tài khoản Google - hai gói này dùng được cả ứng dụng máy tính lẫn tiện ích. Mỗi bản quyền chạy trên một thiết bị tại một thời điểm: đăng nhập ở nơi khác sẽ đăng xuất phiên này.

---

## Lần chạy đầu tiên

1. **Mở [vibes.ai](https://vibes.ai)** trong Chrome và đăng nhập tài khoản Vibes AI.
2. **Mở bảng điều khiển** - bấm biểu tượng **Auto Vibes** trên thanh công cụ, hoặc nút nổi phát sáng ở góc dưới phải trang vibes.ai (kéo được tới chỗ khác). Bảng điều khiển mở trong một cửa sổ riêng.
3. **Đăng nhập với Google** ở thanh trên. Ô **Tài khoản Vibes** phải hiện *Đã đăng nhập*; nếu chưa, bấm vào ô đó để mở hoặc kiểm tra lại thẻ vibes.ai.
4. **Chọn trang** - **Vibes Ảnh** hoặc **Vibes Video**.
5. **Dán prompt** (hoặc **Nhập TXT**), chọn **1 dòng / prompt** hoặc **Tách theo dòng trống** cho prompt nhiều dòng. Chỉnh model, tỷ lệ khung, số lượng, độ phân giải (video), số luồng và độ trễ.
6. Bấm **BẮT ĐẦU**. Mỗi prompt thành một dòng trong bảng, kết quả xong tới đâu tự lưu vào thư mục Downloads tới đó.

---

## Tính năng

- **Hai trang tạo, một hàng chờ** - Vibes Ảnh (văn bản → ảnh, ảnh → ảnh) và Vibes Video (văn bản → video, ảnh → video), tối đa 4 kết quả mỗi prompt.
- **Tham chiếu theo vai trò** - ảnh có ô **Nhân vật / Bối cảnh / Phong cách**; video dùng **Ảnh đầu / Ảnh cuối** hoặc **3 ảnh thành phần**.
- **Phân bổ ảnh tự động** - nạp nhiều ảnh rồi rải vào các dòng: *Chỉ ảnh đầu*, *1 Đầu - N Cuối*, *N Đầu - 1 Cuối*, *Nối tiếp (1:2→2:3)*, *Cặp đôi (1:2→3:4)*.
- **Kho ảnh tự khớp prompt** - kho ảnh tham chiếu dùng chung, tự gán ảnh vào dòng **theo từ khoá** hoặc **chính xác** theo tên; tên như `anna_char`, `beach_scene`, `shot1_start` tự vào đúng ô.
- **Hàng chờ nhiều tác vụ** - đặt tên tác vụ, mỗi tác vụ một cấu hình riêng; tạm dừng, tiếp tục, đặt lại hoặc bỏ qua cả tác vụ trong **Quản lý hàng chờ**.
- **Mỗi prompt là một dòng** - sửa, sắp xếp, chạy lại hoặc xoá từng dòng; **Chạy lại lỗi** hoặc **Chạy đã chọn**; lọc theo trạng thái. Từ gói Lite, lỗi tạm thời được tự thử lại.
- **Không mất việc** - engine chạy trong thẻ vibes.ai nên đóng bảng điều khiển lô vẫn chạy tiếp; prompt, hàng chờ và kết quả được khôi phục khi mở lại.
- **Tự lưu theo tác vụ** - lưu thẳng hoặc mỗi tác vụ một thư mục con, tên tệp theo mẫu; bấm vào kết quả để mở tệp.
- **Giao diện 11 ngôn ngữ**, gồm Tiếng Việt và English.

---

## Các trang

### 🖼 Vibes Ảnh

Tạo hàng loạt văn bản → ảnh và ảnh → ảnh. Chọn model, tỷ lệ khung, số ảnh mỗi prompt (1-4), số luồng và độ trễ giữa các luồng. Mỗi dòng có thể gắn ảnh tham chiếu **Nhân vật / Bối cảnh / Phong cách** - thêm từng dòng, lấy từ kho ảnh, hoặc dùng **Nạp ảnh phân bổ**. Ảnh tham chiếu trên 3,8 MB được tự thu nhỏ trước khi tải lên.

### 🎬 Vibes Video

Tạo hàng loạt văn bản → video và ảnh → video ở **480p hoặc 720p**, tối đa 4 video mỗi prompt. Chọn chế độ tham chiếu: **Ảnh đầu / Ảnh cuối** (kèm các kiểu phân bổ ở trên) hoặc **3 ảnh thành phần**. Tên tệp luôn được thêm hậu tố `_480p` / `_720p`.

### 📋 Quản lý hàng chờ

Bấm **Thêm hàng chờ** để lưu prompt + cấu hình hiện tại thành một tác vụ có tên. Quản lý hàng chờ hiện tên, cấu hình, số prompt, đường dẫn lưu và trạng thái của từng tác vụ; cho phép sửa, đặt lại (xoá kết quả cũ của tác vụ rồi chạy lại từ đầu), bỏ qua hoặc xoá. Gói Lite và Plus giữ tối đa 10 tác vụ; Max không giới hạn.

### 🗂 Kho ảnh tham chiếu

Kho ảnh tham chiếu dùng chung cho cả hai trang. Thêm ảnh, xem đánh giá đặt tên có dễ khớp không, rồi **Thêm vào dòng đã chọn** hoặc bật **Tự động gán ảnh vào dòng theo prompt** (theo từ khoá: gõ ≥3 ký tự đầu của một từ trong tên ảnh là khớp; chính xác: prompt phải ghi đúng nguyên tên ảnh).

### ⚙ Cài đặt

Mẫu **Đặt tên file** - *Mặc định* `{row}_{prompt}_{slot}`, *Thời gian*, *Chỉ số*, *Tiền tố + Số*, *Ngày + Prompt* hoặc *Tùy chỉnh* - kèm tiền tố, số chữ số tối thiểu, ký tự phân cách, độ dài tối đa nội dung và ô xem trước. Ngôn ngữ giao diện chọn ở thanh trên.
