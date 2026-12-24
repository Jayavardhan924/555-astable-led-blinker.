# 555 Astable LED Blinker (KiCad)

A 1 Hz LED blinker built around an NE555P timer in astable mode, powered from 5 V.
Designed in KiCad as a through-hole, 2-layer PCB with a bottom-layer ground fill.

I built this to learn the full flow from datasheet to board: reading a datasheet,
calculating values, drawing the schematic, choosing footprints, placing and routing,
and checking the design with ERC/DRC.

![Schematic](images/schematic.png)
![PCB layout](images/pcb.png)
![3D view](images/3d.png)

## Specifications

| Item | Value |
|---|---|
| Supply | 5 V (NE555 allows 4.5 to 16 V) |
| Blink frequency (calculated) | about 1.0 Hz (0.9986 Hz) |
| Duty cycle (calculated) | about 53 % |
| Layers | 2 (signals on top, GND fill on bottom) |
| Parts | through-hole |
| Board size | ___ mm x ___ mm (fill in from KiCad) |
| Measured frequency | ___ Hz (fill in after building) |

## How it works

The 555 compares the voltage on C1 against two thresholds set by an internal
divider of three 5 k resistors: 1/3 and 2/3 of the supply. C1 charges through
R1 + R2 until it reaches 2/3 Vcc, then the chip discharges it through R2 (pin 7)
until it falls to 1/3 Vcc, and the cycle repeats. The output on pin 3 switches
high and low with that cycle and drives the LED through R3.

Pin connections:

| Pin | Name | Connection |
|---|---|---|
| 1 | GND | GND |
| 2 | TRIG | tied to pin 6 and C1 (+) |
| 3 | OUT | R3, then LED |
| 4 | RESET (active low) | +5 V, so the chip never resets |
| 5 | CONTROL | 10 nF to GND (noise filter) |
| 6 | THRESHOLD | tied to pin 2 |
| 7 | DISCHARGE | junction of R1 and R2 |
| 8 | VCC | +5 V |

## Calculations

f = 1.44 / ((R1 + 2 x R2) x C1)

With R1 = 8.2 k, R2 = 68 k, C1 = 10 uF:

- R1 + 2 x R2 = 144.2 k
- f = 1.44 / (144.2 k x 10 uF) = 0.9986 Hz
- High time = 0.693 x (R1 + R2) x C1 = 0.528 s
- Low time = 0.693 x R2 x C1 = 0.471 s
- Duty cycle = 0.528 / 0.999 = 53 %

I started from C1 = 10 uF and a 144 k target for R1 + 2 x R2, then tried several
R2 values and chose the pair with the most even on/off time using standard resistor values.

## Components and why I chose them

| Ref | Value | Why | Footprint |
|---|---|---|---|
| U1 | NE555P | Standard 555, PDIP-8, 4.5 to 16 V supply | DIP-8, 7.62 mm |
| R1 | 8.2 k | Part of the timing network (calculated) | Axial 0207, 10.16 mm pitch |
| R2 | 68 k | Sets discharge time and the 53 % duty cycle | Axial 0207, 10.16 mm pitch |
| R3 | 220 ohm | Limits LED current. The 555 output is about 3.3 V when high, so (3.3 - 2.0) / 220 gives roughly 6 mA, which is visible and safe | Axial 0207, 10.16 mm pitch |
| C1 | 10 uF, 16 V electrolytic | Timing capacitor. 16 V is over 3x the 5 V supply. Polarized: + to the timing node, - to GND | Radial D5.0 mm, 2.00 mm pitch |
| C2 | 100 nF ceramic | Decoupling across the supply, placed right beside pins 8 and 1, because the 555 draws short current spikes when its output switches | Disc 5.00 mm pitch |
| C3 | 10 nF ceramic | On the CONTROL pin to GND to keep the internal reference stable, as the datasheet recommends when pin 5 is unused | Disc 5.00 mm pitch |
| D1 | 5 mm red LED | Output indicator | LED D5.0 mm |
| J1 | 2-pin header | 5 V power input | Pin header 1x02, 2.54 mm, vertical |

Note: footprints must match the parts actually bought. Check the lead spacing of the
ceramic capacitors and the diameter of the electrolytic before ordering.

## PCB design decisions

- C2 sits directly above pins 1 and 8 with short tracks, following the datasheet layout example.
- R1, R2 and C1 are grouped on the side of the timing pins (6, 7); R3 and the LED sit near the output pin 3.
- Bottom layer is a ground fill, so every GND pad connects through copper.
- Tracks use 45 degree bends. Silkscreen shows the pin 1 marker, LED/capacitor polarity and the J1 pin labels.
- Checks: ERC and DRC run in KiCad (results: ___ fill in).

## What went wrong and how I fixed it

- My notes first had pin 5 connected to Vcc through a capacitor. Comparing with the datasheet, it goes to GND through 10 nF.
- In an early schematic draft a GND symbol sat where +5 V should be, which would hold RESET low and leave pin 8 unpowered. Fixed.
- My first duty-cycle table had wrong numbers; recalculated with (R1 + R2) / (R1 + 2 x R2).
- J1 was first a right-angle header placed on the back of the board; I switched it to the vertical footprint on the front.
- The frequency constant is 1.44 (not 1.45).

## Expected real-world behavior

A 10 uF electrolytic is typically +/-20 %, and frequency is inversely proportional to C1,
so a built board may blink anywhere around 0.8 to 1.25 Hz. Measured value will be added after assembly.

## Files

- `*.kicad_pro`, `*.kicad_sch`, `*.kicad_pcb`: KiCad project
- `gerbers/`: fabrication files
- `images/`: screenshots

## Tools

KiCad. I used an AI assistant (Claude) as a tutor and reviewer and checked the values
and connections against the NE555 datasheet myself.
