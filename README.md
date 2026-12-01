# Bộ workflow n8n

Kho lưu trữ các workflow n8n phục vụ chăm sóc khách hàng trên Facebook Messenger và tự động tạo, đăng video lên nhiều nền tảng.

## Danh sách workflow

| Workflow | Mô tả |
| --- | --- |
| [`Workflow chatbot fanpage Facebook.json`](<Workflow chatbot fanpage Facebook.json>) | Chatbot cho fanpage Nhà Máy Xốp: nhận sự kiện Messenger qua webhook, xử lý nội dung bằng AI, lưu ngữ cảnh hội thoại và gửi phản hồi. Workflow có các nhánh xử lý văn bản và hình ảnh. |
| [`Workflow tạo video tự động đăng đa nền tảng.json`](<Workflow tạo video tự động đăng đa nền tảng.json>) | Đọc dữ liệu từ Google Sheets, hỗ trợ tạo nội dung và tư liệu video, ghép video/phụ đề, lưu trữ trên S3 và đăng lên LinkedIn, YouTube, Facebook Page và TikTok. Workflow có lịch chạy chính lúc 05:45 và một lịch dọn dữ liệu trên bucket. |

## Ảnh workflow

### Chatbot fanpage Facebook

![Sơ đồ workflow chatbot fanpage Facebook](<Workflow chatbot fanpage Facebook.png>)

### Tạo video và đăng đa nền tảng

![Sơ đồ workflow tạo video tự động](<Workflow tạo video tự động đăng đa nền tảng.png>)

## Yêu cầu và tích hợp

Các workflow cần một instance n8n tương thích với phiên bản node được dùng trong file export. Tùy workflow, bạn cần cấu hình:

- **Chatbot:** Facebook Graph API/Messenger, OpenAI, PostgreSQL, Google Drive và Redis. Một số nhánh dùng các node LangChain và node Code có nạp thư viện Redis.
- **Tạo video:** Google Sheets, S3-compatible storage, LinkedIn, YouTube, Facebook Graph API và TikTok; cùng các API/dịch vụ HTTP để tạo nội dung, hình ảnh, giọng nói, phụ đề và xử lý video. Workflow gọi dịch vụ FFmpeg/caption riêng qua HTTP.
- **Node cộng đồng:** workflow video có node TikTok; hãy cài đúng community node trong n8n trước khi import hoặc kích hoạt workflow.

Bạn cũng cần chuẩn bị tài khoản, API key/token, thông tin bucket, bảng tính và các URL dịch vụ tương ứng. Tạo thông tin xác thực trong **Credentials** của n8n, sau đó gán chúng cho các node; cập nhật các ID, URL và cấu hình riêng của môi trường trong workflow khi cần.

## Cài đặt

1. Tải file JSON của workflow cần dùng về máy.
2. Trong n8n, chọn **Import from File** và nhập file JSON.
3. Mở workflow, cấu hình Credentials và kiểm tra các URL, webhook, bảng tính, bucket cùng các dịch vụ bên ngoài.
4. Chạy thử từng nhánh với dữ liệu mẫu; xác nhận webhook và lịch chạy theo múi giờ của instance n8n.
5. Chỉ kích hoạt workflow sau khi xác minh các node và quyền truy cập cần thiết.

## Lưu ý bảo mật và vận hành

- File export chatbot hiện có thông tin xác thực/khóa truy cập được nhúng trực tiếp trong cấu hình. Hãy thu hồi hoặc thay mới các giá trị đó trước khi dùng/chia sẻ workflow, rồi chuyển sang Credentials hoặc cơ chế quản lý secret an toàn. Không đưa giá trị bí mật vào README.
- Workflow chatbot có một số node đang bị vô hiệu hóa. Hãy xem lại trạng thái và kết nối của từng node trước khi bật các nhánh tương ứng.
- Lịch chạy video phụ thuộc múi giờ của n8n. Kiểm tra cấu hình **Timezone** của instance nếu cần chạy vào giờ địa phương khác.
- Các dịch vụ ngoài (AI, lưu trữ, tạo nội dung và xử lý video) có thể cần gói dịch vụ, giới hạn sử dụng hoặc cấu hình mạng riêng.
