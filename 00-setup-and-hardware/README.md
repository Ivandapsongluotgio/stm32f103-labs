# 00: Chuẩn bị môi trường, phần mềm và phần cứng

| Bước | Nội dung | Trạng thái |
| :--- | :--- | :--- |
| 0 | Cài đặt phần mềm và driver cần thiết | Chưa hoàn thành |
| 1 | Chuẩn bị bộ phần cứng cốt lõi và phụ kiện lắp mạch | Chưa hoàn thành |
| 2 | Mua bổ sung linh kiện theo tiến độ bài học | Chưa hoàn thành |

## Mục tiêu

Hoàn tất cài đặt bộ công cụ lập trình cho vi điều khiển STM32F103C8T6 và chuẩn bị danh mục phần cứng tối thiểu trước khi bắt đầu Giai đoạn 1.

## 1. Phần mềm và công cụ lập trình

- [ ] **STM32CubeMX**: Công cụ miễn phí dùng để chọn chip, cấu hình chân ngoại vi, thiết lập xung clock và tự động sinh khung code mẫu sử dụng thư viện chuẩn HAL.
- [ ] **Keil C v5 (MDK-ARM)**: Môi trường lập trình (IDE) dùng để viết mã nguồn C/C++, biên dịch, nạp code và debug trực tiếp trên chip.
- [ ] **Driver ST-Link V2**: Driver cho mạch nạp và debug qua giao diện SWD.
- [ ] **Driver USB-TTL CH340**: Driver cho mạch chuyển đổi USB sang UART (cần từ Lab 06).
- [ ] **Phần mềm terminal Hercules**: Dùng xem log console qua UART (cần ở Giai đoạn 3 - RTOS).

> **Lưu ý:** Bản miễn phí của Keil C v5 phù hợp cho giai đoạn Cơ bản. Các dự án tích hợp RTOS hoặc có quy mô lớn có thể cần bản quyền/license đầy đủ.

## 2. Trang thiết bị phần cứng (mua theo tiến độ bài học)

### Bộ phần cứng cốt lõi

Cần có ngay từ đầu để thực hành trên mạch thật:

- [ ] Kit **STM32F103C8T6** (Blue Pill, lõi Cortex-M3, 20 KB RAM, 128 KB Flash)
- [ ] Mạch nạp/debug **ST-Link V2**

### Phụ kiện lắp mạch

- [ ] Board trắng (breadboard)
- [ ] Dây cắm: đực-đực, đực-cái, cái-cái

### Linh kiện theo từng chuyên đề

| Linh kiện | Dùng từ bài | Trạng thái |
| :--- | :--- | :--- |
| Đèn LED, điện trở hạn dòng, nút nhấn | Lab 02 | [ ] Chưa có |
| Màn hình LCD 16x2 (mở rộng: LED 7 đoạn) | Lab 02 | [ ] Chưa có |
| Cảm biến nhiệt độ, độ ẩm DHT11 | Lab 03 | [ ] Chưa có |
| Động cơ Servo SG90 và nguồn ngoài 5V | Lab 04 | [ ] Chưa có |
| Biến trở (tạo tín hiệu analog) | Lab 05, Lab 10 | [ ] Chưa có |
| Mạch chuyển đổi USB-TTL CH340 | Lab 06, Lab 13, Lab 14 | [ ] Chưa có |
| Cảm biến góc MPU6050 | Lab 07 | [ ] Chưa có |
| Màn hình màu TFT LCD ST7735 (128x160) | Lab 08, Lab 09 | [ ] Chưa có |
| Cảm biến siêu âm HC-SR05 | Lab 09 | [ ] Chưa có |
| Module Wi-Fi ESP32 | Lab 12 | [ ] Chưa có |

> **Cảnh báo:** Khi sử dụng nguồn ngoài 5V (ví dụ cho Servo SG90 hoặc cảm biến HC-SR05), luôn nối chung chân GND giữa nguồn ngoài và kit STM32F103C8T6. Không cấp trực tiếp điện áp 5V vào các chân chỉ chịu được mức logic 3.3V (đặc biệt là chân ADC).

## 3. Hình ảnh bộ kit và góc thực hành

Đặt ảnh vào [`./images/`](./images/) và chèn vào bên dưới khi đã chuẩn bị xong phần cứng:

<!-- TODO: Bỏ comment và cập nhật đường dẫn ảnh thật
![Bộ kit STM32F103C8T6 và phụ kiện](./images/setup-hardware.jpg)
-->

_Chưa có hình ảnh._

## 4. Ghi chú cài đặt (Tự điền)

> <!-- TODO: Ghi lại phiên bản phần mềm, gói STM32F1 DFP hoặc lưu ý cài driver trên máy của bạn -->
> _Chưa có nội dung._
