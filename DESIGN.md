# Design notes

Basis tags: [ref] copied from a working design, [ds] Skyworks Si4684 datasheet,
[lib] KiCad library, [jlc] JLC part index, [est] my judgement, not checked against a datasheet.

## Part selection

| Part | Why |
|---|---|
| STM32L412CBU6 (U1) | Two SPI, USB FS without crystal, SWD + JTAG, 40K RAM. Firmware image is streamed, so no large MCU. QFN-48 because LQFP-48 showed ~5 in stock [jlc] |
| SI4684-A10-GM (U2) | DAB/DAB+ only is needed; in stock at JLC, the requested Si4688 was not. Same pinout. VA/VCORE/VMEM 1.8 V typ, VIO up to 3.6 V [ds] |
| W25Q80DVSSIG (U3) | 1 MB, above the ~512 KB image. 3.3 V, same rail as the MCU |
| AP2112K-3.3 (U4) | 600 mA, up to 6 V input [jlc]. SOT-23-5, fixed output |
| TLV75718 (U5) | 1.8 V, 1 A, 5.5 V input max [jlc]. SOT-23-5. Fixed output, KiCad symbol exists |
| USBLC6-2SC6 (U6) | USB D+/D- ESD, flow-through pinout |
| F1 500 mA PTC | Matches the 500 mA USB 2.0 budget [est] |
| R1, R2 5.1k | USB-C Rd pull-downs: device/sink |
| PESD5V0U1UA (D1) | 0.8 pF [jlc]. dabstick used ESD9L5.0, only 41 of a clone in the index |
| BWSMA-KWE-Z001 (J2) | Right-angle SMA with a matching KiCad footprint [lib], 103k in index [jlc] |
| 19.2 MHz 3225 (Y1) | Frequency and size [ref]. 10 pF as dabstick; the 12 pF C718672 had 6 in stock |
| SZYY0402YG, XL-1005SURC | Yellow-green (Vf 1.8-2.4 V) and red. A 3 V green LED would be marginal on 3.3 V |
| SZYY0402Y (D4) | Yellow, 586-588 nm, Vf about 2.4 V [jlc]. On PB5 with 330R (R13) |

## Power: LDOs, no buck converter

There is no buck converter on this board. VBUS 5 V -> U4 LDO -> 3V3 -> U5 LDO -> 1V8.

- Receiver is 168-240 MHz. An LDO has no switching noise to couple into the RF or the 1.8 V rails.
- Fewer parts: no inductor, no feedback network, no switch node to lay out.
- 1V8 from 3V3, as in the Si4684 module schematic [ref]. U5 drops 1.5 V, not 3.2 V.
- Cost: lower efficiency. 3V3 is (5-3.3)/5 = 34 % lost in U4, plus 1.5/3.3 = 45 % of the 1V8 power in U5.
- U4 carries the 1V8 current too. P(U4) = 1.7 V x I: 0.17 W at 100 mA, 0.34 W at 200 mA.
- Si4684 DAB current: 23.9+14.0+9.0 = 47 mA typ, 55 mA max at 1.8 V (datasheet table 2). P(U5) = 1.5 V x 55 mA = 0.08 W; U4 carries that plus MCU and flash.
- Use a buck if U4 runs hot or current is high. It needs a new layout and filtering.

### LDO values

| Ref | Value | Why |
|---|---|---|
| C1 | 4.7u 10V | U4 input. Below the 10 uF USB limit. 10 V rating for DC bias loss at 5 V [est] |
| C2 | 4.7u | U4 output [est] |
| C3 | 1u | U5 input, shares the 3V3 rail [est] |
| C4 | 4.7u | U5 output [est] |

EN is tied to IN on both. Cap values are general practice; check min/max and ESR in the AP2112 and TLV757 datasheets.

### LDO layout (as routed)

- U4 and U5 at the bottom edge, between USB and U2. Caps on the same side.
- Pad distances: 1.4 mm for C1-U4, C2-U4, C3-U5 and C4-U5.
- VBUS is a 0.4 mm track on F.Cu. Rails are In2 zones, split 3V3 left / 1V8 right.
- Cap and regulator pads are joined on F.Cu (0.4 mm), then go to the plane with several 0.5/0.3 mm vias.
- GND pins of U4/U5 connect solidly to the pour.

## Si4684 values

| Parts | Why |
|---|---|
| 1u / 2.2n / 8.2p per rail | [ref], both designs. Wide band: bulk, mid, VHF |
| VA to ABYP; VIO, VMEM, VCORE to DBYP | [ref], not to GND |
| C19 8.2p VA to GND | [ref] dabstick |
| C29 1u DACREF | [ref] |
| C14 33p, L1 18nH, C15 2.7p, L2 120nH, L3 22nH | [ref], same values in both. Not tuned to this board |
| C30, C31 DNP | [ref] dabstick leaves them unpopulated |
| R9 10k to GND | Holds RSTB low until the MCU drives it [est] |
| R10, R11 10k up | INTB, SSB idle high [est] |

Distances pin to cap pad: 8.2p VCORE 1.2, VMEM 1.3, VIO 1.2, VA 1.9 mm. 2.2n and 1u sit behind at 1.8-3.8 mm,
VIO 2.2n/1u at 4.5-5.0 mm (kept clear of the SPI lines).
XTALO passes between the crystal pads.

## MCU and flash values

- 100n per supply pin, 1.2-1.4 mm away (flash 1.7 mm), 1u + 100n at VDDA, 4.7u bulk: usual STM32 practice [est].
- NRST 100n, BOOT0 10k to GND: boots from flash. SW1 pulls BOOT0 to 3V3 for the ROM bootloader.
- R12 10k PA10 to 3V3: AN2606 leaves PA10 (USART1 RX) without pull in the bootloader. Precaution.
- BOOT1 is no pin on L412: option bit nBOOT1, must stay 1 (AN2606 pattern 16).
- FL_CS, WP, HOLD 10k up: flash idle, no write protect.
- LEDs 330R: about 3-4 mA with Vf 2 V.

## Checked against Si4684-A10 datasheet Rev 1.0

- Pinout 1-48, SMODE=0 for SPI, VIO 3.3 V with 1.8 V rails: match. SCLK max 10 MHz.
- VIO/VMEM/VCORE caps to DBYP: match. Datasheet has only 2.2n per rail, ours adds 1u and 8.2p.
- VA: datasheet draws 0.1u/2.2n/5.6p to GNDA, no ABYP wiring. Ours goes to ABYP as in both references.
- RSTB low during power ramps, 10 us after stable: R9 pulls it down. Firmware must not raise it early.
- Crystal 19.2 MHz is in range (n=3: 16.2-19.8). Load under 14 pF needs no external caps: C30/C31 DNP is right.
- Land pattern: pitch 6.80-6.90 mm, EP 5.2-5.4 mm: footprint matches.
- RF: datasheet example is a headphone antenna (100p, 120nH, 36nH), not our 33p/18nH/22nH/2.7p. Ours is from the references.

- J4 brings out LOUT, ROUT, DCLK, DFS, DOUT directly. Datasheet optionally has 2k in DCLK/DFS and 600 in DOUT, and ferrite/ESD on audio: not fitted.

## Unverified

Not in the datasheet: grounded NVMISO. AN649/AN851 not read, nor the LDO datasheets.
RF track (0.28 mm, 0.15 mm pour gap) simulates at about 49 ohm, see sim/. Radiated EMI not simulated.
