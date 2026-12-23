# Firmware Acquisition and Triggering

The firmware converts a continuous stream of ADC readings into a stable waveform capture. Its main design challenge is to keep sampling continuously while giving trigger search enough time to inspect recent samples before they are overwritten.

For the complete device path, see [[System Architecture and Data Flow]]. For the data sent to the desktop application, see [[USB CDC Protocol]].

## Continuous acquisition with DMA

A hardware timer starts conversions at regular intervals. After each conversion, DMA copies the ADC result from its data register into a RAM buffer. The CPU does not need to handle every sample individually, keeping the sampling interval regular and leaving processor time for search and communication tasks.

![Timer-triggered ADC conversion followed by DMA copying each result from the ADC data register into a RAM buffer.](imgs/adc-dma.png)

The DMA buffer is divided into two halves. When one half fills, an interrupt callback copies its completed samples into the ring buffer and returns. Keeping this callback short leaves trigger analysis to task context, where it cannot hold up other interrupt work.

At slower acquisition rates, firmware averages groups of consecutive ADC readings before placing them in the ring buffer. This reduces the effective sample rate while smoothing short-term variation. The timer interval and averaging group together determine the rate and spacing of the samples used for display.

When the desktop selects a different rate, the acquisition module stops the timer, updates its interval and averaging factor, and resets the ring-buffer position. Firmware also resets trigger-search state before resuming sampling, then returns the resulting sample period to the desktop.

## Producer and consumer handoff

The DMA buffer is continuously reused, so callbacks copy each completed half into the next subbuffer of a larger ring buffer. The ring buffer has four subbuffers of the same size as the DMA halves. Its write position advances around the ring, allowing `main_task` to inspect recent data while acquisition continues; new samples eventually replace the oldest ones.

The illustration shows the ring just after subbuffer 3 was written: subbuffer 0 is next for writing, while `main_task` is reading subbuffer 2. These positions leave at least one subbuffer between the read and next-write positions in either direction around the ring. At 2 MSa/s, a 500-sample subbuffer takes 250 µs to acquire; the measured search time at 72 MHz HCLK is about 100 µs. This lets the task maintain the safety margin while acquisition advances by at most one subbuffer during a search. If the task falls behind, it skips to the latest completed subbuffer and resets trigger arming. See [[Measurements and Validation]] for the timing measurement.

![Ring buffer just after subbuffer 3 was written, with subbuffer 0 next for writing and subbuffer 2 selected for reading.](imgs/ring_buffer.png)

## FreeRTOS tasks and synchronization

The firmware uses separate tasks for acquisition and command exchange, with a short startup task for USB initialization.

| Task | Work |
|---|---|
| `defaultTask` | Initializes the USB device, then exits. |
| `main_task` | Starts acquisition, waits for completed ring subbuffers, searches for triggers, builds captures, and sends data messages. It runs above the command-receive task in priority. |
| `usb_rx_task` | Receives command bytes, assembles and validates frames, dispatches valid commands, and sends setting responses. |

```mermaid
flowchart LR
    DMA[DMA callbacks] -->|task notification| Main[main_task]
    RX[USB CDC receive callback] -->|received bytes| Stream[FreeRTOS RX stream buffer]
    Stream --> Input[usb_rx_task]
    Input --> Parser[State-machine command parser]
    Parser --> Dispatch[Command dispatcher]
    Main -->|capture| TX[USB TX transport<br/>binary semaphore]
    Dispatch -->|setting response| TX
    TX --> USB[USB CDC]
    USB -->|transmit-complete callback| TX
    Startup[defaultTask] -->|initialize| USB
```

DMA and USB receive callbacks run in interrupt context and hand work to tasks. DMA callbacks copy completed samples into the ring buffer, then notify `main_task` when a searchable subbuffer is ready. The task waits on that notification, so trigger search runs in task context while acquisition continues.

The parser assembles command frames across receive chunks and can dispatch multiple complete frames from one chunk after checking each frame's length and CRC. The receive callback places bytes in a FreeRTOS stream buffer; `usb_rx_task` drains the stream and feeds those chunks to the parser.

If the receive stream buffer fills, the transport counts the dropped bytes and resets parser state before processing more data. The parser can then synchronize on a later command header.

Critical sections keep trigger settings and acquisition state coherent while tasks and callbacks share them. The acquisition module also protects ring-buffer indices when selecting the next completed subbuffer.

Both application tasks send through one USB transport. A binary semaphore grants one task access to the shared transmit buffer and is released by the USB transmit-complete callback, allowing the buffer to be reused after transmission finishes.

## Trigger detection

The acquisition task scans eligible samples in order. A trigger level by itself is not enough to identify a reliable crossing: small fluctuations near that level could otherwise create repeated detections. Hysteresis adds a lower threshold for arming and an upper threshold for detecting a crossing.

For a rising-edge trigger, the search first waits for a sample below the lower threshold. It then reports a trigger when a later sample rises above the upper threshold. For a falling-edge trigger, firmware reverses the comparison direction internally and applies the same search logic. After a crossing, the search disarms until the signal returns past the arming threshold.

The trigger mode controls what happens when a crossing is not available or after a capture:

- **Auto** sends a capture after a timeout even if no crossing has been found, so the display continues to update.
- **Normal** waits for a qualifying crossing.
- **Single** sends one capture, then pauses until new trigger settings rearm acquisition.

The firmware also limits how frequently it sends captures. This prevents a fast or noisy signal from making the acquisition task spend all its time transmitting.

![Illustration: Rising and falling waveforms with hysteresis thresholds, the arming condition, and the detected crossing marked.](imgs/trigger_search.png)

## Selecting and sending a capture

When a crossing is found, firmware copies a fixed-size window of samples around it. Placing the crossing near the middle leaves signal history before the trigger and signal behavior after it. If the window crosses the physical end of the ring buffer, firmware copies from the end and continues at the beginning, preserving sample order.

The selected samples and capture metadata are assembled into a data message for USB transmission. A transmit-completion signal coordinates reuse of the outgoing buffer, so one message is not overwritten while the USB device is still sending it.

## Implementation reference

| Module | Role |
|---|---|
| `stm32scope/App/oscilloscope_acquisition.c` | Timer-rate setup, averaging, DMA callbacks, ring-buffer selection, and wraparound capture copies. |
| `stm32scope/App/oscolloscope.c` | Main task, trigger search, command dispatch, and capture construction. |
| `stm32scope/App/oscilloscope_command_parser.c` | Incremental command-frame parsing, length checks, and CRC validation. |
| `stm32scope/App/oscilloscope_usb.c` | RX stream buffer and task, overflow recovery, and serialized USB transmission. |
| `stm32scope/USB_DEVICE/App/usbd_cdc_if.c` | USB CDC callbacks that hand received bytes and transmit completion to the transport. |
| `stm32scope/App/oscilloscope_protocol.h` | Shared buffer dimensions, protocol fields, and acquisition/trigger definitions. |
| `stm32scope/Core/Src/adc.c`, `tim.c`, `dma.c` | ADC, sampling-timer, and DMA peripheral setup. |
