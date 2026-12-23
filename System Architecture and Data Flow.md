# System Architecture and Data Flow

A waveform capture passes through four parts of the project: the analog frontend, firmware acquisition and trigger search, USB communication, and the desktop application.

```mermaid
flowchart LR
    A[Input signal] --> B[Analog frontend]
    B --> C[Acquisition module<br/>sampling and ring buffer]
    C --> D[Trigger search and capture]
    D --> E[USB CDC]
    E --> F[SamplingDevice parser]
    F --> G[OscilloscopeCore<br/>voltage, time, measurements]
    G --> H[MainWindow and plot]
    H -->|trigger and rate settings| G
    G -->|commands| F
    E --> I[USB RX stream and command parser]
    I --> J[Command dispatcher]
    J -->|sample rate| C
    J -->|trigger settings| D
```

## 1. Condition the input

The analog frontend scales and biases the incoming signal so the microcontroller can sample it. See [[Hardware and Analog Frontend]] for the signal path and range design.

## 2. Acquire and search samples

The acquisition module manages periodic conversions, DMA, rate changes, averaging, and ring-buffer access. Short DMA callbacks publish completed subbuffers and notify the main task, which searches recent samples for a trigger and selects a capture window. See [[Firmware Acquisition and Triggering]] for the buffering, task coordination, and trigger-search design.

## 3. Send a capture

Firmware packages each capture with its metadata and sends it through a serialized USB transmit path. Settings travel in the other direction: the CDC callback enqueues incoming bytes, and a dedicated task feeds them to a frame parser and command dispatcher. The parser assembles commands across byte chunks and validates complete frames before applying settings. See [[USB CDC Protocol]] for message fields and command handling.

## 4. Convert and display

The desktop application sees the connection as a serial port. It accumulates incoming bytes and parses complete capture messages, converts samples into voltage and time coordinates, calculates measurements, and updates the waveform plot. Trigger and sample-rate controls send commands back through the same link. See [[Qt Application and Measurements]] for the desktop workflow and measurement algorithms.

The design separates time-critical acquisition from higher-level work: DMA handles per-sample transfers, callbacks handle completed blocks, and tasks perform trigger search and communication. On the desktop, serial parsing, signal conversion, and plotting are also kept in separate components.
