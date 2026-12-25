# Thực hành STM32F103C8T6 (HAL, Nâng cao và RTOS)

Đây là kho lưu trữ tài liệu, báo cáo tự học và mã nguồn thực hành trên vi điều khiển **STM32F103C8T6 (Blue Pill)** sử dụng **STM32CubeMX**, **Keil C v5 (MDK-ARM)** và thư viện chuẩn **HAL**.

Cấu trúc thư mục và cách trình bày của repo được tham khảo theo phong cách tài liệu lab của [`ece362-purdue/stm32-labs`](https://github.com/ece362-purdue/stm32-labs): mỗi bài thí nghiệm nằm trong một thư mục độc lập gồm file hướng dẫn kiêm báo cáo `README.md`, thư mục `images/` và thư mục `code/`.

> **Lưu ý:** Repo này đóng vai trò vừa là lộ trình thực hành, vừa là sổ tay thí nghiệm cá nhân. Sau khi hoàn thành từng bài trên phần cứng thật, kết quả giải thích nguyên lý, hình ảnh/video và mã nguồn sẽ được cập nhật trực tiếp vào từng thư mục tương ứng.

## Mục lục bài thí nghiệm

### Chuẩn bị

| Mục | Nội dung | Trạng thái |
| :--- | :--- | :--- |
| [00 - Môi trường và Phần cứng](00-setup-and-hardware/README.md) | Cài đặt STM32CubeMX, Keil C v5, driver ST-Link V2 / CH340 và danh mục linh kiện theo tiến độ | Chưa hoàn thành |

### Giai đoạn 1: STM32 Cơ bản (Thư viện HAL)

| Bài | Nội dung | Phần cứng chính | Trạng thái |
| :--- | :--- | :--- | :--- |
| [Lab 01](lab01-environment-and-project/README.md) | Khởi tạo môi trường và quy trình tạo project | STM32F103C8T6, ST-Link V2 | Chưa hoàn thành |
| [Lab 02](lab02-gpio-and-lcd16x2/README.md) | GPIO, nút nhấn và đóng gói thư viện `.c/.h` | LED, nút nhấn, LCD 16x2 (mở rộng LED 7 đoạn) | Chưa hoàn thành |
| [Lab 03](lab03-timer-interrupt-dht11/README.md) | Timer, ngắt (Interrupt) và cảm biến DHT11 | DHT11 | Chưa hoàn thành |
| [Lab 04](lab04-pwm-servo-sg90/README.md) | Điều chế độ rộng xung (PWM) và động cơ Servo | Nguồn ngoài 5V, Servo SG90 | Chưa hoàn thành |
| [Lab 05](lab05-adc-polling/README.md) | Chuyển đổi tương tự - số (ADC) chế độ Polling | Biến trở / tín hiệu analog | Chưa hoàn thành |
| [Lab 06](lab06-uart-ch340/README.md) | Giao tiếp UART với máy tính | USB-TTL CH340 | Chưa hoàn thành |
| [Lab 07](lab07-i2c-mpu6050/README.md) | Giao tiếp I2C và cảm biến góc MPU6050 | MPU6050 | Chưa hoàn thành |
| [Lab 08](lab08-spi-st7735/README.md) | Giao tiếp SPI và màn hình TFT LCD ST7735 | TFT LCD ST7735 (128x160) | Chưa hoàn thành |
| [Lab 09](lab09-capstone-hcsr05-st7735/README.md) | Bài tập tổng hợp: Đo khoảng cách hiển thị TFT | HC-SR05, TFT LCD ST7735 | Chưa hoàn thành |

### Giai đoạn 2: STM32 Nâng cao

| Bài | Nội dung | Phần cứng chính | Trạng thái |
| :--- | :--- | :--- | :--- |
| [Lab 10](lab10-adc-dma/README.md) | Đọc ADC bằng DMA và so sánh với Polling | STM32F103C8T6, biến trở | Chưa hoàn thành |
| [Lab 11](lab11-flash-memory/README.md) | Đọc, xóa và ghi bộ nhớ Flash | STM32F103C8T6, ST-Link V2 | Chưa hoàn thành |
| [Lab 12](lab12-bootloader-esp32-crc/README.md) | Bootloader cập nhật firmware từ ESP32 với CRC | STM32F103C8T6, module ESP32 | Chưa hoàn thành |

### Giai đoạn 3: Hệ điều hành thời gian thực (RTOS)

| Bài | Nội dung | Phần cứng chính | Trạng thái |
| :--- | :--- | :--- | :--- |
| [Lab 13](lab13-rtos-tasks-uart-log/README.md) | Task, lập lịch, Context Switching và log UART | USB-TTL CH340, Hercules | Chưa hoàn thành |
| [Lab 14](lab14-rtos-sync-event-group/README.md) | Truyền tin, đồng bộ và Event Group trong RTOS | USB-TTL CH340, Hercules | Chưa hoàn thành |

## Cấu trúc mỗi thư mục bài lab

Mỗi thư mục `labXX-.../` tuân theo cùng một bố cục:

```text
labXX-.../
├── README.md     # Đề bài, lý thuyết tóm tắt, khoảng trống tự giải thích và mục ảnh/video
├── images/       # Ảnh chụp mạch thật, màn hình CubeMX, terminal hoặc waveform
└── code/         # File cấu hình STM32CubeMX (.ioc) và mã nguồn Keil C v5
```

Khi cần tạo thêm bài thí nghiệm mới, có thể sao chép thư mục [`_template/`](_template/README.md) rồi đổi tên theo định dạng `labXX-ten-bai/`.

## Quy trình cập nhật sau khi chạy xong thí nghiệm

1. Sao chép file cấu hình `.ioc` và mã nguồn cần thiết vào thư mục `code/` của bài lab. Các file trung gian sinh ra khi biên dịch trên Keil C v5 đã được loại trừ sẵn trong `.gitignore`.
2. Đặt ảnh chụp thí nghiệm (`.jpg`, `.png`, `.gif`) vào thư mục `images/` và chèn bằng đường dẫn tương đối `![Mô tả ảnh](./images/ten-file.jpg)`.
3. Đối với video thí nghiệm, ưu tiên tải lên kênh lưu trữ ngoài (ví dụ YouTube ở chế độ không công khai hoặc Google Drive) rồi gắn liên kết kèm ảnh đại diện, hoặc kéo thả clip ngắn trực tiếp trong trình chỉnh sửa web của GitHub. Tránh commit các file `.mp4` dung lượng lớn trực tiếp vào lịch sử Git.
4. Mở `README.md` của bài lab bằng VS Code, Obsidian hoặc trực tiếp trên GitHub để điền phần **Giải thích nguyên lý**, ghi chú lỗi gặp phải và cập nhật **Trạng thái** ở cả file bài lab lẫn bảng mục lục trang chủ này.

## Phần mềm và công cụ sử dụng

- **STM32CubeMX**: Chọn vi điều khiển, cấu hình chân ngoại vi, thiết lập xung clock và sinh khung code HAL.
- **Keil C v5 (MDK-ARM)**: Viết mã nguồn C/C++, biên dịch, nạp và debug trên chip.
- **Driver và tiện ích**: Driver ST-Link V2, driver USB-TTL CH340 và phần mềm terminal (Hercules).

> **Lưu ý:** Bản miễn phí của Keil C v5 phù hợp cho Giai đoạn 1 (Cơ bản). Các dự án quy mô lớn hoặc tích hợp RTOS có thể vượt giới hạn dung lượng mã biên dịch của bản miễn phí và cần bản quyền/license đầy đủ.

## Tài liệu tham khảo bố cục

- [ece362-purdue/stm32-labs](https://github.com/ece362-purdue/stm32-labs)
