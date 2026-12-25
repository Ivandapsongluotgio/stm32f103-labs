# Lab 10: Đọc ADC bằng DMA và so sánh với Polling

| Bước | Nội dung | Trạng thái |
| :--- | :--- | :--- |
| 0 | Cấu hình ADC kèm DMA trên STM32CubeMX | Chưa hoàn thành |
| 1 | Thực hành đọc ADC bằng DMA và kiểm chứng dữ liệu | Chưa hoàn thành |
| 2 | So sánh hiệu năng giữa ADC Polling (Lab 05) và ADC DMA | Chưa hoàn thành |
| 3 | Tự giải thích nguyên lý và cập nhật ảnh/video | Chưa hoàn thành |

## Mục tiêu học tập

- Hiểu cơ chế DMA (Direct Memory Access): truyền dữ liệu trực tiếp giữa ngoại vi và bộ nhớ không thông qua CPU.
- Cấu hình và đọc giá trị ADC liên tục bằng DMA với thư viện HAL.
- So sánh trực tiếp hiệu năng và mức chiếm dụng CPU giữa ADC chế độ Polling và ADC dùng DMA.

## Chuẩn bị phần cứng và phần mềm

- Kit STM32F103C8T6 (Blue Pill) và mạch nạp ST-Link V2
- Biến trở (hoặc nguồn tín hiệu analog trong dải 0 - 3.3V)
- Dây cắm
- STM32CubeMX, Keil C v5 (MDK-ARM)

> **Cảnh báo:** Tín hiệu analog đưa vào chân ADC không được vượt quá **3.3V**.

## Tổng quan kiến thức

- **DMA (Direct Memory Access)**: Bộ điều khiển cho phép dữ liệu được chuyển trực tiếp từ thanh ghi ngoại vi (như thanh ghi dữ liệu ADC) vào mảng bộ nhớ RAM (hoặc ngược lại) mà không cần CPU đứng ra chép từng mẫu.
- **Lợi ích thực tế**: CPU được giải phóng khỏi vòng lặp chờ (`HAL_ADC_PollForConversion`) để xử lý các tác vụ khác song song với quá trình lấy mẫu ADC.

## Các bước thực hiện

### Bước 0: Cấu hình trên STM32CubeMX

Bật ADC1, bật chế độ lấy mẫu liên tục (`Continuous Conversion Mode` nếu cần), thêm kênh DMA tương ứng trong tab `DMA Settings` (chọn chế độ `Circular` hoặc `Normal` và ghi nhận lựa chọn của bạn).

### Bước 1: Đọc ADC bằng DMA

Sử dụng hàm `HAL_ADC_Start_DMA()` trỏ tới bộ đệm mảng trong RAM và theo dõi dữ liệu cập nhật trực tiếp khi xoay biến trở.

### Bước 2: So sánh với chế độ Polling

Kết hợp thêm một tác vụ khác trong vòng lặp `while(1)` (hoặc đo thời gian thực thi / tần suất xử lý) để so sánh hành vi chương trình giữa Lab 05 (Polling) và Lab 10 (DMA).

## Giải thích nguyên lý (Tự điền)

### 1. Luồng di chuyển dữ liệu trong DMA và lý do CPU không phải đứng chờ

> <!-- TODO: Tự trình bày đường đi dữ liệu từ ngoại vi ADC qua bộ điều khiển DMA đến vùng nhớ RAM -->
> _Chưa có nội dung._

### 2. So sánh ADC Polling và ADC DMA

> <!-- TODO: Điền lại kết quả so sánh thực tế bạn quan sát được khi chạy cả hai chế độ -->

| Tiêu chí | ADC Polling (Lab 05) | ADC DMA (Lab 10) |
| :--- | :--- | :--- |
| Mức độ CPU phải chờ | | |
| Cách cập nhật bộ đệm dữ liệu | | |
| Kết quả đo / quan sát thực tế | | |

## Hình ảnh và video thí nghiệm

### Hình ảnh

Đặt ảnh cấu hình DMA Settings trên CubeMX và kết quả mảng dữ liệu ADC cập nhật trong Debug vào [`./images/`](./images/).

<!-- TODO: Bỏ comment và cập nhật đường dẫn ảnh thật
![Cấu hình DMA trên STM32CubeMX](./images/adc-dma-cubemx.png)
![Dữ liệu ADC cập nhật qua DMA](./images/adc-dma-watch.png)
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
