# Hi, I'm Saïd Zerrouki

I am a **Master's student in Embedded Software** (Master 2 Logiciels pour les Systèmes Embarqués, Université de Bretagne Occidentale, Brest, France).

**I am looking for a 4 to 6 month end-of-studies internship in embedded software / firmware, starting in March 2027.**

Email: said.zerrouki.pro333@gmail.com

Based in Brest, France, and open to moving anywhere in France.

## What I work with

- **Language:** C
- **Microcontrollers:** STM32 (STM32F103, STM32F407), ESP32
- **Low level:** register-level drivers (bare-metal), STM32 HAL
- **Peripherals:** GPIO, timers (PWM, input capture), UART, SPI, I2C
- **Real-time:** FreeRTOS, real-time scheduling (RM, EDF)
- **Communication:** MAVLink, Wi-Fi and UDP sockets on the ESP32
- **Debug on target:** ST-Link, GDB
- **Tools:** STM32CubeIDE, CubeMX, ESP-IDF, Git, Docker

## Projects

**[Air Quality Monitor](https://github.com/Saidus-G0F4/air-quality-monitor)** (in progress)
ESP32 + SCD41 sensor over I2C. Firmware in C with ESP-IDF and FreeRTOS. The data goes to a Go server, InfluxDB and Grafana.

**[Bare-metal stopwatch on STM32F407](https://github.com/Saidus-G0F4/stm32f407-bare-metal-stopwatch)**
GPIO driver written directly on the registers, without the HAL. Four 7-segment displays with multiplexing. Version 2 runs on the SysTick interrupt.

**[Autonomous rover](https://github.com/Saidus-G0F4/stm32-autonomous-rover)** (final-year project, team of two), [watch the video](https://youtu.be/UHLZPz7deHc)
STM32F103 + FreeRTOS (6 tasks, queues, mutexes). Ultrasonic sensors with timer input capture, IMU and compass over I2C, motors with PWM, A* path planning on a grid. An ESP32 bridge sends MAVLink over Wi-Fi (UDP) so two rovers share their positions and obstacles.

## Right now

- Writing the ESP32 firmware of the air quality monitor
- Starting to learn C++ and Rust (**using books!**)
- Learning unit testing in C and CI with GitHub Actions
