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

<p>
  <picture>
    <source media="(prefers-color-scheme: dark)" srcset="https://img.shields.io/badge/VHDL-161b22?style=for-the-badge&logo=data%3Aimage%2Fsvg%2Bxml%3Bbase64%2CPHN2ZyB4bWxucz0iaHR0cDovL3d3dy53My5vcmcvMjAwMC9zdmciIHZpZXdCb3g9IjAgMCAyNCAyNCIgZmlsbD0ibm9uZSIgc3Ryb2tlPSIjNThBNkZGIiBzdHJva2Utd2lkdGg9IjIiIHN0cm9rZS1saW5lY2FwPSJyb3VuZCI%2BPHJlY3QgeD0iNiIgeT0iNiIgd2lkdGg9IjEyIiBoZWlnaHQ9IjEyIiByeD0iMS41Ii8%2BPHBhdGggZD0iTTkgMXY1TTE1IDF2NU05IDE4djVNMTUgMTh2NU0xIDloNU0xIDE1aDVNMTggOWg1TTE4IDE1aDUiLz48L3N2Zz4%3D">
    <source media="(prefers-color-scheme: light)" srcset="https://img.shields.io/badge/VHDL-eaeef2?style=for-the-badge&logo=data%3Aimage%2Fsvg%2Bxml%3Bbase64%2CPHN2ZyB4bWxucz0iaHR0cDovL3d3dy53My5vcmcvMjAwMC9zdmciIHZpZXdCb3g9IjAgMCAyNCAyNCIgZmlsbD0ibm9uZSIgc3Ryb2tlPSIjMDk2OURBIiBzdHJva2Utd2lkdGg9IjIiIHN0cm9rZS1saW5lY2FwPSJyb3VuZCI%2BPHJlY3QgeD0iNiIgeT0iNiIgd2lkdGg9IjEyIiBoZWlnaHQ9IjEyIiByeD0iMS41Ii8%2BPHBhdGggZD0iTTkgMXY1TTE1IDF2NU05IDE4djVNMTUgMTh2NU0xIDloNU0xIDE1aDVNMTggOWg1TTE4IDE1aDUiLz48L3N2Zz4%3D">
    <img src="https://img.shields.io/badge/VHDL-161b22?style=for-the-badge&logo=data%3Aimage%2Fsvg%2Bxml%3Bbase64%2CPHN2ZyB4bWxucz0iaHR0cDovL3d3dy53My5vcmcvMjAwMC9zdmciIHZpZXdCb3g9IjAgMCAyNCAyNCIgZmlsbD0ibm9uZSIgc3Ryb2tlPSIjNThBNkZGIiBzdHJva2Utd2lkdGg9IjIiIHN0cm9rZS1saW5lY2FwPSJyb3VuZCI%2BPHJlY3QgeD0iNiIgeT0iNiIgd2lkdGg9IjEyIiBoZWlnaHQ9IjEyIiByeD0iMS41Ii8%2BPHBhdGggZD0iTTkgMXY1TTE1IDF2NU05IDE4djVNMTUgMTh2NU0xIDloNU0xIDE1aDVNMTggOWg1TTE4IDE1aDUiLz48L3N2Zz4%3D" alt="VHDL" />
  </picture>
  <picture>
    <source media="(prefers-color-scheme: dark)" srcset="https://img.shields.io/badge/AMD_Vivado-161b22?style=for-the-badge&logo=amd&logoColor=ED1C24">
    <source media="(prefers-color-scheme: light)" srcset="https://img.shields.io/badge/AMD_Vivado-eaeef2?style=for-the-badge&logo=amd&logoColor=D91E18">
    <img src="https://img.shields.io/badge/AMD_Vivado-161b22?style=for-the-badge&logo=amd&logoColor=ED1C24" alt="AMD Vivado" />
  </picture>
  <picture>
    <source media="(prefers-color-scheme: dark)" srcset="https://img.shields.io/badge/Basys_3_%C2%B7_Artix--7-161b22?style=for-the-badge&logo=data%3Aimage%2Fsvg%2Bxml%3Bbase64%2CPHN2ZyB4bWxucz0iaHR0cDovL3d3dy53My5vcmcvMjAwMC9zdmciIHZpZXdCb3g9IjAgMCAyNCAyNCIgZmlsbD0ibm9uZSIgc3Ryb2tlPSIjNzlDMEZGIiBzdHJva2Utd2lkdGg9IjEuOSI%2BPHJlY3QgeD0iMyIgeT0iMyIgd2lkdGg9IjciIGhlaWdodD0iNyIgcng9IjEiLz48cmVjdCB4PSIxNCIgeT0iMyIgd2lkdGg9IjciIGhlaWdodD0iNyIgcng9IjEiLz48cmVjdCB4PSIzIiB5PSIxNCIgd2lkdGg9IjciIGhlaWdodD0iNyIgcng9IjEiLz48cmVjdCB4PSIxNCIgeT0iMTQiIHdpZHRoPSI3IiBoZWlnaHQ9IjciIHJ4PSIxIi8%2BPHBhdGggZD0iTTEwIDYuNWg0TTEwIDE3LjVoNE02LjUgMTB2NE0xNy41IDEwdjQiLz48L3N2Zz4%3D">
    <source media="(prefers-color-scheme: light)" srcset="https://img.shields.io/badge/Basys_3_%C2%B7_Artix--7-eaeef2?style=for-the-badge&logo=data%3Aimage%2Fsvg%2Bxml%3Bbase64%2CPHN2ZyB4bWxucz0iaHR0cDovL3d3dy53My5vcmcvMjAwMC9zdmciIHZpZXdCb3g9IjAgMCAyNCAyNCIgZmlsbD0ibm9uZSIgc3Ryb2tlPSIjMDU1MEFFIiBzdHJva2Utd2lkdGg9IjEuOSI%2BPHJlY3QgeD0iMyIgeT0iMyIgd2lkdGg9IjciIGhlaWdodD0iNyIgcng9IjEiLz48cmVjdCB4PSIxNCIgeT0iMyIgd2lkdGg9IjciIGhlaWdodD0iNyIgcng9IjEiLz48cmVjdCB4PSIzIiB5PSIxNCIgd2lkdGg9IjciIGhlaWdodD0iNyIgcng9IjEiLz48cmVjdCB4PSIxNCIgeT0iMTQiIHdpZHRoPSI3IiBoZWlnaHQ9IjciIHJ4PSIxIi8%2BPHBhdGggZD0iTTEwIDYuNWg0TTEwIDE3LjVoNE02LjUgMTB2NE0xNy41IDEwdjQiLz48L3N2Zz4%3D">
    <img src="https://img.shields.io/badge/Basys_3_%C2%B7_Artix--7-161b22?style=for-the-badge&logo=data%3Aimage%2Fsvg%2Bxml%3Bbase64%2CPHN2ZyB4bWxucz0iaHR0cDovL3d3dy53My5vcmcvMjAwMC9zdmciIHZpZXdCb3g9IjAgMCAyNCAyNCIgZmlsbD0ibm9uZSIgc3Ryb2tlPSIjNzlDMEZGIiBzdHJva2Utd2lkdGg9IjEuOSI%2BPHJlY3QgeD0iMyIgeT0iMyIgd2lkdGg9IjciIGhlaWdodD0iNyIgcng9IjEiLz48cmVjdCB4PSIxNCIgeT0iMyIgd2lkdGg9IjciIGhlaWdodD0iNyIgcng9IjEiLz48cmVjdCB4PSIzIiB5PSIxNCIgd2lkdGg9IjciIGhlaWdodD0iNyIgcng9IjEiLz48cmVjdCB4PSIxNCIgeT0iMTQiIHdpZHRoPSI3IiBoZWlnaHQ9IjciIHJ4PSIxIi8%2BPHBhdGggZD0iTTEwIDYuNWg0TTEwIDE3LjVoNE02LjUgMTB2NE0xNy41IDEwdjQiLz48L3N2Zz4%3D" alt="Basys 3 (Artix-7)" />
  </picture>
  <picture>
    <source media="(prefers-color-scheme: dark)" srcset="https://img.shields.io/badge/RISC--V_RV32I-161b22?style=for-the-badge&logo=riscv&logoColor=F5B700">
    <source media="(prefers-color-scheme: light)" srcset="https://img.shields.io/badge/RISC--V_RV32I-eaeef2?style=for-the-badge&logo=riscv&logoColor=283272">
    <img src="https://img.shields.io/badge/RISC--V_RV32I-161b22?style=for-the-badge&logo=riscv&logoColor=F5B700" alt="RISC-V RV32I" />
  </picture>
</p>

<sub>RTL Design • Simulation • Synthesis • FSM • Microprogrammed Control</sub>

### Embedded

<p>
  <picture>
    <source media="(prefers-color-scheme: dark)" srcset="https://img.shields.io/badge/C-161b22?style=for-the-badge&logo=c&logoColor=A8B9CC">
    <source media="(prefers-color-scheme: light)" srcset="https://img.shields.io/badge/C-eaeef2?style=for-the-badge&logo=c&logoColor=00599C">
    <img src="https://img.shields.io/badge/C-161b22?style=for-the-badge&logo=c&logoColor=A8B9CC" alt="C" />
  </picture>
  <picture>
    <source media="(prefers-color-scheme: dark)" srcset="https://img.shields.io/badge/STM32F103-161b22?style=for-the-badge&logo=stmicroelectronics&logoColor=3BB4E5">
    <source media="(prefers-color-scheme: light)" srcset="https://img.shields.io/badge/STM32F103-eaeef2?style=for-the-badge&logo=stmicroelectronics&logoColor=03234B">
    <img src="https://img.shields.io/badge/STM32F103-161b22?style=for-the-badge&logo=stmicroelectronics&logoColor=3BB4E5" alt="STM32F103" />
  </picture>
  <picture>
    <source media="(prefers-color-scheme: dark)" srcset="https://img.shields.io/badge/Cortex--M3-161b22?style=for-the-badge&logo=arm&logoColor=00B4D8">
    <source media="(prefers-color-scheme: light)" srcset="https://img.shields.io/badge/Cortex--M3-eaeef2?style=for-the-badge&logo=arm&logoColor=007396">
    <img src="https://img.shields.io/badge/Cortex--M3-161b22?style=for-the-badge&logo=arm&logoColor=00B4D8" alt="Arm Cortex-M3" />
  </picture>
  <picture>
    <source media="(prefers-color-scheme: dark)" srcset="https://img.shields.io/badge/Arduino-161b22?style=for-the-badge&logo=arduino&logoColor=00B5AD">
    <source media="(prefers-color-scheme: light)" srcset="https://img.shields.io/badge/Arduino-eaeef2?style=for-the-badge&logo=arduino&logoColor=00878F">
    <img src="https://img.shields.io/badge/Arduino-161b22?style=for-the-badge&logo=arduino&logoColor=00B5AD" alt="Arduino" />
  </picture>
</p>

<sub>HAL / DMA / I²C / SPI / UART / TIM • FatFs • STM32CubeMX • STM32CubeIDE • ATmega328P</sub>

### Software & APIs

<p>
  <picture>
    <source media="(prefers-color-scheme: dark)" srcset="https://img.shields.io/badge/C%2B%2B17-161b22?style=for-the-badge&logo=cplusplus&logoColor=659AD2">
    <source media="(prefers-color-scheme: light)" srcset="https://img.shields.io/badge/C%2B%2B17-eaeef2?style=for-the-badge&logo=cplusplus&logoColor=00599C">
    <img src="https://img.shields.io/badge/C%2B%2B17-161b22?style=for-the-badge&logo=cplusplus&logoColor=659AD2" alt="C++17" />
  </picture>
  <picture>
    <source media="(prefers-color-scheme: dark)" srcset="https://img.shields.io/badge/Win32_API-161b22?style=for-the-badge&logo=data%3Aimage%2Fsvg%2Bxml%3Bbase64%2CPHN2ZyB4bWxucz0iaHR0cDovL3d3dy53My5vcmcvMjAwMC9zdmciIHZpZXdCb3g9IjAgMCAyNCAyNCIgZmlsbD0iIzM4QkRGOCI%2BPHBhdGggZD0iTTIgMy41TDExIDIuMlYxMUgyWk0xMi41IDJMMjIgLjdWMTFoLTkuNVpNMiAxMi41aDl2OC44TDIgMjBabTEwLjUgMEgyMnYxMC4zbC05LjUtMS4zWiIvPjwvc3ZnPg%3D%3D">
    <source media="(prefers-color-scheme: light)" srcset="https://img.shields.io/badge/Win32_API-eaeef2?style=for-the-badge&logo=data%3Aimage%2Fsvg%2Bxml%3Bbase64%2CPHN2ZyB4bWxucz0iaHR0cDovL3d3dy53My5vcmcvMjAwMC9zdmciIHZpZXdCb3g9IjAgMCAyNCAyNCIgZmlsbD0iIzAwNzhENCI%2BPHBhdGggZD0iTTIgMy41TDExIDIuMlYxMUgyWk0xMi41IDJMMjIgLjdWMTFoLTkuNVpNMiAxMi41aDl2OC44TDIgMjBabTEwLjUgMEgyMnYxMC4zbC05LjUtMS4zWiIvPjwvc3ZnPg%3D%3D">
    <img src="https://img.shields.io/badge/Win32_API-161b22?style=for-the-badge&logo=data%3Aimage%2Fsvg%2Bxml%3Bbase64%2CPHN2ZyB4bWxucz0iaHR0cDovL3d3dy53My5vcmcvMjAwMC9zdmciIHZpZXdCb3g9IjAgMCAyNCAyNCIgZmlsbD0iIzM4QkRGOCI%2BPHBhdGggZD0iTTIgMy41TDExIDIuMlYxMUgyWk0xMi41IDJMMjIgLjdWMTFoLTkuNVpNMiAxMi41aDl2OC44TDIgMjBabTEwLjUgMEgyMnYxMC4zbC05LjUtMS4zWiIvPjwvc3ZnPg%3D%3D" alt="Win32 API" />
  </picture>
  <picture>
    <source media="(prefers-color-scheme: dark)" srcset="https://img.shields.io/badge/Python-161b22?style=for-the-badge&logo=python&logoColor=FFD43B">
    <source media="(prefers-color-scheme: light)" srcset="https://img.shields.io/badge/Python-eaeef2?style=for-the-badge&logo=python&logoColor=3776AB">
    <img src="https://img.shields.io/badge/Python-161b22?style=for-the-badge&logo=python&logoColor=FFD43B" alt="Python" />
  </picture>
  <picture>
    <source media="(prefers-color-scheme: dark)" srcset="https://img.shields.io/badge/C%23_%2F_.NET-161b22?style=for-the-badge&logo=dotnet&logoColor=A78BFA">
    <source media="(prefers-color-scheme: light)" srcset="https://img.shields.io/badge/C%23_%2F_.NET-eaeef2?style=for-the-badge&logo=dotnet&logoColor=512BD4">
    <img src="https://img.shields.io/badge/C%23_%2F_.NET-161b22?style=for-the-badge&logo=dotnet&logoColor=A78BFA" alt="C# / .NET" />
  </picture>
</p>

<sub>WPF • Avalonia • Telemetry & Validation • JTAG / Tcl Automation</sub>

---

## Education

**Bachelor of Engineering, Computer Software Engineering** (2023 – present)<br>
Belarusian State University of Informatics and Radioelectronics, Minsk — Faculty of Computer Systems and Networks

**Languages:** • Belarusian • Russian • English
