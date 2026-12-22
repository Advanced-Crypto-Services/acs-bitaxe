# Bitaxe Supra 403, modified by ACS

This is the miner board with the BM1368 chip in the ACS Touch.

It is based on the [Bitaxe Supra 403](https://github.com/bitaxeorg/bitaxeSupra) design, branch `supra-403`, by the Bitaxe project and its contributors. The original readme is in `readme-bitaxe-original.md`.

## Changes by ACS (Advanced Crypto Services)

- April 2025: added the ACS logo and a solid 5 x 5 mm silkscreen square for a serial number.
- November 2025: added two test points, TP23 and TP24, on the VDDIO_08_1 and VDDIO_12_1 pins of the mining chip. The test points are in the PCB layout only, not in the schematic.

## Files

- KiCad project: `bitaxeSupra.kicad_pro`
- `Manufacturing Files/gerbers-2025-04-22`: fabrication files made before the test points were added.
- `Manufacturing Files/gerbers-2026-02-01`: fabrication files with the test points.
- `Manufacturing Files/bitaxeSupra-BOM.csv`: parts list.

## License

These files are under the CERN Open Hardware Licence Version 2 - Strongly Reciprocal (CERN-OHL-S-2.0). See `LICENSE`. They come with no warranty, to the extent the law allows.

The source location for this board is https://github.com/Advanced-Crypto-Services/acs-bitaxe.
