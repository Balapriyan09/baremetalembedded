# STM32 ARES Wireless RC Transmitter

An STM32F411-based programmable RC transmitter using an nRF24L01+ radio link, FreeRTOS, analog control inputs, a keypad, rotary encoder, SH1106 OLED interface, persistent settings, and receiver-side link-loss handling.

> **Repository status:** This commit adds the project landing page and portfolio index. The firmware source tree, detailed docs, test files, and hardware images from the source archive have not yet been uploaded to GitHub.
>
> **Validation status:** The supplied release includes extensive host-side tests and documentation, but it is not a verified target release. The validation report states that an ARM target build and final hardware run were not completed for this archive. Review docs/VALIDATION_REPORT.md before using or modifying the firmware.

## Hardware and firmware

- **MCU:** STM32F411CEUx
- **Radio:** nRF24L01+
- **Display:** SH1106 OLED over I²C
- **Inputs:** ADC-based analog controls, 4×3 matrix keypad, rotary encoder, and two push buttons
- **Firmware:** Embedded C, STM32 HAL, CMSIS-RTOS v2 / FreeRTOS
- **Receiver companion:** ESP32 + nRF24L01+ sketch (not BLE HID or ESP-NOW)

## Main firmware subsystems

- ADC/DMA-based input acquisition and control processing
- Periodic radio transmission and custom RC protocol (Protocol V2)
- nRF24L01+ driver with IRQ completion and polling fallback
- Keypad scanning, encoder decoding, and button actions
- SH1106 display driver and menu-based UI
- Flash-backed model/settings storage
- Watchdog supervision, diagnostics, and receiver link-loss/failsafe logic

## Repository layout

~~~text
Inc/             Application headers and configuration
Src/             STM32 application source files
board/           Board pin map and keypad mapping
nrf24/           nRF24L01+ driver
sh1106/          SH1106 OLED driver
receiver/        ESP32 nRF24 receiver companion
tests/           Host-side tests and timing analysis
tools/           Pin, CubeMX and source consistency checks
docs/            Setup, pin mapping, RTOS, UI and validation notes
~~~

## Getting started

1. Open STM32_Transmitter.ioc in STM32CubeMX and review the configuration against your actual board.
2. Integrate the application files with the matching STM32CubeIDE project, STM32F4 HAL, CMSIS and FreeRTOS packages. The supplied archive does not include all vendor startup/HAL/FreeRTOS project dependencies.
3. Review board/board_pins.h and docs/PIN_ASSIGNMENT.md before wiring.
4. Run the host-side checks using sh tests/run_all.sh on a machine with GCC and Python 3.
5. Complete a target build and bench validation before connecting the transmitter to any vehicle or actuator system.

## Important limitations

- The supplied main.c is documented as a reconstruction.
- The .ioc file was edited as text and was not validated by opening it in CubeMX.
- Host tests do not validate ADC/DMA timing, radio behaviour, I²C electrical recovery, flash timing, watchdog timing, or RF interoperability on the physical target.
- The receiver must use the matching Protocol V2 frame format for AUX2 and the additional switch bits.
- The receiver's arming interlock is optional and disabled by default.

The source archive contains the detailed validation report, RTOS architecture notes, pin mapping guide, and user guide; these files still need to be committed alongside the firmware source.

## Scope

This directory is for the nRF24L01+ RC transmitter and its matching RF receiver only. It does not include the separate BLE HID or ESP-NOW HID transmitter variants.
