# Simulations

- `ngspice/run.py`: antenna network. Netlists and data in `out/`, summary in `results.txt`.
  Assumed: inductor Q 25 at 205 MHz, D1 0.8 pF, SMA pad 2 pF (from openEMS), 5 ohm closed switch, chip input C/R. Not from a datasheet.
- `openems/line.py`, `sweep.py`: line impedance. `ms35` = no pour (check against formula), `cpwWW[_gGG]` = width, pour gap (default 0.15 mm).
- `openems/sma.py`: SMA centre pad, with and without pad. Simplified: no thermal spokes, no connector body.
- Assumed stackup: er 4.4, 0.2104 mm prepreg, 1.065 mm core, lossless.
- Each case folder: `m.xml` input, `log`, probe data `ut`, `it`. Set `OPENEMS` to the binary if not in `~/opt/openEMS`.
- No radiated-EMI simulation.

Results: 0.28 mm/0.15 mm gap (as built) about 49.3 ohm; 0.35 mm/0.15 mm gap (before) about 45; 0.35 mm/0.50 mm gap about 50. SMA pad about 2 pF.
