# STM32 Oscilloscope

A USB oscilloscope built around an STM32F411, an analog input frontend, and a Qt desktop application. The firmware acquires the incoming signal and selects captures; the desktop application displays the waveform and calculates measurements.

![Qt application showing a captured LC-circuit oscillation and its controls.](imgs/ui_screen.png)

*Desktop application interface showing a captured oscillation in an LC circuit.*

## How the system works

The analog frontend adapts the input signal for the microcontroller. Firmware samples the conditioned signal, searches for a trigger, and sends a capture to the computer over USB. The Qt application turns the received samples into a voltage-versus-time plot.

![Signal path from the input and analog frontend through firmware and USB to the Qt waveform display.](imgs/pipeline.png)

The project combines an analog input circuit, embedded firmware, a USB communication protocol, and a desktop application. Each part has a focused page below.

The firmware and desktop application are maintained in separate repositories: [`stm32scope`](https://github.com/rzynevych/stm32scope) contains the firmware, and [`stm32scopeUI`](https://github.com/rzynevych/stm32scopeUI) contains the Qt application. This project tracks both as Git submodules.

## Explore the project

- [[System Architecture and Data Flow]] — follow a capture through the complete system.
- [[Hardware and Analog Frontend]] — see how the input circuit conditions the signal.
- [[Firmware Acquisition and Triggering]] — understand continuous acquisition, buffering, and trigger search.
- [[USB CDC Protocol]] — see how captures and settings move between firmware and desktop.
- [[Qt Application and Measurements]] — follow sample conversion, measurements, and plotting.
- [[Measurements and Validation]] — review documented functional checks and performance estimates.
