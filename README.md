# si468x-usb
USB-C DAB data receiver: STM32L412CBU6, Si4688, SPI flash. KiCad 9, 4 layers, 55 x 32 mm.

- Power: USB 5 V -> 3V3 (AP2112K) -> 1V8 (TLV75718)
- Layers: F.Cu / In1 GND / In2 3V3+1V8 / B.Cu
- SPI1 (Si4688): PA4 SSB, PA5 SCLK, PA6 MISO, PA7 MOSI, PB0 INTB, PB1 RSTB
- SPI2 (flash): PB12 CS, PB13 SCK, PB14 MISO, PB15 MOSI
- USB: PA11 D-, PA12 D+ (crystal-less)
- LEDs (active high): PB6 green, PB7 red
- J3: Cortex 10-pin SWD/JTAG
- BOOT0 pulled down
- Parts: see BOM.md
