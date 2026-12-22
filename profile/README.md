<p align="center">
  <a href="https://systemfromscratch.com/"><img src="logo.svg" alt="SystemFromScratch® logo" width="380"/></a>
</p>

<h1 align="center">Embedded firmware for product teams</h1>

<p align="center">
  SystemFromScratch® is the company of <a href="https://github.com/AntonVynohradov">Anton Vynohradov</a>, a senior embedded software engineer.<br/>
  He joins product teams on B2B contracts and builds open-source embedded components.
</p>

<p align="center">
  <a href="https://systemfromscratch.com/#contact"><img src="https://img.shields.io/badge/Let's_talk-Request_a_call-1d5fbf?style=for-the-badge" alt="Request a call"/></a>
  <a href="https://systemfromscratch.com/"><img src="https://img.shields.io/badge/Website-050b16?style=for-the-badge&logo=googlechrome&logoColor=2f8cff" alt="Website"/></a>
  <a href="https://systemfromscratch.com/projects.html"><img src="https://img.shields.io/badge/Projects-1b3358?style=for-the-badge" alt="Projects"/></a>
  <a href="https://systemfromscratch.com/articles.html"><img src="https://img.shields.io/badge/Articles-1b3358?style=for-the-badge" alt="Articles"/></a>
</p>

---

## Client work

Firmware for ARM Cortex-M and 8-bit MCUs · RTOS · bootloaders and OTA updates · drivers and protocols · board bring-up · MISRA C:2012, tests and CI.

Full-time B2B or a defined project. On-site in Wrocław, Poland, or remote across the EU with agreed office visits. [See how it works](https://systemfromscratch.com/#process)

## SmartManipulator-X: a robot arm in three projects

From motor current to motion planning, built in the open in this organization.

| Project | What it does | Status |
| --- | --- | --- |
| [**Doppelstep**](https://github.com/SystemFromScratch/sfs-doppelstep) | Zephyr firmware that makes an STM32 board and a low-cost stepper answer like a DYNAMIXEL smart servo. | Turns a real motor on the bench |
| [**Robot PC**](https://github.com/SystemFromScratch/sfs-smartmanipulator-x-robot) | The unchanged ROBOTIS software on ROS 2, in Docker, built for a Raspberry Pi CM4. | Runs in simulation |
| [**Operator PC**](https://github.com/SystemFromScratch/sfs-smartmanipulator-x-operator) | Motion planning in MoveIt 2 and RViz2. | Runs in simulation |

Next: the drives on the real arm. [Read the case study](https://systemfromscratch.com/robot.html) · [Learn robotics with the kit](https://systemfromscratch.com/learn.html)

## Zephyr RTOS contributor

Anton added support for the Microchip SmartFusion2 SoC (Cortex-M3) to the main branch of Zephyr: the SoC, its clock driver and two boards, released in **Zephyr 4.5**. He is listed there as a collaborator for the platform. [SoC commit](https://github.com/zephyrproject-rtos/zephyr/commit/b13525f01bff2f194ef945aed2e13a9d9de2a501) · [Board documentation](https://docs.zephyrproject.org/latest/boards/microchip/m2s010_mkr_kit/doc/index.html)

## Open-source libraries

Each library ships with its MISRA report, test coverage and a PDF manual:
**0 MISRA C:2012 violations (Cppcheck)** · **100 % line and branch coverage** · **C11, no heap, no RTOS required**.

| Library | What it does |
| --- | --- |
| [**ISOTP-C**](https://antonvynohradov.github.io/isotp-c/) | Long messages over CAN (ISO 15765-2) for vehicle diagnostics and firmware updates. Started as a fork of [isotp-c](https://github.com/SimonCahill/isotp-c) by Li Shen and Simon Cahill, rewritten in version 2. |
| [**Baton-C**](https://antonvynohradov.github.io/Baton-C/) | Several microcontrollers on one UART or RS-485 line, with every loss reported. |
| [**Stepper-C**](https://antonvynohradov.github.io/Stepper-C/) | Closed-loop current control for stepper motors. It turns the real motor in Doppelstep. |
| [**DXL2-C**](https://antonvynohradov.github.io/DXL2-C/) | DYNAMIXEL Protocol 2.0 in portable C. |
| [**X430 emulator**](https://antonvynohradov.github.io/DYNAMIXEL-X430-Control-Table-Emulator/) | Makes any motor answer as a DYNAMIXEL X430 servo. |

## Let's talk

It starts with a 30-minute call about your product, your team and the gap you need to fill.

📩 **[Request a call](https://systemfromscratch.com/#contact)** · **[contact@systemfromscratch.com](mailto:contact@systemfromscratch.com?subject=Call%20request)** · **[LinkedIn](https://www.linkedin.com/in/vynohradov)**

<sub>SystemFromScratch® is a registered trademark. DYNAMIXEL and ROBOTIS are trademarks of ROBOTIS Co., Ltd.; these projects are not affiliated with or endorsed by ROBOTIS.</sub>
