# ATmega328P Microclimate Monitoring & Control System

An autonomous bare-metal embedded system built on the **ATmega328P (Arduino Uno)** microcontroller for real-time microclimate monitoring, sensor redundancy, and hysteresis-based thermal control.

## Key Features
* **Cooperative Multitasking:** Non-blocking task scheduling implemented via **Protothreads** and a 1 ms hardware timer interrupt (`TIMER0_COMPA`).
* **Multi-Protocol Communication:**
  * **I2C Bus:** Drives an LCD 1602 display (`0x27`), reads barometric pressure and temperature from BMP180 (`0x77`), and tracks real-time via DS1307/DS3231 RTC.
  * **1-Wire / Single-Wire:** Polls DS18B20 / DHT11 sensors as an automatic failover backup channel (`1D/2D` source switching).
  * **UART (9600 bps):** Bidirectional telemetry logging, live sensor diagnostics, and runtime command control.
* **FSM User Interface:** Multi-screen LCD menu managed by a Finite State Machine (telemetry, setpoint/author info, sensor connection status `FOUND / NOT FOUND`, and custom animations).
* **Hardware Control & Debouncing:** Software-debounced push-button input (short press to switch screens, long press to adjust temperature setpoint by `0.5 °C`) and hysteresis-based LED actuator control (`±0.5 °C`).
* **Modular Architecture:** Structured with clean Hardware Abstraction Layers (`hal_i2c`, `hal_uart`) and decoupled device drivers.

## Tech Stack
* **Microcontroller:** ATmega328P (16 MHz)
* **Language:** Bare-metal C (`avr-libc`, direct register manipulation)
* **Architecture:** Protothreads, Finite State Machine (FSM), HAL
* **Interfaces:** I2C (TWI), 1-Wire, UART
