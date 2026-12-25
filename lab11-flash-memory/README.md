# Lab 11: Cấu trúc và thao tác bộ nhớ Flash nội

| Bước | Nội dung | Trạng thái |
| :--- | :--- | :--- |
| 0 | Kiểm tra sơ đồ vùng nhớ Flash 128 KB từ địa chỉ `0x08000000` | Chưa hoàn thành |
| 1 | Viết hàm Unlock, Erase (xóa trang) và ghi mảng dữ liệu vào Flash | Chưa hoàn thành |
| 2 | Đọc lại dữ liệu sau khi reset/mất nguồn để kiểm chứng lưu trữ bền vững | Chưa hoàn thành |
| 3 | Tự giải thích nguyên lý và cập nhật ảnh/video | Chưa hoàn thành |

## Mục tiêu học tập

- Hiểu cấu trúc bộ nhớ Flash 128 KB trên STM32F103C8T6 bắt đầu từ địa chỉ `0x08000000`.
- Nắm vững quy trình Unlock, xóa theo trang (Erase), ghi dữ liệu trực tiếp vào Flash và Lock lại để bảo vệ.
- Thực hành lưu và đọc lại một mảng dữ liệu mà không bị mất khi reset hoặc tắt nguồn.

## Chuẩn bị phần cứng và phần mềm

- Kit STM32F103C8T6 (Blue Pill) và mạch nạp ST-Link V2
- STM32CubeMX, Keil C v5 (MDK-ARM)

> **Cảnh báo:** Tuyệt đối **không xóa hoặc ghi đè** lên các page Flash đang chứa mã chương trình đang chạy (thường nằm ở đầu vùng `0x08000000`). Luôn chọn địa chỉ ở cuối vùng nhớ Flash chưa sử dụng và kiểm tra dung lượng Flash thực tế của chip đang dùng (một số chip STM32F103C8T6 có thể ghi 64 KB trong datasheet dù nhiều kit hỗ trợ 128 KB).

## Tổng quan kiến thức

- **Địa chỉ Flash nội STM32F1**: Bắt đầu tại địa chỉ **`0x08000000`**, dung lượng 128 KB theo cấu hình kit Blue Pill trong lộ trình (gồm 128 page, mỗi page 1 KB).
- **Quy trình ghi dữ liệu chuẩn vào Flash**:
  1. `Unlock` bộ điều khiển Flash (`HAL_FLASH_Unlock()`).
  2. `Erase` page đích trước khi ghi (`HAL_FLASHEx_Erase()`), vì bit trong Flash chỉ chuyển được từ `1` sang `0` khi ghi và chỉ về `1` khi xóa cả page.
  3. `Program` ghi dữ liệu theo đơn vị hỗ trợ (half-word 16 bit / word 32 bit qua `HAL_FLASH_Program()`).
  4. `Lock` lại bộ điều khiển Flash (`HAL_FLASH_Lock()`).

## Các bước thực hiện

### Bước 0: Chọn vùng địa chỉ lưu dữ liệu an toàn

Xác định kích thước firmware sau khi biên dịch (file `.map` hoặc thông báo `Program Size` trên Keil C v5) và chọn một page trống ở cuối Flash để lưu mảng dữ liệu.

### Bước 1: Viết hàm đọc/ghi mảng vào Flash

Xây dựng hàm xóa page, hàm ghi mảng dữ liệu vào địa chỉ đích và hàm đọc ngược mảng đó từ Flash.

### Bước 2: Kiểm chứng sau khi reset

Ghi dữ liệu vào Flash, sau đó ngắt nguồn hoặc nhấn nút Reset (không chạy lại hàm ghi), đọc lại địa chỉ đó trong Debug/UART để xác nhận dữ liệu vẫn còn nguyên.

## Giải thích nguyên lý (Tự điền)

### 1. Sơ đồ phân bố địa chỉ Flash (`0x08000000` trở đi) và lý do phải xóa trước khi ghi

> <!-- TODO: Tự trình bày bằng lời của bạn cấu trúc page Flash và lý do cần Unlock -> Erase -> Program -> Lock -->
> _Chưa có nội dung._

### 2. Sự khác nhau khi lưu mảng dữ liệu trong RAM và trong Flash

> <!-- TODO: Tự giải thích điều gì xảy ra khi reset hoặc mất nguồn -->
> _Chưa có nội dung._

## Hình ảnh và video thí nghiệm

### Hình ảnh

Đặt ảnh cửa sổ Memory / Watch Window trên Keil Debug trước và sau khi reset vào [`./images/`](./images/).

<!-- TODO: Bỏ comment và cập nhật đường dẫn ảnh thật
![Vùng nhớ Flash trên cửa sổ Memory của Keil](./images/flash-memory-view.png)
-->

_Chưa có hình ảnh thí nghiệm._

### Video minh họa

<!-- TODO: Gắn liên kết video hoặc kéo thả clip ngắn chứng minh dữ liệu còn sau khi reset
[![Xem video thí nghiệm](./images/video-thumb.jpg)](https://duong-dan-video)
-->

_Chưa có video thí nghiệm._

## Sự cố gặp phải và cách khắc phục

| Hiện tượng | Nguyên nhân | Cách khắc phục |
| :--- | :--- | :--- |
| _Chưa ghi nhận_ | | |

## Mã nguồn

Toàn bộ mã nguồn và file `.ioc` của bài này được lưu trong [`./code/`](./code/).
