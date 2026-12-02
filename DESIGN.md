# Design notes

Basis tags: [ref] copied from a working design, [ds] Skyworks Si4688 data short,
[lib] KiCad library, [jlc] JLC part index, [est] my judgement, not checked against a datasheet.

## Part selection

| Part | Why |
|---|---|
| STM32L412CBU6 (U1) | Two SPI, USB FS without crystal, SWD + JTAG, 40K RAM. Firmware image is streamed, so no large MCU. QFN-48 because LQFP-48 showed ~5 in stock [jlc] |
| SI4688-A10-GM (U2) | Requested. VA/VCORE/VMEM 1.8 V typ, VIO up to 3.6 V [ds] |
| W25Q16JVSSIQ (U3) | 2 MB, above the ~512 KB image. 3.3 V, same rail as the MCU |
| AP2112K-3.3 (U4) | 600 mA, up to 6 V input [jlc]. SOT-23-5, fixed output |
| TLV75718 (U5) | 1.8 V, 1 A, 5.5 V input max [jlc]. SOT-23-5. Fixed output, KiCad symbol exists |
| USBLC6-2SC6 (U6) | USB D+/D- ESD, flow-through pinout |
| F1 500 mA PTC | Matches the 500 mA USB 2.0 budget [est] |
| R1, R2 5.1k | USB-C Rd pull-downs: device/sink |
| PESD5V0U1UA (D1) | 0.8 pF [jlc]. dabstick used ESD9L5.0, only 41 of a clone in the index |
| BWSMA-KWE-Z001 (J2) | Right-angle SMA with a matching KiCad footprint [lib], 103k in index [jlc] |
| 19.2 MHz 3225 (Y1) | Frequency and size [ref]. 12 pF because no 10 pF part was found |
| SZYY0402YG, XL-1005SURC | Yellow-green (Vf 1.8-2.4 V) and red. A 3 V green LED would be marginal on 3.3 V |

## Power: LDOs, no buck converter

There is no buck converter on this board. VBUS 5 V -> U4 LDO -> 3V3 -> U5 LDO -> 1V8.

- Receiver is 168-240 MHz. An LDO has no switching noise to couple into the RF or the 1.8 V rails.
- Fewer parts: no inductor, no feedback network, no switch node to lay out.
- 1V8 from 3V3, as in the Si4684 module schematic [ref]. U5 drops 1.5 V, not 3.2 V.
- Cost: lower efficiency. 3V3 is (5-3.3)/5 = 34 % lost in U4, plus 1.5/3.3 = 45 % of the 1V8 power in U5.
- U4 carries the 1V8 current too. P(U4) = 1.7 V x I: 0.17 W at 100 mA, 0.34 W at 200 mA.
- Load current was not found in the data short, so the budget is unverified. Measure before relying on it.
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
- Pad distances: C1-U4 2.8 mm, C2-U4 2.5 mm, C3-U5 2.7 mm, C4-U5 2.5 mm.
- VBUS is a 0.4 mm track on F.Cu. Rails are In2 zones, split 3V3 left / 1V8 right.
- Output pads and caps reach the plane through one 0.5/0.3 mm via each. C2 and C4 connect to the regulator only via In2.
- Known weak point: caps should sit closer and share copper with the pin, with more vias. Improve in r0.2.

## Si4688 values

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

Distances from pins: VCORE C20 3.1 mm, VMEM C25 3.4 mm, VA C18 3.6 mm, VIO C28 5.6 mm. VIO is the weakest.

## MCU and flash values

- 100n per VDD pin, 1u + 100n at VDDA, 4.7u bulk: usual STM32 practice [est].
- NRST 100n, BOOT0 10k to GND: boots from flash.
- FL_CS, WP, HOLD 10k up: flash idle, no write protect.
- LEDs 330R: about 3-4 mA with Vf 2 V.

## Unverified

Full Si4688 datasheet, AN851 and the LDO datasheets were not read. 0.35 mm RF track is not impedance-checked.
