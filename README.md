# Temperature & Humidity Monitor

![Arduino](https://img.shields.io/badge/Arduino-00979D?style=for-the-badge&logo=arduino&logoColor=white)
![C++](https://img.shields.io/badge/C%2B%2B-00599C?style=for-the-badge&logo=cplusplus&logoColor=white)
![ESP8266](https://img.shields.io/badge/ESP8266-E7352C?style=for-the-badge&logo=espressif&logoColor=white)
![Blynk](https://img.shields.io/badge/Blynk-23C48E?style=for-the-badge&logo=blynk&logoColor=white)
![Adafruit](https://img.shields.io/badge/Adafruit-000000?style=for-the-badge&logo=adafruit&logoColor=white)

Du an giam sat nhiet do va do am dung NodeMCU ESP8266, cam bien DHT11, man hinh OLED SSD1306 va nen tang Blynk Edgent. Thiet bi doc du lieu cam bien, hien thi truc tiep tren OLED va dong bo len Blynk thong qua cac Virtual Pin.

## Tinh nang

- Doc nhiet do va do am tu cam bien DHT11.
- Hien thi nhiet do/do am tren man hinh OLED 128x32.
- Gui du lieu len Blynk:
  - `V0`: LED trang thai ket noi.
  - `V1`: Nhiet do.
  - `V2`: Do am.
- Ho tro Blynk Edgent de cau hinh WiFi, token va OTA.
- Cau hinh san cho board NodeMCU ESP8266.

## Phan cung

- NodeMCU ESP8266.
- Cam bien DHT11.
- Man hinh OLED SSD1306 128x32 I2C.
- Day noi va nguon cap phu hop.

## Thu vien can cai

Trong Arduino IDE, cai cac thu vien sau:

- Blynk.
- DHTesp.
- Adafruit GFX Library.
- Adafruit SSD1306.
- ESP8266 board package.

## So do chan

| Thiet bi | Chan |
| --- | --- |
| DHT11 data | GPIO16 / D0 |
| OLED SDA | Theo chan I2C mac dinh cua board |
| OLED SCL | Theo chan I2C mac dinh cua board |

## Cach nap code

1. Mo file `Giám sát nhiệt độ, độ ẩm.ino` bang Arduino IDE.
2. Chon board NodeMCU ESP8266.
3. Cai day du cac thu vien can thiet.
4. Kiem tra `BLYNK_TEMPLATE_ID` va `BLYNK_TEMPLATE_NAME` theo template tren Blynk.
5. Nap chuong trinh len board.
6. Cau hinh WiFi va Blynk token qua Blynk Edgent khi thiet bi vao che do setup.

## Ghi chu

- Du an khong hard-code WiFi password hoac Blynk auth token trong source.
- Neu dung man hinh OLED khac kich thuoc hoac dia chi I2C khac, cap nhat `SCREEN_WIDTH`, `SCREEN_HEIGHT` va `SCREEN_ADDRESS` trong sketch.
