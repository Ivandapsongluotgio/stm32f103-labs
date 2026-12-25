# Lab 04: Điều chế độ rộng xung (PWM) và động cơ Servo SG90

| Bước | Nội dung | Trạng thái |
| :--- | :--- | :--- |
| 0 | Tra cứu datasheet Servo SG90 và tính thông số Timer PWM | Chưa hoàn thành |
| 1 | Cấu hình kênh PWM chu kỳ 20 ms trên STM32CubeMX | Chưa hoàn thành |
| 2 | Lập trình điều khiển góc quay Servo SG90 từ 0 đến 180 độ | Chưa hoàn thành |
| 3 | Tự giải thích nguyên lý và cập nhật ảnh/video | Chưa hoàn thành |

## Mục tiêu học tập

- Hiểu các khái niệm cơ bản của xung PWM: $T_{on}$, $T_{off}$, chu kỳ $T$, Duty cycle và điện áp trung bình đầu ra.
- Biết cách tính toán thông số `PSC`, `ARR`, `CCR` từ yêu cầu chu kỳ và độ rộng xung trong datasheet Servo SG90.
- Điều khiển chính xác góc quay của động cơ Servo SG90 từ 0 đến 180 độ.

## Chuẩn bị phần cứng và phần mềm

- Kit STM32F103C8T6 (Blue Pill) và mạch nạp ST-Link V2
- Động cơ Servo SG90
- Nguồn ngoài 5V và dây cắm
- STM32CubeMX, Keil C v5 (MDK-ARM)

> **Cảnh báo:** Nên cấp nguồn 5V riêng bên ngoài cho động cơ Servo SG90 để tránh sụt áp hoặc reset kit STM32 khi động cơ khởi động. Luôn nối chung **GND** của nguồn ngoài 5V với **GND** của kit STM32 để đảm bảo cùng mức tham chiếu cho tín hiệu PWM.

## Tổng quan kiến thức

- **Các đại lượng đặc trưng của PWM**:
  - $T_{on}$: Thời gian tín hiệu ở mức cao (3.3V).
  - $T_{off}$: Thời gian tín hiệu ở mức thấp (0V).
  - Chu kỳ: $T = T_{on} + T_{off}$.
  - Hệ số chu kỳ làm việc: $\text{Duty cycle} = \frac{T_{on}}{T}$.
  - Điện áp trung bình đầu ra: $V = 3.3 \times \text{Duty cycle}$.
- **Thông số cơ bản Servo SG90**:
  - Nguồn cấp: 5V.
  - Chu kỳ xung PWM: **20 ms** (tần số 50 Hz).
  - Độ rộng xung điều khiển cơ bản: **1 - 2 ms** (tùy từng mẫu SG90 thực tế trên thị trường có thể đáp ứng dải rộng hơn khoảng 0.5 - 2.5 ms để đạt đủ 0 - 180 độ; nên kiểm tra thực nghiệm trên động cơ của bạn).

## Các bước thực hiện

### Bước 0: Tính toán thông số PWM

Từ tần số xung clock cấp vào Timer, chọn `PSC` và `ARR` để tạo chu kỳ đúng `20 ms`, sau đó xác định giá trị thanh ghi `CCR` tương ứng với độ rộng xung điều khiển góc `0°`, `90°`, `180°`.

### Bước 1: Cấu hình PWM trên STM32CubeMX

Chọn một Timer có hỗ trợ kênh PWM Generation (ví dụ `TIM2_CH1` hoặc `TIM1_CH1`), nhập `PSC`, `ARR` đã tính và bật chế độ PWM Generation.

### Bước 2: Lập trình điều khiển góc quay

Khởi chạy kênh PWM (`HAL_TIM_PWM_Start`), viết hàm ánh xạ góc `0 - 180°` sang giá trị `CCR` tương ứng và thay đổi góc quay để quan sát động cơ.

## Giải thích nguyên lý (Tự điền)

### 1. Mối liên hệ giữa $T_{on}$, $T_{off}$, chu kỳ $T$, Duty cycle và điện áp trung bình

> <!-- TODO: Tự giải thích nguyên lý băm xung PWM bằng lời của bạn -->
> _Chưa có nội dung._

### 2. Bảng quy đổi thông số Timer (`PSC`, `ARR`, `CCR`) cho các góc của Servo SG90

> <!-- TODO: Điền lại thông số cấu hình bạn đã chạy thực tế trên mạch -->
> _Chưa có nội dung._

| Góc quay | Độ rộng xung $T_{on}$ (ms) | Giá trị `CCR` thực tế | Nhận xét |
| :--- | :--- | :--- | :--- |
| 0 độ | | | |
| 90 độ | | | |
| 180 độ | | | |

## Hình ảnh và video thí nghiệm

### Hình ảnh

Đặt ảnh đấu nối nguồn ngoài 5V + Servo SG90 và ảnh cấu hình Timer PWM trên CubeMX vào [`./images/`](./images/).

<!-- TODO: Bỏ comment và cập nhật đường dẫn ảnh thật
![Đấu nối Servo SG90 và nguồn ngoài 5V](./images/servo-wiring.jpg)
-->

_Chưa có hình ảnh thí nghiệm._

### Video minh họa

<!-- TODO: Gắn liên kết video hoặc kéo thả clip ngắn quay góc quay Servo SG90 trên GitHub web
[![Xem video thí nghiệm](./images/video-thumb.jpg)](https://duong-dan-video)
-->

_Chưa có video thí nghiệm._

## Sự cố gặp phải và cách khắc phục

| Hiện tượng | Nguyên nhân | Cách khắc phục |
| :--- | :--- | :--- |
| _Chưa ghi nhận_ | | |

## Mã nguồn

Toàn bộ mã nguồn và file `.ioc` của bài này được lưu trong [`./code/`](./code/).
