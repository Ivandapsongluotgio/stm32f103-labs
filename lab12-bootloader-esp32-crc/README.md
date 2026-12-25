# Lab 12: Bootloader cập nhật firmware từ ESP32 với CRC

| Bước | Nội dung | Trạng thái |
| :--- | :--- | :--- |
| 0 | Thiết kế sơ đồ phân vùng Flash cho Bootloader và Application | Chưa hoàn thành |
| 1 | Xây dựng Bootloader nhảy sang Application và cấu hình vector table | Chưa hoàn thành |
| 2 | Nhận gói tin firmware từ server ESP32 và kiểm tra toàn vẹn bằng CRC | Chưa hoàn thành |
| 3 | Hoàn thiện quy trình cập nhật, tự giải thích nguyên lý và cập nhật ảnh/video | Chưa hoàn thành |

## Mục tiêu học tập

- Hiểu cách phân chia vùng nhớ Flash để chạy song song Bootloader và Application trên STM32F103C8T6.
- Hiểu vai trò của kiểm tra toàn vẹn dữ liệu bằng **CRC** khi nhận firmware từ bên ngoài trước khi cập nhật.
- Hoàn thiện hệ thống Bootloader nhận firmware từ server ESP32 và cập nhật sang ứng dụng mới.

## Chuẩn bị phần cứng và phần mềm

- Kit STM32F103C8T6 (Blue Pill) và mạch nạp ST-Link V2
- Module Wi-Fi ESP32
- Dây cắm (và USB-TTL CH340 nếu cần theo dõi log debug)
- STM32CubeMX, Keil C v5 (MDK-ARM)

> **Lưu ý:** Khi chuyển giao từ Bootloader sang Application, phải đảm bảo dừng/de-init các ngoại vi, ngắt đang hoạt động, cập nhật địa chỉ `VTOR` (Vector Table Offset Register) của Application và đặt lại con trỏ Stack (`MSP`) đúng địa chỉ đầu của Application. Nếu kết nối UART trực tiếp giữa ESP32 và STM32, nối chéo `TX` - `RX` và nối chung `GND` (cả hai đều dùng mức logic 3.3V).

## Tổng quan kiến thức

- **Phân vùng Flash**: Chia bộ nhớ Flash 128 KB (từ `0x08000000`) thành các vùng riêng biệt, ví dụ:
  - Vùng **Bootloader** (tại `0x08000000`): Chạy đầu tiên khi reset, quyết định cập nhật firmware mới hay nhảy vào ứng dụng chính.
  - Vùng **Application** (địa chỉ bắt đầu mới `APP_ADDR`): Chứa chương trình ứng dụng chính (cần cấu hình lại `IROM1` trên Keil và `SCB->VTOR`).
  - Vùng cờ trạng thái / metadata (nếu dùng): Lưu cờ báo cập nhật, kích thước firmware và mã CRC.
- **CRC (Cyclic Redundancy Check)**: Giá trị kiểm tra tính toàn vẹn của gói tin/file firmware. Chỉ khi CRC tính được trên STM32 khớp với CRC từ phía gửi (ESP32), Bootloader mới chấp nhận ghi/khởi chạy firmware mới.

## Các bước thực hiện

### Bước 0: Ghi lại sơ đồ phân vùng Flash thực tế

| Vùng nhớ | Địa chỉ bắt đầu | Kích thước | Vai trò |
| :--- | :--- | :--- | :--- |
| Bootloader | `0x08000000` | | |
| Application | | | |
| Cờ / Metadata (nếu có) | | | |

### Bước 1: Hoàn thiện Bootloader và nhảy sang Application

Xây dựng hàm `jump_to_app()` kiểm tra địa chỉ hợp lệ, de-init ngoại vi, gán `MSP` và nhảy đến Reset Handler của Application.

### Bước 2: Nhận firmware từ server ESP32 và kiểm tra CRC

Cài đặt giao thức nhận gói tin firmware từ ESP32 (kế thừa thao tác Flash từ Lab 11), tính và đối chiếu CRC trước khi xác nhận cập nhật và khởi chạy ứng dụng mới.

## Giải thích nguyên lý (Tự điền)

### 1. Sơ đồ phân vùng Flash và cơ chế nhảy từ Bootloader sang Application (`MSP`, `VTOR`, Reset Handler)

> <!-- TODO: Tự trình bày bằng lời của bạn quá trình CPU chuyển từ Bootloader sang chạy Application -->
> _Chưa có nội dung._

### 2. Quy trình truyền firmware từ server ESP32 và vai trò của CRC khi cập nhật lỗi

> <!-- TODO: Tự giải thích điều gì xảy ra nếu gói tin bị hỏng giữa đường truyền và cách CRC ngăn ghi/chạy firmware lỗi -->
> _Chưa có nội dung._

## Hình ảnh và video thí nghiệm

### Hình ảnh

Đặt ảnh đấu nối STM32 - ESP32, cấu hình `IROM1` trên Keil, log nhận gói tin/CRC và trạng thái sau khi cập nhật vào [`./images/`](./images/).

<!-- TODO: Bỏ comment và cập nhật đường dẫn ảnh thật
![Hệ thống Bootloader STM32 và ESP32](./images/bootloader-setup.jpg)
![Log nhận firmware và kiểm tra CRC](./images/bootloader-crc-log.png)
-->

_Chưa có hình ảnh thí nghiệm._

### Video minh họa

<!-- TODO: Gắn liên kết video hoặc kéo thả clip ngắn quay quá trình cập nhật firmware từ phiên bản cũ sang phiên bản mới
[![Xem video thí nghiệm](./images/video-thumb.jpg)](https://duong-dan-video)
-->

_Chưa có video thí nghiệm._

## Sự cố gặp phải và cách khắc phục

| Hiện tượng | Nguyên nhân | Cách khắc phục |
| :--- | :--- | :--- |
| _Chưa ghi nhận_ | | |

## Mã nguồn

Toàn bộ mã nguồn Bootloader, Application, code ESP32 và file `.ioc` của bài này được lưu trong [`./code/`](./code/).
