# Lab 13: RTOS - Task, lập lịch, Context Switching và log UART

| Bước | Nội dung | Trạng thái |
| :--- | :--- | :--- |
| 0 | Cấu hình FreeRTOS và UART trên STM32CubeMX | Chưa hoàn thành |
| 1 | Viết hàm in log console qua UART để quan sát trên Hercules | Chưa hoàn thành |
| 2 | Tạo nhiều Task với độ ưu tiên khác nhau và quan sát `osDelay` | Chưa hoàn thành |
| 3 | Tự giải thích nguyên lý Context Switching và cập nhật ảnh/video | Chưa hoàn thành |

## Mục tiêu học tập

- Hiểu cách lập lịch theo độ ưu tiên (priority) và trạng thái Block khi Task gọi `osDelay`.
- Hiểu cách quản lý bộ nhớ riêng của từng Task (Stack và khối TCB).
- Hiểu cơ chế Context Switching trên lõi ARM Cortex-M3 thông qua hai thanh ghi `PC` và `SP`.
- Quan sát thứ tự thực thi thực tế của các Task bằng log UART trên phần mềm terminal Hercules.

## Chuẩn bị phần cứng và phần mềm

- Kit STM32F103C8T6 (Blue Pill) và mạch nạp ST-Link V2
- Mạch chuyển đổi USB-TTL CH340 và dây cắm
- STM32CubeMX, Keil C v5 (MDK-ARM) và phần mềm terminal **Hercules**

> **Lưu ý:** Khi tích hợp FreeRTOS, dung lượng mã nguồn và mức sử dụng RAM tăng lên đáng kể. Với chip STM32F103C8T6 chỉ có **20 KB RAM**, cần cân đối kích thước Heap (`configTOTAL_HEAP_SIZE`) và Stack của từng Task cẩn thận. Ngoài ra, bản miễn phí của Keil C v5 có thể gặp giới hạn dung lượng biên dịch khi dự án RTOS lớn dần.

## Tổng quan kiến thức

- **Task và lập lịch**: Task có độ ưu tiên cao hơn sẽ được CPU ưu tiên chạy trước. Khi Task đó gọi `osDelay()`, nó chuyển sang trạng thái **Blocked**, nhường CPU cho Task có độ ưu tiên thấp hơn thực thi.
- **Stack và TCB (Task Control Block)**: Mỗi Task sở hữu một vùng nhớ **Stack** riêng (lưu biến cục bộ, ngữ cảnh khi chuyển Task) và một khối **TCB** (lưu trạng thái, độ ưu tiên, con trỏ đỉnh Stack hiện tại...).
- **Context Switching trên lõi Cortex-M3**: Khi chuyển đổi ngữ cảnh giữa các Task, lõi Cortex-M3 lưu trạng thái hiện tại của Task cũ và khôi phục trạng thái của Task mới thông qua các thanh ghi quan trọng, nổi bật là:
  - **`PC` (Program Counter)**: Lưu địa chỉ lệnh kế tiếp cần thực thi.
  - **`SP` (Stack Pointer)**: Trỏ tới đỉnh vùng nhớ Stack của Task hiện hành.

## Các bước thực hiện

### Bước 0: Cấu hình FreeRTOS và UART

Bật `FREERTOS` trên STM32CubeMX (cấu hình Timebase Source nên chuyển sang một Timer phần cứng khác SysTick theo khuyến nghị của CubeMX khi dùng RTOS), bật `USART` kết nối với CH340.

### Bước 1: Viết hàm in log console qua UART

Xây dựng hàm in chuỗi log kèm tên Task/mốc thời gian qua UART và kết nối Hercules để theo dõi.

### Bước 2: Thử nghiệm nhiều Task

Tạo ít nhất 2 Task có độ ưu tiên khác nhau (ví dụ Task ưu tiên cao và Task ưu tiên thấp), sử dụng `osDelay()` và quan sát thứ tự dòng log xuất hiện trên Hercules.

## Giải thích nguyên lý (Tự điền)

### 1. Điều gì xảy ra khi Task ưu tiên cao chạy và khi nó gặp `osDelay`

> <!-- TODO: Tự mô tả lại thứ tự chuyển trạng thái Ready -> Running -> Blocked dựa trên log thực tế -->
> _Chưa có nội dung._

### 2. Vai trò của Stack, TCB và hai thanh ghi `PC`, `SP` trong Context Switching

> <!-- TODO: Tự trình bày bằng lời của bạn cách Cortex-M3 lưu/khôi phục ngữ cảnh giữa hai Task -->
> _Chưa có nội dung._

## Hình ảnh và video thí nghiệm

### Hình ảnh

Đặt ảnh cấu hình Task/Heap trên CubeMX và ảnh log console trên phần mềm Hercules vào [`./images/`](./images/).

<!-- TODO: Bỏ comment và cập nhật đường dẫn ảnh thật
![Log thứ tự thực thi các Task trên Hercules](./images/rtos-hercules-log.png)
-->

_Chưa có hình ảnh thí nghiệm._

### Video minh họa

<!-- TODO: Gắn liên kết video hoặc kéo thả clip ngắn quay log Hercules chạy theo thời gian thực
[![Xem video thí nghiệm](./images/video-thumb.jpg)](https://duong-dan-video)
-->

_Chưa có video thí nghiệm._

## Sự cố gặp phải và cách khắc phục

| Hiện tượng | Nguyên nhân | Cách khắc phục |
| :--- | :--- | :--- |
| _Chưa ghi nhận_ | | |

## Mã nguồn

Toàn bộ mã nguồn và file `.ioc` của bài này được lưu trong [`./code/`](./code/).
