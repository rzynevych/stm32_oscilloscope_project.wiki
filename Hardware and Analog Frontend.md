# Hardware and Analog Frontend

The analog frontend scales and biases an incoming signal so it fits the STM32F411 ADC input range. Below is a simplified schematic of the input conditioning circuit.

![Simplified frontend schematic showing one attenuator, the virtual-ground reference, input protection, and ADC driver](imgs/stm32scope_schematic.png)

## Signal path

The input passes through three stages:

1. **Attenuator:** reduces the signal amplitude and biases it around a virtual ground near half the ADC supply. Two 10 kΩ resistors and a 1 µF capacitor generate this reference at approximately 1.65 V, allowing the ADC to represent a bipolar input within its 0–3.3 V range. Two 10 pF capacitors provide frequency compensation in the attenuator.
2. **Input protection:** 1N4148 diodes clamp the conditioned signal toward 3.3 V and ground.
3. **ADC driver:** an operational amplifier (MCP6022) is configured as a voltage follower, providing a low-impedance source to the ADC. A 100 pF capacitor at the ADC input acts as a charge reservoir for the ADC's sampling process. A 1 kΩ series resistor limits the capacitive load seen by the op-amp.

## Input attenuation

The attenuator shown in the simplified schematic reduces the input by 1/2.5. The desktop maps the ADC's 0–3.3 V range to approximately −4 V to +4 V for this 1X input range. In the built device, I added an extra 1/10 input attenuation option for convenience. Combined with the illustrated attenuator, it gives 1/25 total attenuation and an approximate ±40 V input range.

## MCU characteristics and configuration

The board uses an STM32F411CEU6. Its Cortex-M4 core supports up to 100 MHz; this firmware configures it to run at 72 MHz.

The ADC supports up to 2.4 MSa/s at 12-bit resolution. The firmware uses 12-bit mode and configures sampling rates up to 2 MSa/s.

The clock tree derives a 72 MHz core clock, 36 MHz ADC clock, and 48 MHz USB clock from the board's 25 MHz crystal. See ST's [STM32F411 product page and datasheet](https://www.st.com/en/microcontrollers-microprocessors/stm32f411ce.html) for full specifications.

## Connection to the firmware

The frontend output feeds the microcontroller's ADC. The desktop's voltage display uses a nominal software mapping, see [[Qt Application and Measurements]].

The desktop's sample-to-voltage conversion is implemented in `stm32scopeUI/OscilloscopeCore.cpp` and uses constants from `SamplingDeviceProtocol.h`.

See [[System Architecture and Data Flow]] for how the analog input connects to sampling, trigger search, USB transfer, and plotting.
