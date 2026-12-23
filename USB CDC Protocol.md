# USB CDC Protocol

The firmware and Qt application exchange waveform captures and setting commands over USB CDC. CDC exposes the USB connection as a serial port; this project adds a small binary message format so the desktop can distinguish captures from setting responses.

## Data messages

Each waveform capture uses this layout:

```text
[AA BB] [type] [sequence] [data length] [debug field] [samples] [CC DD]
```

| Field | Size | Meaning |
|---|---:|---|
| Header | 2 bytes | Fixed marker `AA BB`. |
| Message type | 1 byte | `0` identifies a sample capture. |
| Sequence | 1 byte | Increments for each capture and wraps naturally. |
| Data length | 2 bytes | Number of sample-payload bytes. The current capture contains 1,000 16-bit samples. |
| Debug field | 4 bytes | Reserved for diagnostics; currently carries the accumulated trigger-search time. |
| Samples | 2,000 bytes | The 1,000 ADC samples, each transferred as a 16-bit value. |
| Footer | 2 bytes | Fixed marker `CC DD`. |

The desktop waits for a complete header, metadata, payload, and footer before emitting a capture. It buffers serial input, so a message can arrive across multiple reads or share a read with another message. The sequence value is present in the format, though the current parser does not use it to detect gaps.

## Host commands

Commands use a length-prefixed format with a CRC-8:

```text
[AA BB] [length] [command and arguments] [CRC-8]
```

The length counts the command byte and its arguments. CRC-8 is calculated over those same command and argument bytes; the header, length, and CRC byte are excluded. Both sides use an initial value of `0x00` and polynomial `0x07`.

| Command ID | Command | Arguments |
|---:|---|---|
| `0` | Set trigger | Mode and direction in one byte, followed by a signed 16-bit trigger level. The low four bits hold the mode; bit 7 selects falling edge when set and rising edge when clear. |
| `1` | Set sample rate | One-byte rate selection: `0` = 2 MSa/s, `1` = 1 MSa/s, `2` = 100 kSa/s, `3` = 10 kSa/s. |
| `2` | Disconnect | No arguments. |

The trigger level is sent as a signed 16-bit value in millivolts on the desktop's nominal 1X voltage scale. Firmware applies the trigger level on that 1X scale; input range selection remains part of the analog circuit.

The firmware treats CDC input as a byte stream. Its receive callback puts bytes into a FreeRTOS stream buffer, and a receive task feeds byte chunks to a state-machine parser. The parser assembles frames across chunks, processes consecutive frames, and dispatches each command after validating its length and CRC. On stream-buffer overflow, the transport counts dropped bytes and resets parser state so it can synchronize on a later frame.

## Setting responses

Firmware acknowledges trigger and sample-rate settings with fixed-size responses:

```text
Trigger:     [AA BB] [type=1] [mode] [trigger level: signed 16-bit]
Sample rate: [AA BB] [type=2] [sampling period: unsigned 32-bit nanoseconds]
```

These setting responses have no footer or CRC. The trigger response returns the mode and level but does not include the edge direction. A disconnect command has no response.

## Byte order and implementation

Multibyte values are copied directly between message buffers and native integer variables. The protocol therefore assumes the little-endian byte order of the STM32 and desktop platforms.

The wire definitions are in `stm32scope/App/oscilloscope_protocol.h`. USB byte transport is in `stm32scope/App/oscilloscope_usb.c`, command framing and CRC checks are in `stm32scope/App/oscilloscope_command_parser.c`, and valid commands are dispatched in `stm32scope/App/oscolloscope.c`. The desktop mirrors the message definitions in `stm32scopeUI/SamplingDeviceProtocol.h` and parses and writes messages in `stm32scopeUI/SamplingDevice.cpp`. Keep field sizes, IDs, and CRC behavior synchronized if the protocol changes.
