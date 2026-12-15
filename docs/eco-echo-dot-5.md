# Echo: rooting the Echo Dot 5

- Model: Echo Dot 5th generation, **C2N6L4** ("cannoli").
- Project: [echo-dot-assist](https://github.com/Gamer92000/echo-dot-assist), with its [cannoli guide](https://github.com/Gamer92000/echo-dot-assist/blob/main/devices/cannoli/README.md) and the [report of a complete install (issue 213)](https://github.com/Gamer92000/echo-dot-assist/issues/213).
- Cannoli support is still in progress and is installed manually.

## Steps

1. Peel off the rubber base and remove the 4 Torx screws.
2. Solder three wires from a data-capable USB cable to the 3×3 J9 pad grid under the rubber foot:
   - ground: the center pad
   - D−: directly below it
   - D+: the bottom-left corner
3. Insulate the red 5 V wire. **Never connect +5 V to the test pads.** The Echo is powered only by its own adapter.
4. Enter fastboot by holding the action button while powering on, and read the eFuses before flashing.
5. Flash with firebreak from the cloned repository, not from PyPI.
6. Add the Echo to Home Assistant as a voice satellite on port 26053.
7. **Leave the wires soldered**: they're the only way to recover it if both partitions break.

## Wake word

Amazon's engine keeps "Alexa", "Echo" or "Computer". If the cannoli build supports openWakeWord, you can use "Hey Jarvis" or train "Hey Hermes".
