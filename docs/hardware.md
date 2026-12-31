# Hardware notes

**No manual for PCB 3.10 was found.** The board details below come from the
[ver. 3.00 manual](https://forums.futura-sciences.com/attachments/electronique/292810d1442860103-aop-signal-negatif-bref-arduino-compatible-diy-geiger-counter-module-3.00.pdf)
and a photo of a 3.10 board. Anything marked *assumed* hasn't been checked on the board.

> [!WARNING]
> The tube clips carry about 400 V. Disconnect the power and wait a few minutes before touching or
> soldering the board, and put the finished counter in a plastic case.

![RH Electronics Geiger counter kit, PCB ver. 3.10](board.webp)

## Main parts

| Function | Part |
| --- | --- |
| Tube | SBM-20 or STS-5 (400 V); the board also takes a J305 or LND-712 |
| Logic | CD4011 / HEF4011 quad NAND |
| High voltage | coil and 1N4937 diodes, 400 or 500 V |
| Indicators | LED and piezo buzzer, tone set with the 10K trimmer |
| Controller | Wemos D1 mini (ESP8266), powers the board with 5 V |

## Connections

| Point | Use |
| --- | --- |
| **INT** | HIGH-LOW-HIGH pulse of about 10 µs per detected particle; this is what the ESP counts |
| **5V / GND** | supply, 4.0–5.5 V. Set the power switch to OFF if batteries are also connected |
| Geiger Bot socket | audio output with a fixed 1 ms pulse, not used here |
| TP3 | high-voltage pulses of about 200 V. **Never connect this to the ESP** |
| PGC / PGD / VPP / VDD / VSS pads | programming port of a chip on the board (*assumed*), not a data output |

## Jumpers and options on the board

| Jumper | Setting |
| --- | --- |
| **JMP1** | closed for 400 V tubes (SBM-20, STS-5), open for 500 V tubes |
| **JMP2** | connects the buzzer |
| **JMP3** | closed, unless a step-up module or voltage regulator is fitted |
| **C-INT / R-INT** | fit only one. This configuration expects C-INT (10 nF) and uses the ESP's pull-up |

## Optional additions

Remove the `#~` markers in `esphome/espgeiger.yaml` to enable an option. A and C both use A0, so
choose one of them. None of the three has been built and tested yet.

### A: supply voltage

A 220k resistor between 5V and A0. Fine-tune `multiply` with a multimeter.

### B: click sound on/off

A PhotoMOS or small reed relay across JMP2, controlled from D5 (GPIO14). A relay coil needs a
driver transistor.

### C: tube high voltage

![High-voltage measurement](high-voltage.svg)

* Use two 5 GΩ high-voltage resistors, such as Ohmite SM104, and keep the wiring short.
* Remove all flux: leakage across the board easily exceeds the current in the divider.
* Calibrate `multiply` against a separate measurement: the same 10 GΩ in series with a 10 MΩ
  multimeter reads about 400 mV at 400 V. A multimeter alone pulls the voltage down and reads far
  too low.

It shows whether the high-voltage circuit is healthy. It doesn't make the radiation reading more
accurate.
