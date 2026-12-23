# Qt Application and Measurements

The Qt application turns each incoming capture into a voltage-versus-time plot and a set of measurements. It separates serial communication, sample conversion, and display controls so the capture can be parsed and analyzed before the plot is updated.

```mermaid
flowchart LR
    A[USB CDC serial port] <--> B[SamplingDevice<br/>parse and send frames]
    B --> C[OscilloscopeCore<br/>convert and measure]
    C --> D[MainWindow<br/>controls and readouts]
    D --> E[QCustomPlot<br/>waveform]
    D -->|trigger and rate settings| C
    C -->|commands| B
```

## Receive a capture

`SamplingDevice` opens the device's virtual serial port with Qt SerialPort. It accumulates incoming bytes and parses complete messages, allowing a capture to span reads or several messages to arrive together. For a data message, the parser checks the framing and payload length, reads the sample array, and emits it to `OscilloscopeCore`.

The incoming sample values are stored as signed 16-bit integers by the desktop application. The ADC values produced by the firmware are nonnegative, so they remain positive in that representation. Message fields and byte order are described in [[USB CDC Protocol]].

## Convert samples to plot coordinates

`OscilloscopeCore` maps each ADC value to voltage using the application's default 1X scale, approximately −4 V to +4 V. The resulting voltage values are used both for plotting and for calculating measurements.

The x coordinate of each sample is calculated from the reported sample period. The capture is centered around time zero, placing samples before the trigger at negative times and samples after it at positive times. `MainWindow` chooses an initial time-per-division setting that fits the capture across the plot, then lets the user zoom or shift the view.

## Measurements

Measurements are recalculated for each capture:

- **Peak-to-peak voltage (Vpp):** the maximum plotted sample value minus the minimum.
- **Average voltage:** the arithmetic mean of all plotted sample values.
- **Frequency:** an estimate based on repeated rising crossings within the capture.

For frequency, the application finds the capture's minimum and maximum, places a pair of hysteresis thresholds around their midpoint, and looks for rising crossings between those thresholds. It averages the sample spacing between successive crossings and combines that period with the sample interval to estimate frequency. The hysteresis avoids counting small fluctuations near the midpoint as separate cycles.

The frequency readout shows zero unless the capture passes the minimum amplitude threshold and contains enough rising crossings to estimate a period. It is a software estimate from the current capture.

## Controls and display

`MainWindow` connects the controls to `OscilloscopeCore` and displays the resulting data. When a serial connection opens, it sends the selected sampling rate and trigger settings so firmware starts with the application's current controls. The user can also change trigger mode and edge, adjust the trigger level, and request a different sampling rate; protocol details are on [[USB CDC Protocol]].

The application refreshes the available serial ports while preserving the current selection. If the device is removed, it reports the serial error and connection loss in the status bar. Plot controls adjust voltage-per-division and time-per-division, shift the view horizontally or vertically, and pause or resume updates. Pausing freezes the plot and readouts while firmware acquisition and desktop sample processing continue.

![Qt application screenshot showing the interface.](imgs/ui_screen.png)

## Source files

| File | Role |
|---|---|
| `stm32scopeUI/SamplingDevice.cpp` | Serial connection, incoming message parsing, and outgoing settings. |
| `stm32scopeUI/OscilloscopeCore.cpp` | Sample-to-voltage/time conversion and per-capture measurements. |
| `stm32scopeUI/MainWindow.cpp` | Controls, plot configuration, measurement readouts, and updates. |
