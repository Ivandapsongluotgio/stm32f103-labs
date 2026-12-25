# Lab 02: GPIO và quy chuẩn đóng gói thư viện

| Bước | Nội dung | Trạng thái |
| :--- | :--- | :--- |
| 0 | Chuẩn bị mạch và cấu hình SYS, Clock, GPIO trên CubeMX | Chưa hoàn thành |
| 1 | Lập trình điều khiển LED và đọc nút nhấn | Chưa hoàn thành |
| 2 | Đóng gói thư viện `.c/.h` sử dụng `struct` cho LCD 16x2 (mở rộng LED 7 đoạn) | Chưa hoàn thành |
| 3 | Tự giải thích nguyên lý và cập nhật ảnh/video | Chưa hoàn thành |

## Mục tiêu học tập

- Nắm vững cấu trúc 3 Port GPIO (Port A, Port B, Port C) và từng Pin trên STM32F103C8T6.
- Hiểu mức logic điện áp đầu ra (3.3V / 0V) và nguyên lý cấp xung clock cho nhánh bus APB2 (tối đa 72 MHz).
- Cấu hình đúng chế độ Serial Wire để giữ lại chân nạp, và thực hành đóng gói thư viện `.c/.h` chuẩn bằng `struct` cho ngoại vi hiển thị.

## Chuẩn bị phần cứng và phần mềm

- Kit STM32F103C8T6 (Blue Pill) và mạch nạp ST-Link V2
- Board trắng (breadboard) và dây cắm
- Đèn LED (kèm điện trở hạn dòng), nút nhấn
- Màn hình LCD 16x2 (tùy chọn mở rộng: LED 7 đoạn)
- STM32CubeMX, Keil C v5 (MDK-ARM)

> **Cảnh báo:** Luôn bật chế độ **Serial Wire** trong mục `SYS -> Debug` trên STM32CubeMX để giữ hai chân nạp `PA13 (SWDIO)` và `PA14 (SWCLK)`. Nếu vô tình tắt Debug hoặc tái sử dụng hai chân này làm GPIO thông thường, bạn sẽ không nạp lại code qua ST-Link theo cách bình thường được (phải giữ nút Reset hoặc dùng chân BOOT0 để khôi phục).

## Tổng quan kiến thức

- **Cấu trúc Port và Pin**: Vi điều khiển STM32F103C8T6 có 3 Port chính là Port A, Port B và Port C (ví dụ `PC13`, `PA0`, `PB9`). Tại một thời điểm, mỗi chân chỉ hoạt động ở một chế độ duy nhất: Input, Output hoặc chức năng ngoại vi (Alternate Function / Analog).
- **Mức logic điện áp**: Ở chế độ Output, mức logic `1` tương ứng điện áp xấp xỉ 3.3V và mức logic `0` tương ứng 0V.
- **Xung clock APB2**: Các Port GPIO nằm trên nhánh bus APB2 (tối đa 72 MHz) và cần được cấp clock trước khi hoạt động.
- **Quy chuẩn đóng gói thư viện**: Tách mã điều khiển thiết bị thành cặp file `.h` (khai báo `struct` quản lý chân/cấu hình và prototype hàm) và `.c` (cài đặt chi tiết) để tái sử dụng gọn gàng giữa các project.

## Các bước thực hiện

### Bước 0: Cấu hình trên STM32CubeMX

1. Bật `SYS -> Debug -> Serial Wire` (giữ `PA13` và `PA14`).
2. Cấu hình xung clock hệ thống đạt **72 MHz** (kiểm tra nhánh APB2).
3. Gán các chân điều khiển LED, LCD 16x2 là `GPIO_Output` và chân nút nhấn là `GPIO_Input`.

### Bước 1: Điều khiển LED và nút nhấn

Viết chương trình bật/tắt hoặc đảo trạng thái LED theo tín hiệu đọc từ nút nhấn.

### Bước 2: Đóng gói thư viện `.c/.h` cho LCD 16x2

Xây dựng cặp file thư viện `.c/.h` sử dụng `struct` để mô tả các chân giao tiếp của LCD 16x2 (ví dụ RS, E, D4-D7 hoặc D0-D7 tùy cách đấu) và hiển thị chuỗi ký tự lên màn hình. Nếu còn thời gian, mở rộng áp dụng cùng cách đóng gói này cho LED 7 đoạn.

## Giải thích nguyên lý (Tự điền)

### 1. Cách hoạt động của GPIO Input/Output và lý do phải cấp clock nhánh APB2

> <!-- TODO: Tự trình bày bằng lời của bạn về Port/Pin, mức điện áp 0V/3.3V và vai trò của clock APB2 -->
> _Chưa có nội dung._

### 2. Lý do phải bật Serial Wire và lợi ích của việc đóng gói thư viện `.c/.h` dùng `struct`

> <!-- TODO: Tự giải thích vấn đề liên quan đến PA13/PA14 và ưu điểm khi tách thư viện LCD 16x2 bằng struct -->
> _Chưa có nội dung._

## Hình ảnh và video thí nghiệm

### Hình ảnh

Đặt ảnh chụp cấu hình Clock/Pinout trên CubeMX, mạch LED/nút nhấn và LCD 16x2 hiển thị kết quả vào [`./images/`](./images/).

<!-- TODO: Bỏ comment và cập nhật đường dẫn ảnh thật
![Mạch LED và nút nhấn](./images/gpio-led-button.jpg)
![Màn hình LCD 16x2 hiển thị](./images/lcd16x2-demo.jpg)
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

Toàn bộ mã nguồn, thư viện `.c/.h` và file `.ioc` của bài này được lưu trong [`./code/`](./code/).
