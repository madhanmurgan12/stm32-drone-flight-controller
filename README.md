# STM32 Drone Flight Controller

A basic quadcopter flight controller built on an **STM32F103C8T6 (Blue Pill)** with an **MPU6050** IMU. The firmware is written in C (STM32CubeIDE / HAL) and uses a PID control loop to keep the drone stable in pitch and roll.

> 📄 **Note:** this repository currently contains the project documentation only. The firmware source code is not published here yet.

> ⚠️ **Safety first:** always test with the **propellers removed** until the motor outputs, arming and control directions are verified. Keep the drone restrained for first flights and be careful with LiPo batteries.

## Features

- Reads accelerometer and gyroscope data from the MPU6050 over I2C
- Estimates pitch and roll angles from the IMU data
- PID control loop to stabilize pitch and roll
- Mixes the PID corrections into the PWM duty cycles of four motors
- UART-based remote input to change pitch, roll and throttle reference values

## System Overview

```
 MPU6050 ──I2C──► STM32F103C8T6 ──PWM x4──► Motor driver / ESC ──► Motors
                       ▲
 UART (serial) ────────┘   pitch / roll / throttle references
```

## Hardware

| Component | Details |
|---|---|
| Microcontroller | STM32F103C8T6 (Blue Pill), ARM Cortex-M3, 72 MHz |
| IMU | MPU6050 (3-axis gyroscope + 3-axis accelerometer) |
| Motors | TODO: 4x motor type, e.g. brushed / brushless |
| Motor driver / ESC | TODO |
| Battery | TODO (cell count, capacity) |
| Frame | TODO (size, X or + configuration) |

## Pin Connections

Fill in the pins you actually used. The Blue Pill's default I2C1 pins are PB6 (SCL) and PB7 (SDA), and the default USART1 pins are PA9 (TX) and PA10 (RX), but check your own `.ioc` file.

| Function | Pin |
|---|---|
| MPU6050 SDA / SCL | TODO |
| Motor 1 PWM | TODO |
| Motor 2 PWM | TODO |
| Motor 3 PWM | TODO |
| Motor 4 PWM | TODO |
| UART TX / RX | TODO |

> The MPU6050 module and the Blue Pill both run their logic at 3.3 V. Share a common ground between the battery, the motor driver and the STM32.

## Why STM32F103C8T6?

I chose this microcontroller because it is cheap, easy to get, and enough for a basic stabilization loop.

- 72 MHz Cortex-M3 core, enough for a PID loop at a few hundred Hz
- Enough timer channels for 4 PWM motor outputs
- I2C for the MPU6050 and UART for remote input

**Limitations I am aware of**

- No hardware floating-point unit, so float math (PID, angle calculation) runs in software and costs CPU time
- Only 20 KB of RAM and a 72 MHz core, so heavy sensor fusion (for example a full Kalman filter or EKF) leaves little time headroom at a high loop rate. Lighter filters such as a complementary, Mahony or Madgwick filter are realistic
- Altitude hold needs an extra sensor (a barometer such as the BMP280), and GPS features need extra hardware and more code, so they are a bigger step on this chip

## How It Works

1. The MPU6050 provides raw accelerometer and gyroscope readings to the STM32 over I2C.
2. The firmware combines them into pitch and roll angle estimates.
3. The PID controller compares the measured angles with the reference values (setpoints).
4. The corrections are mixed with the throttle value into the PWM duty cycle of each of the four motors.
5. The pitch, roll and throttle reference values can be changed over UART.

## Tools Used

- Language: C
- IDE: STM32CubeIDE
- Programmer: STM32CubeProgrammer (with an ST-Link or a USB-to-serial adapter)
- Peripherals: PWM timers, I2C, UART

## Getting Started

Once the firmware source is added to this repository:

1. Clone this repository.
2. Open the project in STM32CubeIDE (**File → Import → Existing Projects into Workspace**).
3. Build the project and flash it to the Blue Pill using STM32CubeProgrammer.
4. Connect a serial terminal at **TODO baud rate** (for example 115200) to send reference values.

```bash
git clone https://github.com/madhanmurgan12/stm32-drone-flight-controller.git
```

## UART Commands

| Command | Action |
|---|---|
| TODO | Set pitch reference |
| TODO | Set roll reference |
| TODO | Set throttle reference |

## PID Tuning

Final values: Kp = TODO, Ki = TODO, Kd = TODO

TODO: one or two lines on how you tuned them and what problem you solved, for example noise, oscillation or drift.

## Results

TODO: photos or a short video link here, and a line on how stable the drone got.

## Known Limitations

- Stabilizes pitch and roll only, so there is no altitude hold or position hold
- Software floating point limits the loop rate and the filtering that is possible
- TODO: add anything else you noticed while testing (yaw behavior, battery sag, motor mismatch)

## Future Improvements

- Port to an STM32F4 (for example F411 Black Pill or F405) with a hardware FPU for faster filtering and control
- Improve the sensor filtering (complementary, Mahony/Madgwick or Kalman filter)
- Add altitude hold with a barometer
- Add yaw control using the gyroscope
- Add arming and failsafe logic (motor cut-off if UART input is lost)
- Add a wireless remote (for example Bluetooth, NRF24L01 or an RC receiver)

## Author

Madhan V Murgan, B.Tech Electronics and Communication Engineering (Advanced Communication Technology), NMAM Institute of Technology, Nitte.
