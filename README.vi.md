<h1 align="center">Auto Vibes: AI Video Automation &amp; Downloader</h1>

<p align="center"><b>Biến Vibes AI thành xưởng tạo ảnh và video hàng loạt - dán prompt, bấm Bắt đầu, kết quả tự lưu về máy.</b></p>

<p align="center">
  <a href="README.md">English</a> ·
  <b>Tiếng Việt</b>
</p>

<p align="center">
  <a href="https://chromewebstore.google.com/detail/auto-meta-automation-for/bchhcfjoloinebjpbfklckgohpjehdmf"><img alt="Cài từ Chrome Web Store" src="https://img.shields.io/badge/Chrome%20Web%20Store-Th%C3%AAm%20v%C3%A0o%20Chrome-4285F4?style=for-the-badge&logo=googlechrome&logoColor=white"></a>
  <a href="https://duckspace.net/auto-vibes/"><img alt="Trang web" src="https://img.shields.io/badge/Trang%20web-duckspace.net-E8590C?style=for-the-badge"></a>
</p>

<p align="center"><a href="https://duckspace.net/auto-vibes/"><img alt="Auto Vibes: Tự động hoá &amp; tải video AI hàng loạt trên Meta Vibes" src="docs/screenshots/vi/cover.webp" width="860"></a></p>

Tiện ích Chrome tự động hoá Meta Vibes (vibes.ai): tạo video và ảnh AI hàng loạt từ danh sách prompt, có hàng chờ, ảnh tham chiếu theo vai trò và tự tải về.

**Hướng dẫn đầy đủ, ảnh và video: [duckspace.net/auto-vibes](https://duckspace.net/auto-vibes/)**

> **Tên cũ: "Auto Meta - Tự động hóa cho Meta AI".** Auto Vibes là tên và phiên bản mới của chính tiện ích này, vẫn cùng mục trên Chrome Web Store. Bản hiện tại chạy trên **vibes.ai** (không còn chạy trên meta.ai/media).

---

## Bắt đầu

1. **Đăng nhập Vibes AI** - Đăng nhập tài khoản Vibes AI (Facebook / Instagram) của bạn trên vibes.ai trong Chrome. Ô trạng thái trên thanh trên hiện tên tài khoản khi đã kết nối.
2. **Mở bảng điều khiển** - Bấm biểu tượng Auto Vibes trên thanh công cụ (hoặc nút nổi trên vibes.ai) và đăng nhập Google để xác định gói.
3. **Dán prompt &amp; bấm Bắt đầu** - Chọn Vibes Ảnh hoặc Vibes Video, dán prompt, chỉnh tỷ lệ khung, số lượng, độ phân giải rồi Thêm hàng chờ và bấm Bắt đầu. Kết quả về Downloads theo từng tác vụ.

[Cài từ Chrome Web Store](https://chromewebstore.google.com/detail/auto-meta-automation-for/bchhcfjoloinebjpbfklckgohpjehdmf) · [Xem video hướng dẫn](https://www.youtube.com/watch?v=qTh2PDmVbgg)

---

## Tính năng

Dữ liệu trong ảnh là dữ liệu mẫu.

### Vibes Ảnh - ảnh hàng loạt

Văn bản → ảnh và ảnh → ảnh, tối đa 4 ảnh mỗi prompt, tỷ lệ 9:16, 16:9 hoặc 1:1. Mỗi dòng có ba ô tham chiếu **Nhân vật / Bối cảnh / Phong cách**; bảng hiện ảnh kết quả, thời gian tạo và trạng thái từng dòng.

<img alt="Auto Vibes: Vibes Ảnh - ảnh hàng loạt" src="docs/screenshots/vi/image.webp" width="760">

### Vibes Video - video hàng loạt

Văn bản → video và ảnh → video ở 480p hoặc 720p, tối đa 4 video mỗi prompt. Tham chiếu bằng **Ảnh đầu / Ảnh cuối** hoặc 3 ảnh thành phần; nạp nhiều ảnh một lần và phân bổ tự động: chỉ ảnh đầu, 1 đầu - N cuối, N đầu - 1 cuối, nối tiếp 1:2→2:3, cặp đôi 1:2→3:4. Video xong, bấm ▶ để mở.

<img alt="Auto Vibes: Vibes Video - video hàng loạt" src="docs/screenshots/vi/video.webp" width="760">

### Kho ảnh tự khớp prompt

Kho ảnh tham chiếu dùng chung, tự gán ảnh vào dòng khi prompt nhắc tới tên ảnh, theo từ khoá hoặc đúng nguyên tên. Cột đánh giá cho biết tên nào dễ nhầm. Tên có đuôi như `anna_char`, `beach_scene`, `shot1_start` tự vào đúng ô.

<img alt="Auto Vibes: Kho ảnh tự khớp prompt" src="docs/screenshots/vi/library.webp" width="760">

### Hàng chờ nhiều tác vụ

Mỗi lần Thêm hàng chờ là một tác vụ giữ nguyên cấu hình lúc thêm. Đổi tên tác vụ và thư mục con, đặt lại, bỏ qua hoặc xoá; tạm dừng và tiếp tục cả lô. Gói Lite và Plus giữ 10 tác vụ, Max không giới hạn.

<img alt="Auto Vibes: Hàng chờ nhiều tác vụ" src="docs/screenshots/vi/queue.webp" width="760">

### Xuất và nhập lại prompt

Lọc bảng theo trạng thái, xem lý do lỗi ngay dưới dòng, chạy lại lỗi hoặc chạy các dòng đã chọn. Xuất prompt ra tệp để sửa, nhập lại thì chỉ dòng đã đổi prompt mới về trạng thái chờ để tạo lại.

<img alt="Auto Vibes: Xuất và nhập lại prompt" src="docs/screenshots/vi/prompts.webp" width="760">

### Xem ảnh lớn

Bấm một ảnh kết quả để xem cỡ lớn kèm prompt, chuyển ảnh bằng phím ← →, mở thư mục chứa tệp ngay từ trình xem.

<img alt="Auto Vibes: Xem ảnh lớn" src="docs/screenshots/vi/viewer.webp" width="760">

### Nhật ký chạy

Nhật ký ghi từng bước của lô: dòng nào bắt đầu, xong bao nhiêu tệp, lỗi gì và lần thử lại thứ mấy. Tự mở khi có lỗi, sao chép hoặc tải về dạng TXT.

<img alt="Auto Vibes: Nhật ký chạy" src="docs/screenshots/vi/log.webp" width="760">

### Đặt tên tệp &amp; tải xuống

Lưu thẳng hoặc mỗi tác vụ một thư mục trong Downloads. Tên tệp theo mẫu (số thứ tự, prompt, thời gian, ngày, tiền tố) hoặc tự chỉnh, có xem trước; video tự thêm đuôi `_480p` / `_720p`. Giao diện 11 ngôn ngữ.

<img alt="Auto Vibes: Đặt tên tệp &amp; tải xuống" src="docs/screenshots/vi/settings.webp" width="760">

---

## Các gói

Gói Basic miễn phí không chạy được việc tạo trên Vibes AI - cần Lite trở lên. Gói chỉ trả cho công cụ tự động hoá; lượng tạo phụ thuộc tài khoản Vibes AI của bạn. Không tự gia hạn. Xem giá và thanh toán ngay trong tiện ích.

| Gói | Bao gồm |
|---|---|
| **Lite** | Tạo ảnh &amp; video trên Vibes AI · 10 luồng, không giới hạn prompt, 10 tác vụ · 4 ảnh / 4 video mỗi prompt · Mọi chế độ tham chiếu, tự thử lại lỗi · Chỉ dùng cho tiện ích (không gồm ứng dụng máy tính) |
| **Plus** | Mọi thứ của Lite · Dùng cả [G-Labs Studio](https://duckspace.net/g-labs-studio/) gói Plus: Google Flow, Grok, GPT Image 2, workflow, dựng video |
| **Max** | Mọi thứ của Plus · Hàng chờ không giới hạn, tối đa 1000 luồng · [G-Labs Studio](https://duckspace.net/g-labs-studio/) gói Max, gồm máy chủ MCP &amp; REST API |

---

## Yêu cầu và thông tin

| | |
|---|---|
| **Cần cài sẵn** | Google Chrome |
| **Tài khoản** | Tài khoản Vibes AI (Facebook / Instagram) đăng nhập trên vibes.ai + đăng nhập Google để xác định gói |
| **Quyền tiện ích** | Lưu trữ, tải xuống, đăng nhập Google; chỉ truy cập vibes.ai, máy chủ bản quyền và googleapis.com (đọc email) |
| **Ảnh tham chiếu** | Ảnh lớn hơn 3,8 MB tự thu nhỏ trước khi tải lên |
| **Ngôn ngữ** | 11 ngôn ngữ, gồm Tiếng Việt và English |
| **Phiên bản** | [Xem bản mới nhất trên Chrome Web Store](https://chromewebstore.google.com/detail/auto-meta-automation-for/bchhcfjoloinebjpbfklckgohpjehdmf) · Chrome tự cập nhật |

---

## Quyền truy cập và quyền riêng tư

| Quyền | Để làm gì |
|---|---|
| `storage`, `unlimitedStorage` | Lưu prompt, hàng chờ, kho ảnh tham chiếu (lưu dạng ảnh), cài đặt và phiên làm việc trong trình duyệt; hạn mức mở rộng giúp kho ảnh không bị mất ngầm. |
| `alarms` | Bộ hẹn giờ nhẹ giữ engine chạy ổn định khi bảng điều khiển ở nền. |
| `downloads`, `downloads.open` | Lưu kết quả vào thư mục Downloads và mở tệp ngay từ bảng kết quả. |
| `identity`, `identity.email` | Đăng nhập Google và đọc email tài khoản để xác định gói bản quyền. |
| `https://vibes.ai/*` | Chạy việc tạo trên phiên vibes.ai của chính bạn. |
| `https://glab.duckmartians.info/*` | Máy chủ bản quyền - chỉ kiểm tra gói và giới hạn của gói. |
| `https://www.googleapis.com/*` | Đọc email tài khoản Google một lần sau khi đăng nhập. |

Prompt, ảnh, video, hàng chờ, kho ảnh và cài đặt **nằm trong trình duyệt của bạn**; việc tạo đi thẳng từ phiên vibes.ai của bạn. Máy chủ bản quyền chỉ nhận email Google, token đăng nhập (dùng tạm) và một mã cài đặt ngẫu nhiên. Tiện ích không tải mã từ xa.

---

## Nơi lưu dữ liệu

| Dữ liệu | Vị trí |
|---|---|
| Ảnh đã tạo | Mặc định `Downloads/AutoVibes/Image` (lưu thẳng, hoặc mỗi tác vụ một thư mục con) |
| Video đã tạo | Mặc định `Downloads/AutoVibes/Video` (lưu thẳng, hoặc mỗi tác vụ một thư mục con) |
| Prompt, hàng chờ, kho ảnh, cài đặt, phiên làm việc | Bộ nhớ cục bộ của tiện ích trong Chrome (`chrome.storage.local`) |

Hết hạn gói thì tiện ích về gói Basic; dữ liệu trong trình duyệt vẫn giữ nguyên.

---

## Khắc phục sự cố

**"Chưa đăng nhập trên tab vibes.ai"** - đăng nhập Vibes AI trên thẻ vibes.ai, tiện ích sẽ tự nhận. Bấm vào ô **Tài khoản Vibes** để kiểm tra lại.

**"Không kết nối được với tab vibes.ai"** - tải lại (F5) thẻ vibes.ai rồi bấm Bắt đầu lại. Đừng đóng thẻ vibes.ai khi lô đang chạy.

**Bấm Bắt đầu không chạy / hiện yêu cầu nâng cấp** - gói Basic không tạo được trên Vibes AI. Xem huy hiệu gói ở thanh trên; sau khi thanh toán, bấm **Làm mới trạng thái**.

**Bị đăng xuất với "PHÁT HIỆN XUNG ĐỘT"** - bản quyền vừa đăng nhập ở thiết bị khác. Đăng nhập lại để tiếp tục trên máy này.

**Chrome hỏi nơi lưu cho từng file** - vào `chrome://settings/downloads` và tắt **Hỏi vị trí lưu mỗi tệp trước khi tải xuống**.

**Một dòng lỗi vi phạm chính sách** - Vibes AI chặn nội dung (thường do người nổi tiếng, bạo lực, trẻ em hoặc nội dung tình dục trong prompt hoặc ảnh tham chiếu). Sửa lại rồi chạy lại dòng đó.

---

<sub>Auto Vibes là công cụ độc lập, không liên kết, không được Meta hay Vibes AI tài trợ hoặc xác nhận. Meta, Vibes, Facebook và Instagram là nhãn hiệu của Meta Platforms, Inc.</sub>

---

## Câu hỏi thường gặp

**Dùng miễn phí được không?**<br>
Không. Gói Basic không chạy được việc tạo trên Vibes AI; cần gói Lite trở lên.

**Cần tài khoản gì?**<br>
Tài khoản Vibes AI (Facebook / Instagram) đăng nhập trên vibes.ai trong cùng trình duyệt, và tài khoản Google để xác định gói bản quyền.

**Mua gói có được tạo không giới hạn không?**<br>
Không. Ảnh và video do tài khoản Vibes AI của bạn tạo, theo hạn mức của tài khoản đó. Gói chỉ quyết định số luồng, số prompt, số tác vụ và các chế độ được mở.

**Video độ phân giải bao nhiêu?**<br>
480p hoặc 720p, tối đa 4 video mỗi prompt.

**Đóng bảng điều khiển thì lô có dừng không?**<br>
Không. Lô chạy ngay trong thẻ vibes.ai nên vẫn tiếp tục. Prompt, hàng chờ và ảnh tham chiếu được lưu lại và khôi phục khi mở lại bảng điều khiển. Đừng đóng thẻ vibes.ai khi đang chạy.

**Kết quả lưu ở đâu?**<br>
Trong thư mục Downloads của Chrome - lưu thẳng hoặc mỗi tác vụ một thư mục con. Bấm ảnh để xem lớn, bấm ▶ để mở video, hoặc nút thư mục để mở nơi lưu.

**Sửa prompt rồi tạo lại có phải nhập từ đầu không?**<br>
Không. Bấm Xuất prompt, sửa trong tệp rồi Nhập lại prompt: chỉ dòng có prompt đã đổi mới về trạng thái chờ để tạo lại, dòng giữ nguyên không bị đụng tới.

**Dữ liệu của tôi đi đâu?**<br>
Prompt, ảnh, video, hàng chờ, kho ảnh và cài đặt nằm trong trình duyệt của bạn; việc tạo đi thẳng từ phiên vibes.ai của bạn. Máy chủ bản quyền chỉ nhận email Google, token đăng nhập (dùng tạm) và một mã cài đặt ngẫu nhiên. Xem [Chính sách quyền riêng tư](https://duckspace.net/privacy.html#vi).

**Auto Meta là gì?**<br>
Là tên và phiên bản cũ của chính tiện ích này (chỉ tạo ảnh trên meta.ai). Bản hiện tại là Auto Vibes, cùng mục trên Chrome Web Store.

**Xem giá và thanh toán ở đâu?**<br>
Xem giá và mua ngay trong tiện ích (bấm Nâng cấp ở thanh trên). Gói kích hoạt trên tài khoản bạn đăng nhập; bấm Làm mới trạng thái sau 1-3 phút.

**Đã có gói Plus/Max của G-Labs Studio?**<br>
Đăng nhập cùng tài khoản Google là dùng được Auto Vibes - gói Plus và Max dùng được cả ứng dụng máy tính lẫn tiện ích.

**Hết hạn gói thì sao?**<br>
Gói không tự gia hạn. Hết hạn thì tiện ích về gói Basic (không chạy được việc tạo); dữ liệu trong trình duyệt vẫn giữ nguyên.

**Có hoàn tiền không?**<br>
Có, trong 24 giờ đầu sau khi thanh toán. Chi tiết ở [Chính sách hoàn tiền](https://duckspace.net/refunds.html#vi).

---

## Tài liệu

- [Hướng dẫn chi tiết](docs/GUIDE.vi.md): từng trang, từng tuỳ chọn và mẹo dùng

---

## Công cụ khác

- [Auto Flow](https://duckspace.net/auto-flow/)
- [Auto Vids](https://duckspace.net/auto-vids/)
- [G-Labs Studio](https://duckspace.net/g-labs-studio/)
- [Auto Pics](https://duckspace.net/auto-pics/)
- [Xem mọi ứng dụng](https://duckspace.net/apps/)

---

<p align="center"><a href="https://duckspace.net/">duckspace.net</a> · <a href="https://www.youtube.com/@duckmartians">YouTube</a> · <a href="https://t.me/+eXFkN4vi1Tg3Zjg9">Telegram</a></p>

<sub>Auto Vibes là công cụ độc lập, không liên kết và không được Meta hay Vibes AI tài trợ hoặc xác nhận. Meta, Vibes, Facebook và Instagram là thương hiệu của Meta Platforms, Inc. Bạn tự chịu trách nhiệm tuân thủ điều khoản của Vibes AI.</sub>
