# Lab 03: Timer, Ngắt (Interrupt) và cảm biến DHT11

| Bước | Nội dung | Trạng thái |
| :--- | :--- | :--- |
| 0 | Cấu hình Timer và ngắt NVIC trên STM32CubeMX | Chưa hoàn thành |
| 1 | Viết hàm tạo trễ chính xác `delay_us` và `delay_ms` bằng Timer | Chưa hoàn thành |
| 2 | Kết hợp Timer và GPIO để đọc nhiệt độ, độ ẩm từ cảm biến DHT11 | Chưa hoàn thành |
| 3 | Tự giải thích nguyên lý và cập nhật ảnh/video | Chưa hoàn thành |

## Mục tiêu học tập

- Hiểu kiến trúc và vai trò của 4 bộ Timer trên STM32F103C8T6.
- Hiểu cơ chế bảng vector ngắt NVIC và cách kích hoạt ngắt cập nhật (Timer Update Interrupt).
- Tự xây dựng hàm trễ độ phân giải micro-giây (`delay_us`) và milli-giây (`delay_ms`) bằng Timer để giao tiếp chuẩn 1 dây với cảm biến DHT11.

## Chuẩn bị phần cứng và phần mềm

- Kit STM32F103C8T6 (Blue Pill) và mạch nạp ST-Link V2
- Cảm biến nhiệt độ, độ ẩm DHT11
- Board trắng và dây cắm
- STM32CubeMX, Keil C v5 (MDK-ARM)

> **Lưu ý:** Hàm `HAL_Delay()` mặc định chỉ tạo trễ ở mức milli-giây (`ms`), không đủ độ phân giải cho giao thức đọc cảm biến DHT11 vốn yêu cầu đo và tạo xung ở mức micro-giây (`us`).

## Tổng quan kiến thức

- **Các bộ Timer trên STM32F103C8T6**: Là bộ định thời hoạt động độc lập với CPU. Dòng chip này có 4 bộ Timer gồm:
  - **Timer 1**: Advanced-control timer.
  - **Timer 2, Timer 3, Timer 4**: General-purpose timer.
- **NVIC và Timer Update Interrupt**: Khi bộ đếm Timer tràn (đạt giá trị `ARR`), phần cứng phát tín hiệu ngắt cập nhật; bộ điều khiển ngắt NVIC dựa vào bảng vector ngắt để tạm dừng luồng chính và gọi hàm xử lý ngắt tương ứng.
- **Công thức tần số đếm cơ bản**: Với xung clock cấp vào Timer là $f_{\text{TIM}}$, bộ chia tần trước `PSC` (Prescaler) và chu kỳ đếm `ARR` (Auto-Reload Register), chu kỳ tràn được xác định bởi:

  $$T_{\text{update}} = \frac{(\text{PSC} + 1) \times (\text{ARR} + 1)}{f_{\text{TIM}}}$$

## Các bước thực hiện

### Bước 0: Cấu hình Timer trên STM32CubeMX

Chọn một Timer (ví dụ Timer 2 hoặc Timer 4), cấu hình `Prescaler (PSC)` sao cho mỗi bước đếm ứng với `1 us` (ví dụ `f_TIM = 72 MHz` thì `PSC = 71`). Bật ngắt Update trong tab `NVIC Settings` nếu thực hành ngắt cập nhật.

### Bước 1: Viết hàm `delay_us` và `delay_ms`

Tự viết hàm `delay_us()` sử dụng thanh ghi bộ đếm Timer và xây dựng `delay_ms()` dựa trên `delay_us()`.

### Bước 2: Đọc dữ liệu cảm biến DHT11

Kết hợp đổi chiều chân GPIO (Output để gửi tín hiệu bắt đầu, Input để đọc phản hồi) với `delay_us()` để đọc đủ 40 bit dữ liệu gồm độ ẩm, nhiệt độ và byte kiểm tra checksum từ DHT11.

## Giải thích nguyên lý (Tự điền)

### 1. Timer hoạt động độc lập với CPU như thế nào và cơ chế bảng vector ngắt NVIC

> <!-- TODO: Tự giải thích quá trình đếm, sinh Update Interrupt và chuyển luồng CPU vào ISR -->
> _Chưa có nội dung._

### 2. Cách tính thông số `PSC`, `ARR` để tạo `delay_us` và quy trình giao tiếp với DHT11

> <!-- TODO: Ghi lại giá trị clock, PSC, ARR bạn đã chọn và tóm tắt chu trình đọc bit 0/1 của DHT11 -->
> _Chưa có nội dung._

## Hình ảnh và video thí nghiệm

### Hình ảnh

Đặt ảnh đấu nối DHT11, giá trị nhiệt độ/độ ẩm quan sát trên Watch Window (Debug Keil) hoặc màn hình hiển thị vào [`./images/`](./images/).

<!-- TODO: Bỏ comment và cập nhật đường dẫn ảnh thật
![Mạch kết nối cảm biến DHT11](./images/dht11-wiring.jpg)
![Giá trị nhiệt độ và độ ẩm đọc được](./images/dht11-watch.png)
-->

_Chưa có hình ảnh thí nghiệm._

### Video minh họa

<!-- TODO: Gắn liên kết video hoặc kéo thả clip ngắn trên GitHub web
[![Xem video thí nghiệm](./images/video-thumb.jpg)](https://duong-dan-video)
-->

_Chưa có video thí nghiệm._

## Sự cố gặp phải và cách khắc phục

| Hiện tượng | Nguyên nhân | Cách khắc phục |
| :--- | :--- | :--- |
| _Chưa ghi nhận_ | | |

## Mã nguồn

Toàn bộ mã nguồn và file `.ioc` của bài này được lưu trong [`./code/`](./code/).
