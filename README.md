<div align="center">
  <img src="./assets/banner.svg" width="100%" alt="Phạm Đỗ Hồng Phúc - Computer Engineering @ HCMUT" />
</div>

Mình là Phúc, sinh viên Kỹ thuật Máy tính (K25) ở Khoa Khoa học và Kỹ thuật Máy tính, ĐH Bách Khoa TP.HCM, và là thành viên MLIoT Lab. Mình thích làm việc ở tầng gần phần cứng: viết Verilog, vẽ mạch trong Altium, và viết firmware cho vi điều khiển.

Đây là những project mình thấy làm tới nơi tới chốn nhất. Mỗi repo đều có CI chạy test/build thật.

## Project

| Repo | Làm gì | Công nghệ |
| :-- | :-- | :-- |
| [RISC-CPU-BTL-HDL](https://github.com/phucphamdo/RISC-CPU-BTL-HDL) | CPU 32-bit kiểu accumulator, 15 lệnh, chạy trên FPGA Arty Z7. Có assembler và simulator bằng Python để đối chiếu với kết quả mô phỏng RTL. | Verilog, Vivado, Icarus, Python |
| [BLE_Env_Node_nRF54L15](https://github.com/phucphamdo/BLE_Env_Node_nRF54L15) | Mạch 2 lớp đo nhiệt độ/độ ẩm/áp suất, gửi qua BLE, chạy pin CR2032. Có tính trở kháng đường RF 2.4 GHz và firmware Zephyr mẫu. | Altium, nRF54L15, BME280, Zephyr |
| [Controlling-Robot-Car](https://github.com/phucphamdo/Controlling-Robot-Car) | Xe 4 bánh điều khiển bằng nghiêng tay: MPU6050 + Kalman filter gửi qua Bluetooth sang STM32 thứ hai điều khiển động cơ. Làm cùng nhóm ở MLIoT Lab. | STM32F103, C, HAL, CMake |
| [BTL_CO2104](https://github.com/phucphamdo/BTL_CO2104) | Bộ bài lab mô phỏng mạch điện (diode, BJT, op-amp, MOSFET) bằng LTspice. | LTspice, LaTeX, Python |

Ngoài ra: [i2c_demo_baremetal](https://github.com/phucphamdo/i2c_demo_baremetal) (I2C + UART viết thẳng thanh ghi STM32F103, đọc cảm biến AHT20), [MLIoT-Engineering-2026](https://github.com/phucphamdo/MLIoT-Engineering-2026) (bài tập ở lab) và [logbook_source](https://github.com/phucphamdo/logbook_source) (báo cáo thí nghiệm PSpice/Altium).

## Đang tập trung

- Làm quen Zephyr RTOS trên nRF54L15 và chờ board thật để test firmware
- Đào sâu timing/constraint cho FPGA (STA, clock enable thay vì clock chia)
- Viết test cho code C nhúng chạy được trên máy tính

## Công nghệ

`Verilog` `C` `Python` `Altium Designer` `LTspice` `Vivado` `STM32` `nRF Connect SDK` `CMake` `LaTeX`

## Liên hệ

[phuc.phamdo2510@hcmut.edu.vn](mailto:phuc.phamdo2510@hcmut.edu.vn) · [phucphamdo@gmail.com](mailto:phucphamdo@gmail.com)
