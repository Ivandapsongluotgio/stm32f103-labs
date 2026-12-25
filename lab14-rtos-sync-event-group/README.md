# Lab 14: RTOS - Truyền tin, đồng bộ và Event Group

| Bước | Nội dung | Trạng thái |
| :--- | :--- | :--- |
| 0 | Ôn lại và phân biệt Queue, Semaphore, Mutex và Event Group | Chưa hoàn thành |
| 1 | Cấu hình project FreeRTOS và UART log (Hercules) | Chưa hoàn thành |
| 2 | Điều phối nhiều Task bằng `xEventGroupSetBits` và `xEventGroupWaitBits` | Chưa hoàn thành |
| 3 | Tự giải thích nguyên lý và cập nhật ảnh/video | Chưa hoàn thành |

## Mục tiêu học tập

- Hiểu mục đích sử dụng của các cơ chế truyền tin và đồng bộ trong RTOS: Message Queue, Mail Queue, Semaphore, Mutex và Event Group.
- Thực hành điều phối song song nhiều Task bằng Event Group (`xEventGroupSetBits`, `xEventGroupWaitBits`) và kiểm chứng qua log UART trên Hercules.

## Chuẩn bị phần cứng và phần mềm

- Kit STM32F103C8T6 (Blue Pill) và mạch nạp ST-Link V2
- Mạch chuyển đổi USB-TTL CH340 và dây cắm
- STM32CubeMX, Keil C v5 (MDK-ARM) và phần mềm terminal **Hercules**

> **Lưu ý:** Khi nhiều Task cùng ghi log ra một cổng UART, dữ liệu có thể bị chèn lẫn vào nhau. Có thể dùng Mutex để bảo vệ hàm in log UART nếu cần.

## Tổng quan kiến thức

- **Message Queue / Mail Queue**: Truyền dữ liệu (giá trị hoặc cấu trúc/gói tin) an toàn giữa các Task (hoặc từ ISR sang Task).
- **Semaphore**: Cơ chế báo hiệu (signaling) hoặc quản lý số lượng tài nguyên dùng chung.
- **Mutex**: Cơ chế khóa loại trừ tương hỗ (mutual exclusion) giúp bảo vệ tài nguyên dùng chung (như UART, I2C, biến toàn cục) không bị nhiều Task truy cập đồng thời.
- **Event Group**: Hỗ trợ tối đa **24 flag** (24 bit sự kiện trong cấu hình FreeRTOS chuẩn 32 bit tick) để đồng bộ và điều phối song song nhiều Task dựa trên tổ hợp nhiều điều kiện sự kiện:
  - `xEventGroupSetBits()`: Bật một hoặc nhiều bit sự kiện.
  - `xEventGroupWaitBits()`: Chờ một hoặc tất cả các bit sự kiện mong muốn được bật (cấu hình qua tham số chờ `AND` / `OR` và cờ tự xóa bit khi thoát chờ).

## Các bước thực hiện

### Bước 0: Chuẩn bị khung project

Kế thừa cấu hình FreeRTOS và hàm in log UART từ Lab 13 (nên lưu project riêng trong [`./code/`](./code/) của Lab 14).

### Bước 1: Điều phối nhiều Task bằng Event Group

1. Tạo một Event Group bằng `xEventGroupCreate()`.
2. Thiết kế tối thiểu 2 Task phát sự kiện (gọi `xEventGroupSetBits` để bật các bit riêng biệt, ví dụ `BIT_0`, `BIT_1`) và 1 Task chờ sự kiện (gọi `xEventGroupWaitBits`).
3. In log ra Hercules để quan sát thời điểm từng bit được set và thời điểm Task chờ được đánh thức.

_(Mở rộng: thử kết hợp thêm Message Queue, Mail Queue, Semaphore hoặc Mutex trong cùng bài toán.)_

## Giải thích nguyên lý (Tự điền)

### 1. Phân biệt nhanh khi nào dùng Queue, Semaphore, Mutex và Event Group

> <!-- TODO: Tự tóm tắt tình huống dùng từng cơ chế bằng lời của bạn -->

| Cơ chế | Dùng để làm gì | Ví dụ tình huống thực tế |
| :--- | :--- | :--- |
| Message Queue / Mail Queue | | |
| Semaphore | | |
| Mutex | | |
| Event Group | | |

### 2. Cơ chế hoạt động của `xEventGroupSetBits` và `xEventGroupWaitBits` (chờ 1 bit vs chờ nhiều bit)

> <!-- TODO: Tự giải thích các tham số chính và trình tự log bạn quan sát được trên Hercules -->
> _Chưa có nội dung._

## Hình ảnh và video thí nghiệm

### Hình ảnh

Đặt ảnh log Hercules thể hiện quá trình set bit và task chờ được kích hoạt vào [`./images/`](./images/).

<!-- TODO: Bỏ comment và cập nhật đường dẫn ảnh thật
![Log điều phối Task bằng Event Group trên Hercules](./images/event-group-hercules.png)
-->

_Chưa có hình ảnh thí nghiệm._

### Video minh họa

<!-- TODO: Gắn liên kết video hoặc kéo thả clip ngắn quay log Hercules trên GitHub web
[![Xem video thí nghiệm](./images/video-thumb.jpg)](https://duong-dan-video)
-->

_Chưa có video thí nghiệm._

## Sự cố gặp phải và cách khắc phục

| Hiện tượng | Nguyên nhân | Cách khắc phục |
| :--- | :--- | :--- |
| _Chưa ghi nhận_ | | |

## Mã nguồn

Toàn bộ mã nguồn và file `.ioc` của bài này được lưu trong [`./code/`](./code/).
