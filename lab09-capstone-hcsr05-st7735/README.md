# Lab 09: Bài tập tổng hợp cuối khóa Giai đoạn 1 - HC-SR05 và TFT ST7735

| Bước | Nội dung | Trạng thái |
| :--- | :--- | :--- |
| 0 | Đấu nối cảm biến siêu âm HC-SR05 và màn hình ST7735 | Chưa hoàn thành |
| 1 | Đo thời gian xung Echo và tính khoảng cách | Chưa hoàn thành |
| 2 | Hiển thị kết quả khoảng cách lên màn hình TFT LCD ST7735 | Chưa hoàn thành |
| 3 | Tự giải thích nguyên lý và cập nhật ảnh/video | Chưa hoàn thành |

## Mục tiêu học tập

- Kết hợp đồng thời các kiến thức của Giai đoạn 1: GPIO, Timer (`delay_us` và đo thời gian xung), và SPI (màn hình TFT ST7735).
- Hoàn thiện một sản phẩm nhỏ đo khoảng cách bằng cảm biến siêu âm HC-SR05 và hiển thị trực quan trên màn hình màu.

## Chuẩn bị phần cứng và phần mềm

- Kit STM32F103C8T6 (Blue Pill) và mạch nạp ST-Link V2
- Cảm biến siêu âm HC-SR05 (cấp nguồn 5V)
- Màn hình màu TFT LCD ST7735 (128x160)
- Nguồn 5V (nếu cần), board trắng và dây cắm
- STM32CubeMX, Keil C v5 (MDK-ARM)

> **Cảnh báo:** Cảm biến HC-SR05 hoạt động ở nguồn **5V**. Luôn nối chung **GND** với kit STM32. Trước khi nối chân **Echo** trực tiếp vào STM32, cần kiểm tra trong datasheet xem chân GPIO đó có chịu được mức 5V (5V-tolerant / FT) hay không; nếu không chắc chắn, hãy dùng mạch chia áp điện trở hạ mức Echo xuống 3.3V để bảo vệ vi điều khiển.

## Tổng quan kiến thức

- **Sơ đồ kết nối cơ bản HC-SR05**:
  - `VCC`: Nguồn 5V.
  - `GND`: Nối chung GND với STM32.
  - `Trigger`: Nối chân **`PB9`** (Output từ STM32 kích xung bắt đầu đo).
  - `Echo`: Nối chân GPIO/Timer Input của STM32 để đo độ rộng xung mức cao tỷ lệ với thời gian sóng siêu âm đi và về.
- **Nguyên lý tính khoảng cách**: Phát một xung kích tối thiểu `10 us` lên chân Trigger, đo thời gian xung Echo giữ mức cao ($t_{\text{echo}}$), rồi quy đổi dựa trên vận tốc âm thanh trong không khí (chia 2 do sóng đi từ cảm biến đến vật cản và phản xạ trở lại).

## Các bước thực hiện

### Bước 0: Đấu nối hệ thống

Ghi lại đầy đủ bảng đấu nối thực tế cho cả HC-SR05 và màn hình ST7735:

| Thiết bị | Chân thiết bị | Chân STM32 / Nguồn | Ghi chú |
| :--- | :--- | :--- | :--- |
| HC-SR05 | VCC | 5V | Nguồn cấp cảm biến |
| HC-SR05 | GND | GND | Nối chung mass |
| HC-SR05 | Trigger | PB9 | Output kích xung |
| HC-SR05 | Echo | | Input đo độ rộng xung |
| ST7735 | _(theo Lab 08)_ | | Giao tiếp SPI |

### Bước 1: Viết hàm đo khoảng cách

Sử dụng Timer (tái sử dụng từ Lab 03) để phát xung Trigger `10 us` và đo thời gian xung mức cao trên chân Echo (có timeout để tránh treo nếu không nhận được phản xạ).

### Bước 2: Hiển thị lên màn hình TFT ST7735

Tái sử dụng thư viện từ Lab 08 để hiển thị giá trị khoảng cách đo được (ví dụ đơn vị `cm`) cập nhật liên tục lên màn hình ST7735.

## Giải thích nguyên lý (Tự điền)

### 1. Sơ đồ khối toàn hệ thống và luồng xử lý từ lúc kích Trigger đến lúc cập nhật màn hình

> <!-- TODO: Tự trình bày luồng hoạt động tổng hợp GPIO, Timer và SPI trong sản phẩm này -->
> _Chưa có nội dung._

### 2. Công thức quy đổi thời gian xung Echo ra khoảng cách và sai số quan sát được khi đo thực tế

> <!-- TODO: Ghi lại công thức tính khoảng cách và so sánh kết quả đo với thước thực tế ở vài khoảng cách -->
> _Chưa có nội dung._

## Hình ảnh và video thí nghiệm

### Hình ảnh

Đặt ảnh toàn bộ mạch lắp ráp và ảnh màn hình ST7735 hiển thị kết quả đo khoảng cách vào [`./images/`](./images/).

<!-- TODO: Bỏ comment và cập nhật đường dẫn ảnh thật
![Sản phẩm đo khoảng cách HC-SR05 và ST7735](./images/capstone-hcsr05-st7735.jpg)
-->

_Chưa có hình ảnh thí nghiệm._

### Video minh họa

<!-- TODO: Gắn liên kết video hoặc kéo thả clip ngắn di chuyển vật cản và quan sát số đo thay đổi trên ST7735
[![Xem video thí nghiệm](./images/video-thumb.jpg)](https://duong-dan-video)
-->

_Chưa có video thí nghiệm._

## Sự cố gặp phải và cách khắc phục

| Hiện tượng | Nguyên nhân | Cách khắc phục |
| :--- | :--- | :--- |
| _Chưa ghi nhận_ | | |

## Mã nguồn

Toàn bộ mã nguồn và file `.ioc` của bài này được lưu trong [`./code/`](./code/).
