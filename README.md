# 🔌 STM32 FreeRTOS SPI Communication

## 📌 Project Overview

This project demonstrates **SPI communication using STM32F446RE with FreeRTOS**.

The SPI peripheral is configured in **Master mode**, and an RTOS task periodically transmits data through SPI. The project helps in understanding how **SPI communication can be integrated with FreeRTOS tasks** in an embedded system.

The main objective of this practical is to understand the relationship between:

- STM32 Microcontroller
- SPI Communication
- FreeRTOS Task
- HAL SPI Driver
- Periodic Data Transmission

---

## 🎯 Objective

The objective of this project is to:

- Configure **SPI2 as Master**
- Understand basic SPI communication
- Create an SPI task using **FreeRTOS**
- Transmit data periodically using SPI
- Use `HAL_SPI_Transmit()` for SPI communication
- Use `osDelay()` to control the transmission period
- Understand how peripherals can be operated from an RTOS task

---

## 🛠️ Hardware Used

- STM32F446RE Development Board
- USB / ST-LINK Programmer
- SPI-compatible device or another SPI master/slave device for observing communication
- Jumper wires

---

## 💻 Software & Tools

- STM32CubeIDE
- STM32CubeMX
- FreeRTOS / CMSIS-RTOS2
- STM32 HAL Library
- ST-LINK
- PuTTY / Serial Terminal (for UART debugging)

---

## 🧠 Concepts Covered

### STM32

- GPIO
- SPI
- UART
- System Clock
- HAL Drivers

### SPI

- Master Mode
- Full Duplex
- 8-bit Data
- MSB First
- Clock Polarity (CPOL)
- Clock Phase (CPHA)
- Software NSS
- SPI Clock Prescaler

### FreeRTOS

- Task creation
- Task scheduling
- Task priority
- `osDelay()`
- Periodic task execution
- Peripheral handling inside an RTOS task

---

# 🔷 System Block Diagram

```text
                    ┌─────────────────────────┐
                    │      STM32F446RE        │
                    │                         │
                    │       ARM Cortex-M4     │
                    │                         │
                    └───────────┬─────────────┘
                                │
                         FreeRTOS Scheduler
                                │
                                ▼
                    ┌─────────────────────────┐
                    │       SPI_Task          │
                    │                         │
                    │  1. Prepare Data        │
                    │  2. Transmit Data       │
                    │  3. Delay 1 second      │
                    │  4. Repeat              │
                    └───────────┬─────────────┘
                                │
                                ▼
                    ┌─────────────────────────┐
                    │          SPI2           │
                    │     Master Interface    │
                    └───────────┬─────────────┘
                                │
                 ┌──────────────┼──────────────┐
                 │              │              │
                SCK            MOSI           MISO
                 │              │              │
                 ▼              ▼              ▼
             SPI Clock       Data Out       Data In
                                │
                                ▼
                    ┌─────────────────────────┐
                    │     SPI Slave Device   │
                    │   / Logic Analyzer     │
                    └─────────────────────────┘
