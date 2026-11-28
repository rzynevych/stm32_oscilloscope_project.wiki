# STM32 Oscilloscope

A DIY digital oscilloscope based on the STM32F411 microcontroller, featuring ADC-based data acquisition, real-time signal processing, and a Qt desktop application for waveform visualization.

## Overview

The project consists of two main components:

- **Firmware** — responsible for signal acquisition, data processing, triggering, and communication with the PC.
- **Desktop application** — receives measurement data from the device and displays waveforms in real time.

The oscilloscope uses the STM32F411's ADC and DMA to acquire samples, while a Qt-based application provides the graphical interface for waveform visualization.

## Documentation

- [[System Overview](https://github.com/rzynevych/stm32_oscilloscope_project/wiki/System-Overview)](System-Overview)
- [[Hardware](https://github.com/rzynevych/stm32_oscilloscope_project/wiki/Hardware)](Hardware)
- [[Analog Frontend](https://github.com/rzynevych/stm32_oscilloscope_project/wiki/Analog-Frontend)](Analog-Frontend)
- [[ADC and Sampling](https://github.com/rzynevych/stm32_oscilloscope_project/wiki/ADC-and-Sampling)](ADC-and-Sampling)
- [[DMA](https://github.com/rzynevych/stm32_oscilloscope_project/wiki/DMA)](DMA)
- [[Buffer Management](https://github.com/rzynevych/stm32_oscilloscope_project/wiki/Buffer-Management)](Buffer-Management)
- [[Trigger System](https://github.com/rzynevych/stm32_oscilloscope_project/wiki/Trigger-System)](Trigger-System)
- [[Firmware Architecture](https://github.com/rzynevych/stm32_oscilloscope_project/wiki/Firmware-Architecture)](Firmware-Architecture)
- [[USB Communication](https://github.com/rzynevych/stm32_oscilloscope_project/wiki/USB-Communication)](USB-Communication)
- [[Data Protocol](https://github.com/rzynevych/stm32_oscilloscope_project/wiki/Data-Protocol)](Data-Protocol)
- [[Qt Application](https://github.com/rzynevych/stm32_oscilloscope_project/wiki/Qt-Application)](Qt-Application)
- [[Data Visualization](https://github.com/rzynevych/stm32_oscilloscope_project/wiki/Data-Visualization)](Data-Visualization)
- [[Performance](https://github.com/rzynevych/stm32_oscilloscope_project/wiki/Performance)](Performance)
- [[Limitations and Future Work](https://github.com/rzynevych/stm32_oscilloscope_project/wiki/Limitations-and-Future-Work)](Limitations-and-Future-Work)

*Documentation is currently under development.*