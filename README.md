<p align="center">
  <picture>
    <source media="(prefers-color-scheme: dark)" srcset="./assets/header-dark.svg">
    <source media="(prefers-color-scheme: light)" srcset="./assets/header-light.svg">
    <img alt="Anna Khmel — FPGA &amp; RTL Design, Embedded Systems" src="./assets/header-dark.svg" width="100%">
  </picture>
</p>

<p align="center">
<a href="https://www.linkedin.com/in/anna-khmel-08b2a739b/">
<img src="https://img.shields.io/badge/LinkedIn-0077B5?style=for-the-badge&logo=linkedin&logoColor=white"/>
</a>

<a href="mailto:anna.hmel.6@gmail.com">
<img src="https://img.shields.io/badge/Gmail-EA4335?style=for-the-badge&logo=gmail&logoColor=white"/>
</a>
</p>

<p align="center">
  Computer Software Engineering student at <strong>BSUIR</strong> (Minsk) focused on digital hardware design and low-level embedded firmware — from VHDL processors and SRAM PUFs on Artix-7 to multi-IMU DMA acquisition pipelines on STM32.
</p>

## 🔹 Digital Hardware & FPGA

<table>
  <tr>
    <td width="50%" valign="top">
      <a href="https://github.com/hmeeeel/single_risc_v"><strong>Single-Cycle RISC-V Processor</strong></a>
      <br/><br/>
      Full <strong>RV32I</strong> base ISA in VHDL with a memory-mapped <strong>LFSR hardware accelerator</strong> and <strong>CoreMark</strong> benchmark port, simulated and synthesized in Vivado for Digilent Basys 3 (Artix-7).
      <br/><br/>
      <code>VHDL</code> <code>RV32I</code> <code>Artix-7</code> <code>Vivado</code> <code>CoreMark</code>
    </td>
    <td width="50%" valign="top">
      <a href="https://github.com/hmeeeel/fpga-vhdl-labs"><strong>FPGA Digital Design Labs &amp; SRAM PUF</strong></a>
      <br/><br/>
      Six progressive RTL designs on Basys 3: delay-annotated logic, 2R1W forwarding register file, FSMs, microprogrammed control units, and an <strong>8192-cell SRAM PUF</strong> with custom 115200 UART TX and JTAG capture automation.
      <br/><br/>
      <code>VHDL</code> <code>Vivado</code> <code>FSM</code> <code>SRAM PUF</code> <code>Tcl</code>
    </td>
  </tr>
</table>

## 🔹 Embedded Systems

<table>
  <tr>
    <td width="50%" valign="top">
      <a href="https://github.com/hmeeeel/stm32-gait-recorder"><strong>STM32 Multi-IMU Gait Recorder</strong></a>
      <br/><br/>
      4× MPU-6500/6050 on dual 400 kHz I²C + DMA (200 Hz DMP quaternions) and ADXL345 on SPI1 at 3200 Hz (FIFO + EXTI), with FatFs microSD binary logging (CRC-16, ~48 KB/s) and a 921.6k UART ring-buffer console.
      <br/><br/>
      <code>STM32F103</code> <code>C</code> <code>I2C / DMA</code> <code>SPI</code> <code>FatFs</code>
    </td>
    <td width="50%" valign="top">
      <a href="https://github.com/hmeeeel/arm_mocap"><strong>Dual-IMU Arm Motion Capture</strong></a>
      <br/><br/>
      Synchronous 200 Hz 6-axis DMP quaternion acquisition on STM32F103RB over dual I²C with CRC-framed binary telemetry and real-time Python 3D joint/elbow kinematics visualization.
      <br/><br/>
      <code>STM32F103</code> <code>MPU-6500</code> <code>DMP</code> <code>I2C</code> <code>Python</code>
    </td>
  </tr>
  <tr>
    <td width="50%" valign="top">
      <a href="https://github.com/hmeeeel/STM32-steering-wheel"><strong>STM32 Steering-Wheel Simulator</strong></a>
      <br/><br/>
      Analog joystick acquisition (<code>ADC1</code> + <code>DMA</code>) and <code>TIM3</code> PWM servo actuation on NUCLEO-F103RB paired with a Python ±540° steering kinematics model (17:1 ratio).
      <br/><br/>
      <code>STM32F103</code> <code>ADC / DMA</code> <code>PWM</code> <code>Python</code>
    </td>
    <td width="50%" valign="top">
      <a href="https://github.com/hmeeeel/win-usb-guard"><strong>USB Monitor &amp; Hardware Access Control</strong></a>
      <br/><br/>
      Native C++17 / Win32 API USB device monitoring and state control (CfgMgr32) paired with an <strong>Arduino Uno R3</strong> (ATmega328P) hardware authentication module over UART.
      <br/><br/>
      <code>C++17</code> <code>WinAPI</code> <code>ATmega328P</code> <code>UART</code>
    </td>
  </tr>
</table>

<details>
<summary>Other software &amp; systems projects (WinAPI, .NET, Android)</summary>
<br/>

Low-level Windows systems labs ([`winapi-system-programming`](https://github.com/hmeeeel/winapi-system-programming): DLLs, process virtual memory, ACLs, multithreading), a custom C# unit-testing framework ([`dotnet-unit-testing-framework`](https://github.com/hmeeeel/dotnet-unit-testing-framework)), a software 3D renderer ([`3d-renderer`](https://github.com/hmeeeel/3d-renderer)), and an Android guide app ([`museum-guide-android`](https://github.com/hmeeeel/museum-guide-android)).

</details>


## Tech Stack

### Digital Design & FPGA

VHDL • AMD Vivado • Basys 3 (Artix-7) • RTL Design • Simulation • Synthesis • FSM • Microprogrammed Control • RISC-V RV32I

### Embedded

C • STM32F103 (Cortex-M3) • HAL / DMA / I²C / SPI / UART / TIM • FatFs • STM32CubeMX • STM32CubeIDE • Arduino (ATmega328P)

### Software & APIs

C++17 • Win32 API • Python (telemetry, validation, JTAG/Tcl automation) • C# / .NET (WPF, Avalonia)

---

## Education

**Bachelor of Engineering, Computer Software Engineering** (2023 – present)<br>
Belarusian State University of Informatics and Radioelectronics, Minsk — Faculty of Computer Systems and Networks

**Languages:** • Belarusian • Russian • English
