# Hệ thống AI Automation & Multi-Agent Workflows (n8n)

Kho lưu trữ các kiến trúc workflow tự động hóa ứng dụng AI (n8n, LangChain, LLM APIs, Redis, S3/MinIO) phục vụ chăm sóc khách hàng đa phương thức và sản xuất, phân phối nội dung đa nền tảng.

---

## Tổng quan Dự án & Sản phẩm Triển khai Thực tế

| Dự án / Workflow | Kiến trúc & Điểm nhấn Kỹ thuật | Kênh Triển khai Thực tế (Live Production) |
| :--- | :--- | :--- |
| **1. Hệ thống Tự động Tạo & Đăng tải Video Đa nền tảng**<br>[`Workflow tạo video tự động đăng đa nền tảng.json`](<Workflow tạo video tự động đăng đa nền tảng.json>) | • Đọc dữ liệu kịch bản từ Google Sheets, tự động hóa quy trình tạo nội dung, hình ảnh, giọng đọc (TTS) và phụ đề bằng AI.<br>• Gọi dịch vụ xử lý media (FFmpeg) qua HTTP để ghép nối video/audio và lưu trữ trên S3/MinIO.<br>• Lập lịch tự động xuất bản (05:45 hàng ngày) và dọn dẹp dữ liệu bucket định kỳ. | • [YouTube Shorts (`@villastonevn`)](https://youtube.com/@villastonevn/shorts)<br>• [TikTok (`@vn.villastone`)](https://tiktok.com/@vn.villastone)<br>• [Facebook Page (`villastone.vn`)](https://facebook.com/villastone.vn)<br>• [LinkedIn (`tranvantrieuvillastonegroup`)](https://linkedin.com/in/tranvantrieuvillastonegroup) |
| **2. Hệ thống Chatbot AI Đa phương thức (Fanpage)**<br>[`Workflow chatbot fanpage Facebook.json`](<Workflow chatbot fanpage Facebook.json>) | • Tiếp nhận sự kiện Messenger qua Webhook, xử lý đa phương thức (văn bản, hình ảnh, giọng nói) với LangChain Agent.<br>• **Tối ưu trạng thái & chi phí:** Dùng Redis làm bộ đệm gom nhóm tin nhắn gửi liên tiếp (độ trễ 10s) để giảm số lần gọi LLM và tự động tạm dừng bot khi Admin phản hồi.<br>• Truy xuất danh mục sản phẩm từ Google Drive và gửi băng chuyền ảnh (Carousel) qua Facebook Graph API. | • [Facebook Fanpage (`xuongxopthp`)](https://facebook.com/xuongxopthp) |

---

## Kiến trúc Luồng xử lý (Workflow Architecture)

### 1. Hệ thống Tạo Video & Xuất bản Đa nền tảng
![Sơ đồ workflow tạo video tự động](<Workflow tạo video tự động đăng đa nền tảng/Ảnh workflow.png>)

### 2. Hệ thống Chatbot AI Chăm sóc Khách hàng
![Sơ đồ workflow chatbot fanpage Facebook](<Workflow chatbot fanpage Facebook/Ảnh workflow.png>)

---

## Công nghệ & Tích hợp Hệ thống

* **AI & Orchestration:** n8n, LangChain Agents, OpenAI / Gemini APIs, Structured JSON Output.
* **Database & Caching:** Redis (Message Debouncing & State Management), PostgreSQL (Conversation Memory), Google Sheets.
* **Storage & Media Processing:** S3-compatible Storage (MinIO), FFmpeg Service (qua HTTP API), Google Drive API.
* **Social & Messaging APIs:** Facebook Graph API (Messenger & Page Publishing), YouTube Data API, TikTok API (Community Node), LinkedIn API.

---

## Hướng dẫn Cài đặt & Triển khai

1. **Import Workflow:** Tải file `.json` tương ứng, mở n8n và chọn **Import from File**.
2. **Cài đặt Community Nodes:** Với workflow xuất bản video, cần cài đặt thêm community node hỗ trợ **TikTok** trong phần *Settings > Community Nodes* của n8n trước khi kích hoạt.
3. **Cấu hình Credentials:** Tạo các thông tin xác thực bảo mật trong mục **Credentials** của n8n (OpenAI/Gemini, Facebook Graph API, Google Drive/Sheets, Redis, PostgreSQL, S3/MinIO, YouTube, LinkedIn) và gán vào từng node tương ứng.
4. **Cấu hình Môi trường:** Cập nhật các tham số định danh (Sheet ID, Bucket name, Webhook URL, HTTP endpoint của dịch vụ FFmpeg) và kiểm tra cấu hình **Timezone** của instance n8n để đảm bảo lịch chạy (Cron) chính xác.
5. **Kiểm thử (Testing):** Chạy thử nghiệm từng nhánh xử lý với dữ liệu mẫu để xác minh luồng dữ liệu và xử lý ngoại lệ trước khi bật chế độ **Active**.

---

## Lưu ý Bảo mật & Vận hành

* **Quản lý Secret:** Toàn bộ API Key, Access Token và thông tin kết nối cơ sở dữ liệu cần được quản lý tập trung qua tính năng **Credentials** hoặc biến môi trường (Environment Variables) của n8n, tuyệt đối không lưu cứng (hardcode) trong cấu hình node.
* **Kiểm soát luồng:** Một số nhánh phụ trợ trong workflow Chatbot có thể đang ở trạng thái tạm tắt (Disabled) để phục vụ mục đích kiểm thử — cần rà soát kỹ logic kết nối trước khi đưa vào vận hành chính thức.
