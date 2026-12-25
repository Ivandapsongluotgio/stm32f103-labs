# Lab 05: Chuyển đổi tương tự - số (ADC) chế độ Polling

| Bước | Nội dung | Trạng thái |
| :--- | :--- | :--- |
| 0 | Cấu hình 1 kênh ADC trên STM32CubeMX | Chưa hoàn thành |
| 1 | Viết hàm đọc giá trị ADC theo chế độ Polling có timeout | Chưa hoàn thành |
| 2 | Đọc giá trị từ biến trở và quy đổi ra điện áp thực | Chưa hoàn thành |
| 3 | Tự giải thích nguyên lý và cập nhật ảnh/video | Chưa hoàn thành |

## Mục tiêu học tập

- Hiểu nguyên lý chuyển đổi tín hiệu Analog sang Digital (ADC) trên STM32F103C8T6.
- Hiểu vai trò của tham số timeout (ví dụ 500 - 1000 ms) khi đọc ngoại vi để tránh treo chương trình.
- Thực hành đọc giá trị ADC theo chế độ Polling bằng chuỗi hàm HAL chuẩn.

## Chuẩn bị phần cứng và phần mềm

- Kit STM32F103C8T6 (Blue Pill) và mạch nạp ST-Link V2
- Biến trở (hoặc nguồn tín hiệu analog trong dải 0 - 3.3V)
- Board trắng và dây cắm
- STM32CubeMX, Keil C v5 (MDK-ARM)

> **Cảnh báo:** Các chân ADC của STM32F103C8T6 chỉ chấp nhận điện áp trong khoảng **0V đến 3.3V**. Tuyệt đối không đưa tín hiệu 5V vào chân ADC để tránh làm hỏng vi điều khiển.

## Tổng quan kiến thức

- **Chuyển đổi Analog sang Digital (ADC)**: Biến đổi điện áp liên tục (0 - 3.3V) thành giá trị số nguyên rời rạc để vi điều khiển xử lý. Bộ ADC trên STM32F103 có độ phân giải 12 bit (giá trị từ `0` đến `4095`).
- **Cơ chế Timeout**: Khi gọi hàm chờ ngoại vi hoàn tất chuyển đổi, tham số timeout (ví dụ 500 - 1000 ms) đảm bảo hàm sẽ tự thoát và trả về mã lỗi (`HAL_TIMEOUT`) nếu bộ ADC hoặc cảm biến gặp sự cố, tránh làm treo toàn bộ chương trình.
- **Chuỗi hàm đọc ADC chế độ Polling**:

  `HAL_ADC_Start` -> `HAL_ADC_PollForConversion` -> `HAL_ADC_GetValue`

## Các bước thực hiện

### Bước 0: Cấu hình trên STM32CubeMX

Kích hoạt 1 kênh ADC (ví dụ `ADC1_IN0` tại chân `PA0`), kiểm tra xung clock ADC không vượt quá giới hạn phần cứng (14 MHz trên STM32F103).

### Bước 1: Viết hàm đọc ADC chế độ Polling

Triển khai hàm đọc ADC theo trình tự `HAL_ADC_Start`, `HAL_ADC_PollForConversion(&hadc1, timeout)`, kiểm tra trạng thái trả về (`HAL_OK`) rồi gọi `HAL_ADC_GetValue`.

### Bước 2: Thử nghiệm với biến trở

Xoay biến trở từ mức thấp nhất đến cao nhất, theo dõi giá trị raw (`0 - 4095`) và giá trị điện áp quy đổi trong Debug hoặc biến toàn cục.

## Giải thích nguyên lý (Tự điền)

### 1. Nguyên lý hoạt động của bộ ADC 12 bit và công thức quy đổi giá trị số ra điện áp

> <!-- TODO: Tự trình bày bằng lời của bạn cách giá trị số liên hệ với điện áp 0 - 3.3V -->
> _Chưa có nội dung._

### 2. Vai trò của timeout trong `HAL_ADC_PollForConversion` và ưu/nhược điểm của chế độ Polling

> <!-- TODO: Tự giải thích điều gì xảy ra nếu không có timeout hoặc khi CPU phải chờ ADC liên tục -->
> _Chưa có nội dung._

## Hình ảnh và video thí nghiệm

### Hình ảnh

Đặt ảnh đấu nối biến trở và kết quả đo ADC ở nhiều mức điện áp khác nhau vào [`./images/`](./images/).

<!-- TODO: Bỏ comment và cập nhật đường dẫn ảnh thật
![Mạch thử nghiệm ADC với biến trở](./images/adc-pot-wiring.jpg)
![Giá trị ADC theo dõi trên Keil Debug](./images/adc-watch.png)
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
