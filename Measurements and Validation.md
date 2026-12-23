# Measurements and Validation

The project has been checked with a known-frequency input, a UART-generated square wave, and a single-trigger LC capture. Trigger-search performance was also estimated from the time the firmware spends searching acquired samples.

## 2 MSa/s waveform check

With the 2 MSa/s setting selected, a signal with a known frequency was applied and its displayed waveform was checked against the expected representation. This confirms the sampling-rate setting in the tested setup. The recorded notes do not include the signal's exact frequency or a numerical accuracy result.

## Trigger-search throughput measurement

The firmware accumulates search time across ring-buffer scans. For a one-minute observation, compare the increase in accumulated search time with elapsed wall time:

```text
search fraction = accumulated search time / elapsed time
continuous-search rate estimate = acquisition sample rate / search fraction
```

The continuous-search estimate assumes that the search task stays busy whenever data is ready and processes the samples represented by the incoming acquisition stream. It is separate from the waveform-based sampling-rate check.

At a **72 MHz HCLK**, the one-minute measurement accumulated **24 seconds** of trigger-search time. The search fraction is therefore `24 / 60 = 0.4`. At a **2 MSa/s** acquisition rate, the estimated continuous-search throughput is `2 / 0.4 = 5 MSa/s`. Each ring subbuffer contains 500 samples, so this corresponds to about **100 µs per subbuffer**, compared with **250 µs** to acquire one at 2 MSa/s. This measured timing supports the ring-buffer margin described in [[Firmware Acquisition and Triggering]].

A separate direct timing check measured the search of one 500-sample subbuffer. The maximum observed time was about **102 µs**. This is below the **250 µs** subbuffer acquisition interval at 2 MSa/s, and no ring-buffer subbuffers were skipped during the check.

## Functional checks and capture demonstrations

| Check | Setup and observed result |
|---|---|
| Square-wave response | A UART TX output at 115200 baud was used as a square-wave source. The displayed signal had sharp corners and flat levels, indicating that the attenuator compensation and ADC-driver op-amp preserved the waveform without visible distortion in this test. |
| Single-trigger capture | An LC circuit with a resonant frequency of about 150 kHz. In single mode, the oscilloscope captures and displays the LC waveform; zooming in reveals its stepped sample shape. |
| Live waveform display | A phone audio output is shown as a live waveform in the Qt application, exercising the input-to-display path. |

The known-frequency check is recorded qualitatively; its exact frequency and a numerical accuracy result are not available in the project notes.

See [[Firmware Acquisition and Triggering]] for acquisition and trigger behavior, and [[Qt Application and Measurements]] for desktop calculations.
