# Giám sát nhiệt độ và độ ẩm

![Arduino](https://img.shields.io/badge/Arduino-00979D?style=for-the-badge&logo=arduino&logoColor=white)
![C++](https://img.shields.io/badge/C%2B%2B-00599C?style=for-the-badge&logo=cplusplus&logoColor=white)
![ESP8266](https://img.shields.io/badge/ESP8266-E7352C?style=for-the-badge&logo=espressif&logoColor=white)
![Blynk](https://img.shields.io/badge/Blynk-23C48E?style=for-the-badge&logo=blynk&logoColor=white)
![Adafruit](https://img.shields.io/badge/Adafruit-000000?style=for-the-badge&logo=adafruit&logoColor=white)

Dự án giám sát nhiệt độ và độ ẩm dùng NodeMCU ESP8266, cảm biến DHT11, màn hình OLED SSD1306 và nền tảng Blynk Edgent. Thiết bị đọc dữ liệu cảm biến, hiển thị trực tiếp trên OLED và đồng bộ dữ liệu lên Blynk thông qua các Virtual Pin.

## Tính năng

- Đọc nhiệt độ và độ ẩm từ cảm biến DHT11.
- Hiển thị nhiệt độ và độ ẩm trên màn hình OLED 128x32.
- Gửi dữ liệu lên Blynk:
  - `V0`: LED trạng thái kết nối.
  - `V1`: Nhiệt độ.
  - `V2`: Độ ẩm.
- Hỗ trợ Blynk Edgent để cấu hình WiFi, token và OTA.
- Cấu hình sẵn cho board NodeMCU ESP8266.

## Phần cứng

- NodeMCU ESP8266.
- Cảm biến DHT11.
- Màn hình OLED SSD1306 128x32 I2C.
- Dây nối và nguồn cấp phù hợp.

## Thư viện cần cài

Trong Arduino IDE, cài các thư viện sau:

- Blynk.
- DHTesp.
- Adafruit GFX Library.
- Adafruit SSD1306.
- ESP8266 board package.

## Sơ đồ chân

| Thiết bị | Chân |
| --- | --- |
| DHT11 data | GPIO16 / D0 |
| OLED SDA | Theo chân I2C mặc định của board |
| OLED SCL | Theo chân I2C mặc định của board |

## Cách nạp code

1. Mở file `Giám sát nhiệt độ, độ ẩm.ino` bằng Arduino IDE.
2. Chọn board NodeMCU ESP8266.
3. Cài đầy đủ các thư viện cần thiết.
4. Kiểm tra `BLYNK_TEMPLATE_ID` và `BLYNK_TEMPLATE_NAME` theo template trên Blynk.
5. Nạp chương trình lên board.
6. Cấu hình WiFi và Blynk token qua Blynk Edgent khi thiết bị vào chế độ setup.

## Ghi chú

- Dự án không hard-code WiFi password hoặc Blynk auth token trong source.
- Nếu dùng màn hình OLED khác kích thước hoặc địa chỉ I2C khác, cập nhật `SCREEN_WIDTH`, `SCREEN_HEIGHT` và `SCREEN_ADDRESS` trong sketch.
