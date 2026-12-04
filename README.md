# Mạch cân loadcell sử dụng op-amp

Dự án thiết kế mạch cân điện tử dùng loadcell cầu điện trở 4 dây. Tín hiệu vi sai từ loadcell được khuếch đại bằng op-amp MCP6002 rồi đưa vào ADC rời. Arduino Nano đảm nhiệm việc đọc ADC qua I²C, quy đổi sang khối lượng sau khi hiệu chuẩn và gửi kết quả đến màn hình LCD I²C.

![Hình 3D của bo mạch cân loadcell](loadcell_3D.png)

## Nguyên lý hoạt động

1. **Cấp nguồn.** Mạch nhận 12 V DC qua jack nguồn. IC ổn áp L7805CV tạo đường 5 V để cấp nguồn cho các khối trên bo và kích thích cầu điện trở của loadcell.
2. **Khuếch đại tín hiệu.** Hai op-amp U1 và U2 nhận tín hiệu vi sai từ loadcell. Với `R2 = R3 = 10 kΩ` và `R1 = 33 Ω`, hệ số khuếch đại vi sai danh định của tầng đầu là `1 + (R2 + R3)/R1 ≈ 607`. U3 lấy hiệu hai điện áp đầu ra với hệ số khuếch đại bằng 1.
3. **Lọc và số hóa.** Bộ lọc thông thấp R8–C3 giảm nhiễu cao tần trước khi tín hiệu đi vào chân `A0` của đầu nối ADC `AD1`. Chân `A1` trên đầu nối này được nối GND theo sơ đồ.
4. **Xử lý và hiển thị.** Arduino Nano giao tiếp với ADC và LCD trên cùng bus I²C, dùng `A4` cho `SDA` và `A5` cho `SCL`.

## Đấu nối

| Đầu nối | Chân | Kết nối theo sơ đồ |
| --- | --- | --- |
| `LC1` | `1`, `2` | Hai dây tín hiệu của loadcell, lần lượt vào `U1+` và `U2+` |
| `LC2` | `1`, `2` | Hai dây kích thích cầu, lần lượt vào `+5 V` (`E+`) và `GND` (`E−`) |
| `AD1` | `1` đến `10` | `+5 V`, `GND`, `SCL`, `SDA`, `ADDR`, `ALRT`, `A0`, `A1`, `A2`, `A3` |
| `L1` (LCD) | `1` đến `4` | `SCL`, `SDA`, `+5 V`, `GND` |

Đối chiếu ký hiệu dây với tài liệu của loadcell và thứ tự chân với module ADC, LCD thực tế trước khi đấu. Sơ đồ dùng ký hiệu `AD1` cho đầu nối ADC và chưa ghi mã module.

**Nguồn Arduino Nano.** Sơ đồ hiện nối đường 5 V vào `VIN`, trong khi Arduino Nano cổ điển yêu cầu 7–12 V tại chân này. Cần chỉnh cách cấp nguồn cho Nano trước khi lắp ráp theo sơ đồ. [Hướng dẫn cấp nguồn của Arduino](https://docs.arduino.cc/learn/electronics/power-pins/)

## Hiệu chuẩn cân

1. Để bàn cân không tải và ghi giá trị ADC tại điểm 0.
2. Đặt một quả cân có khối lượng đã biết và ghi giá trị ADC tương ứng.
3. Tính hệ số quy đổi bằng chênh lệch hai giá trị ADC chia cho khối lượng quả cân. Khi cân, lấy giá trị ADC hiện tại trừ giá trị tại điểm 0 rồi chia cho hệ số này.

Thư mục hiện chứa các tệp thiết kế phần cứng. Chương trình Arduino để đọc ADC, hiệu chuẩn và hiển thị chưa được cung cấp.

## Tệp dự án

| Tệp | Nội dung |
| --- | --- |
| [Mach_loadcell.pdsprj](Mach_loadcell.pdsprj) | Tệp dự án để mở trong Proteus |
| [schematic_loadcell.pdf](schematic_loadcell.pdf) | Sơ đồ nguyên lý của mạch |
| [pcb_loadcell.pdf](pcb_loadcell.pdf) | Bản vẽ đường mạch PCB |
| [loadcell_3D.png](loadcell_3D.png) | Hình dựng 3D của bo mạch |
