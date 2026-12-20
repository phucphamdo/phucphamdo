<div align="center">
  <img src="./assets/hero-banner.svg" width="100%" alt="Phạm Đỗ Hồng Phúc — Computer Engineering Banner" />

  <br/>

  [![Institution](https://img.shields.io/badge/HCMUT_(VNU--HCM)-Computer_Engineering-0284C7?style=flat-square&logo=academia&logoColor=white)](https://hcmut.edu.vn)
  [![Research Lab](https://img.shields.io/badge/Lab-Machine_Learning_%26_IoT_(MLIoT)-059669?style=flat-square&logo=raspberrypi&logoColor=white)](https://github.com/phucphamdo)
  [![Focus](https://img.shields.io/badge/Focus-RTL_%2F_FPGA_%7C_Embedded_MCU_%7C_Circuit_EDA-D97706?style=flat-square&logo=stmicroelectronics&logoColor=white)](https://github.com/phucphamdo)
  [![Academic Email](https://img.shields.io/badge/Email-phuc.phamdo2510%40hcmut.edu.vn-7C3AED?style=flat-square&logo=gmail&logoColor=white)](mailto:phuc.phamdo2510@hcmut.edu.vn)
</div>

<br/>

## `01 //` Engineering Profile

I am **Phạm Đỗ Hồng Phúc**, an undergraduate **Computer Engineering** student at the **Faculty of Computer Science and Engineering, Ho Chi Minh City University of Technology (HCMUT – VNU-HCM)**, and a member of the **Machine Learning & IoT Lab (MLIoT Lab)**.

My engineering work focuses on bridging **silicon/digital hardware** and **deterministic embedded software**—spanning **Verilog HDL RTL microprocessor & ALU design** synthesized on **Xilinx Artix-7 FPGA (`Vivado`)**, analog/semiconductor circuit verification in **LTspice/PSpice & Altium Designer**, register-level bare-metal firmware on **ARM Cortex-M3 (`STM32F103`)**, and real-time sensor fusion (**Kalman Filtering**, **6-DoF IMU kinematics**, **Finite State Machines**).

- **Academic Affiliation:** Faculty of Computer Science & Engineering, HCMUT (VNU-HCM)
- **Research & Engineering Group:** Machine Learning & IoT Lab (MLIoT Lab — HCMUT)
- **Core Interests:** Digital IC / RTL Design (`Verilog HDL`, `FPGA`, `RISC Microarchitecture`) · Bare-Metal Embedded Firmware (`ARM Cortex-M`, `CMSIS`, `I2C/UART/PWM`) · Analog/Electronic EDA (`LTspice`, `Altium`) · Real-Time Control & Edge ML
- **Contact:** [`phuc.phamdo2510@hcmut.edu.vn`](mailto:phuc.phamdo2510@hcmut.edu.vn) · [`phucphamdo@gmail.com`](mailto:phucphamdo@gmail.com)

<img src="./assets/section-divider.svg" width="100%" alt="PCB Bus Divider" />

## `02 //` Silicon-to-Algorithm Competency Stack

<div align="center">
  <img src="./assets/ce-architecture.svg" width="100%" alt="4-Layer Computer Engineering Competency Stack" />
</div>

<br/>

| Engineering Layer | Technologies, Architectures & Verification Tools |
| :--- | :--- |
| **Digital RTL & FPGA** | ![Verilog](https://img.shields.io/badge/Verilog_HDL_(IEEE_1364)-0284C7?style=flat-square) ![Vivado](https://img.shields.io/badge/Xilinx_Vivado_(Artix--7_FPGA)-B91C1C?style=flat-square) ![RISC](https://img.shields.io/badge/32--Bit_RISC_%26_ALU_Microarchitecture-0F172A?style=flat-square) ![STA](https://img.shields.io/badge/RTL_Testbench_%26_Static_Timing_(STA)-1E293B?style=flat-square) |
| **Embedded & Bare-Metal** | ![C](https://img.shields.io/badge/Embedded_C_(C99/C11)-00599C?style=flat-square&logo=c&logoColor=white) ![ARM](https://img.shields.io/badge/ARM_Cortex--M3-0091BD?style=flat-square&logo=arm&logoColor=white) ![STM32](https://img.shields.io/badge/STM32F103-03234B?style=flat-square&logo=stmicroelectronics&logoColor=white) ![CMSIS](https://img.shields.io/badge/CMSIS_Register--Level-0F172A?style=flat-square) ![Buses](https://img.shields.io/badge/I2C_%7C_UART_%7C_TIM_PWM-059669?style=flat-square) |
| **Analog EDA & Control** | ![LTspice](https://img.shields.io/badge/LTspice_(Analog_Devices)-B91C1C?style=flat-square) ![PSpice](https://img.shields.io/badge/Cadence_PSpice-DC2626?style=flat-square) ![Altium](https://img.shields.io/badge/Altium_Designer-A5915F?style=flat-square&logo=altiumdesigner&logoColor=white) ![Kalman](https://img.shields.io/badge/Discrete_Kalman_Filter-D97706?style=flat-square) ![FSM](https://img.shields.io/badge/Finite_State_Machines-D97706?style=flat-square) |
| **Build Systems & Edge ML** | ![CMake](https://img.shields.io/badge/CMake-064F8C?style=flat-square&logo=cmake&logoColor=white) ![Ninja](https://img.shields.io/badge/Ninja_Build-1E293B?style=flat-square) ![GCC](https://img.shields.io/badge/arm--none--eabi--gcc-475569?style=flat-square&logo=gnu&logoColor=white) ![Python](https://img.shields.io/badge/Python-3776AB?style=flat-square&logo=python&logoColor=white) ![NumPy](https://img.shields.io/badge/NumPy_%26_Pandas-013243?style=flat-square&logo=numpy&logoColor=white) ![LaTeX](https://img.shields.io/badge/XeLaTeX_%2F_TikZ-008080?style=flat-square&logo=latex&logoColor=white) |

<img src="./assets/section-divider.svg" width="100%" alt="PCB Bus Divider" />

## `03 //` Selected Engineering & Academic Repositories

| Repository | Domain | System Architecture & Technical Contributions | Stack |
| :--- | :--- | :--- | :--- |
| **[`RISC-CPU-BTL-HDL`](https://github.com/phucphamdo/RISC-CPU-BTL-HDL)** | **Digital RTL & FPGA Design** | **32-bit accumulator-based RISC microprocessor & 15-opcode combinational ALU** in Verilog HDL. Features 8-state hardwired FSM controller, shared tri-state bus, unit/system testbenches, and **Xilinx Vivado Artix-7 (`Arty Z7`)** synthesis (`232` LUTs, `55` FFs, **`TNS = 0.000 ns`**). | `Verilog HDL` `Vivado` `Artix-7 FPGA` `RTL/STA` |
| **[`Controlling-Robot-Car`](https://github.com/phucphamdo/Controlling-Robot-Car)** | **Embedded Control & Sensor Fusion** | Dual-MCU wireless gesture-controlled 4WD vehicle. Implements a **2-state discrete Kalman filter** on 6-DoF `MPU6050` IMU data, **quadratic deadzone control law**, `HC-05` Bluetooth UART telemetry framing, and **4-channel TIM PWM Adaptive Curvature Drive**. | `STM32F103` `Embedded C` `Kalman` `I2C/UART/PWM` |
| **[`i2c_demo_baremetal`](https://github.com/phucphamdo/i2c_demo_baremetal)** | **Bare-Metal MCU Firmware** | Direct register-level firmware on **ARM Cortex-M3** (`72 MHz` SYSCLK, zero HAL dependency). Features custom `I2C1` master driver (`100 kHz`), bus address scanner, `USART1` (`115200` baud) float logger, custom linker script (`STM32F103XX_FLASH.ld`), and `AHT20` 20-bit sensor decoding. | `CMSIS` `Bare-Metal C` `ASM` `CMake` |
| **[`BTL_CO2104`](https://github.com/phucphamdo/BTL_CO2104)** | **Circuit Simulation & EDA** | Complete 6-laboratory **LTspice Circuit Simulation Manual & Verification Suite** for *CO2103 Electric & Electronic Circuits* at HCMUT. Includes **72+ verified `.asc` schematics** (DC, Diode, BJT, Op-Amp, JFET/MOSFET), reference solutions, and PowerShell audit scripts. | `LTspice` `SPICE` `XeLaTeX` `PowerShell` |
| **[`logbook_source`](https://github.com/phucphamdo/logbook_source)** | **Semiconductors & PCB Design** | Six-volume laboratory monograph series on **Electronic Device Components**: PSpice circuit analysis, diode/BJT/FET semiconductor characterization, operational amplifier topologies, and **Altium Designer** schematic/PCB workflows. | `PSpice` `Altium` `XeLaTeX` `LuaLaTeX` |
| **[`mliot-embeddedc-2026-hw`](https://github.com/phucphamdo/mliot-embeddedc-2026-hw)** | **Firmware Architecture & CLI Build** | Structured Embedded C engineering portfolio at **MLIoT Lab**: industrial furnace **FSM** & `volatile`/bitwise register safety, 16-bit union/bit-field memory layout, headless **CMake + Ninja + `STM32_Programmer_CLI`** automation, and STM32 GPIO matrix keypad scanning. | `Embedded C` `STM32` `CMake` `Ninja` |
| **[`mliot-pyml-2026-hw`](https://github.com/phucphamdo/mliot-pyml-2026-hw)** | **Numerical Optimization & ML** | First-principles implementation of **Gradient Descent** numerical optimization, exploratory data analysis (EDA) on multivariate datasets with `NumPy`/`Pandas`, and supervised classification pipelines at **MLIoT Lab**. | `Python` `NumPy` `Pandas` `Jupyter` |

<img src="./assets/section-divider.svg" width="100%" alt="PCB Bus Divider" />

## `04 //` Engineering Methodology

```text
[ Analytical & RTL Spec ] ──► [ Vivado STA / SPICE Simulation ] ──► [ FPGA Bitstream & Bare-Metal C ] ──► [ Silicon & Hardware Validation ]
  ISA · KVL/KCL · Kinematics     Verilog TB · LTspice · Python         Artix-7 · STM32F103 · CMake          Waveform · Logic Analyzer · UART
```

<div align="center">
  <sub>Designed &amp; maintained by <b>Phạm Đỗ Hồng Phúc</b> · Faculty of Computer Science &amp; Engineering, HCMUT (VNU-HCM)</sub>
</div>
