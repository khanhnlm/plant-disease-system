# Plant Disease System V2 🌱

Dự án Hệ thống Theo dõi và Phân tích Tình trạng Cây trồng IoT (Internet of Things) sử dụng ESP32, kết hợp khả năng giám sát môi trường, phân tích AI và điều khiển tưới tiêu tự động.

## 🌟 Các Tính Năng Nổi Bật

- **Giám sát Môi trường theo Thời gian thực:** Đọc dữ liệu nhiệt độ, độ ẩm không khí (cảm biến DHT11) và độ ẩm đất liên tục.
- **Phân tích Bằng AI (Gemini):** Tích hợp Google Gemini AI để lấy dự báo thời tiết và đưa ra lời khuyên hoặc phân tích tình trạng cây trồng.
- **Lưu trữ Dữ liệu Đám mây:** Tự động đồng bộ và ghi lại dữ liệu cảm biến (Nhiệt độ, Độ ẩm, Độ ẩm đất) lên **Google Sheets** thông qua Google Apps Script.
- **Hệ thống Cảnh báo & Điều khiển qua Telegram:** Tích hợp Telegram Bot để gửi báo cáo hàng ngày, gửi cảnh báo khi phát hiện bất thường và cho phép người dùng kiểm tra trạng thái từ xa.
- **Tưới tiêu Tự động:** Tích hợp module Máy Bơm Nước (Water Pump) dựa trên ngưỡng độ ẩm đất.
- **Web Dashboard Nội bộ:** Cung cấp giao diện web trực quan cục bộ (Web Server) để theo dõi các thông số môi trường trực tiếp từ trình duyệt.
- **Hỗ trợ Đa Nền Tảng (ESP32 / ESP32-CAM):** Mã nguồn hỗ trợ cả 2 môi trường biên dịch cho board mạch ESP32 tiêu chuẩn và ESP32-CAM (nếu có các tác vụ phân tích hình ảnh cây trồng).

## 💻 Cấu Trúc Phần Cứng (Hardware)

- **Vi điều khiển chính:** ESP32 DOIT DevKit V1 / ESP32-CAM.
- **Cảm biến Môi trường:** DHT11 (Temperature & Humidity Sensor).
- **Cảm biến Độ ẩm Đất:** Soil Moisture Sensor (Analog).
- **Cơ cấu Chấp hành:** Relay Module + Máy bơm nước 5V/12V.

## 🛠 Nền Tảng & Thư Viện (Technologies)

Dự án được xây dựng trên nền tảng **PlatformIO** (Framework Arduino) với các thư viện chính:
- `ArduinoJson`: Xử lý dữ liệu JSON (Giao tiếp với API, AI, Sheets).
- `UniversalTelegramBot`: Tương tác với Telegram API.
- `DHT sensor library`: Đọc dữ liệu DHT11.
- `TFT_eSPI` & `TJpg_Decoder`: (Dành riêng cho ESP32-CAM xử lý hình ảnh).

## 🚀 Hướng Dẫn Cài Đặt

1. **Chuẩn bị phần mềm**: Cài đặt [VS Code](https://code.visualstudio.com/) và tiện ích mở rộng [PlatformIO IDE](https://platformio.org/).
2. **Cấu hình**: Cập nhật thông tin cấu hình vào file `include/config.h` (hoặc thông qua WiFi Manager / tệp `.env` nếu có cấu hình ẩn):
   - `WIFI_SSID` và `WIFI_PASSWORD`
   - `TELEGRAM_BOT_TOKEN` và `CHAT_ID`
   - Khóa API của Google Gemini
   - Google Script Web App URL (Để lưu dữ liệu Google Sheets)
3. **Mã Google Apps Script**: Tệp `Google_Script.js` đính kèm trong thư mục gốc là đoạn mã Apps Script cần được triển khai trên Google Drive của bạn (Deploy as Web App) để xử lý việc ghi dữ liệu vào Google Sheets.
4. **Biên dịch và Nạp (Upload)**: Cắm mạch ESP32 vào máy tính và nhấn nút `Upload` trên thanh công cụ của PlatformIO.

---
*Phát triển bởi khanhnlm.*
