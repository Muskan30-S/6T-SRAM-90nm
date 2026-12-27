# 6T SRAM Cell in 90 nm CMOS

Schematic, layout and transient simulation of a six-transistor SRAM cell in Cadence Virtuoso (gpdk090).

## Specifications
| Item | Value |
|---|---|
| Technology | gpdk090 (90 nm) |
| Transistors | 4 NMOS, 2 PMOS |
| W / L (all devices) | 120 nm / 100 nm |
| Supply voltage | 1.8 V |

## Schematic
![Schematic](images/schematic.jpg)

Two cross-coupled inverters store one bit on Q and QB. Two NMOS access transistors, controlled by the word line (WL), connect these nodes to BL and BLBAR.

## Layout
![Layout](images/layout.jpg)

With device labels:

![Labeled layout](images/layout_labeled.jpg)

## Transient simulation
![Waveform](images/waveform.jpg)

- WL high: Q and QB follow the bit lines (write).
- WL low: the cell holds its stored value.

## Future work
- Simulate at the 1 V rating of the devices
- Size transistors for read stability
- Verify read with precharged bit lines, and measure SNM

## Collaboration
Joint project with N U Surya Kiran. [Original repository](https://github.com/uga961/CMOS_6_T_SRAM).
