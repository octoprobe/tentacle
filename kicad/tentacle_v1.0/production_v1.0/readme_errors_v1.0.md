# Errors on v1.0

## CFG_SEL1 (pin 25, HS_IND)

* Currently: R311(100k) to GND
* Correct: 100k to +3V3hub

## Reset timing

* Reset timing: Errata module 3 suggests 100 kΩ / 220 nF on RESET_N, to suppress
a glitch on SDA/SCL and D+ at power-up. The board has R304 100 kΩ
with C305 100 nF. That's probably fine, but it's shorter than recommended.
