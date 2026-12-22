# Bitaxe Gamma 601, modified by ACS

This is the miner board with the BM1370 chip in the ACS Touch.

It is based on the [Bitaxe Gamma 601](https://github.com/bitaxeorg/bitaxeGamma) design, tag `gamma-601`, by the Bitaxe project and its contributors. The original readme is in `readme-bitaxe-original.md`.

## Changes by ACS (Advanced Crypto Services)

- April 2025: added the ACS logo and a solid 5 x 5 mm silkscreen square for a serial number.
- November 2025: added two test points, TP23 and TP24, on the VDDIO_08_1 and VDDIO_12_1 pins of the mining chip. The test points are in `bm1370.kicad_sch` and in the PCB layout.

## Files

- KiCad project: `bitaxeGamma.kicad_pro`
- `Manufacturing Files/gerbers-2025-04-22`: fabrication files made before the test points were added.
- `Manufacturing Files/*.csv`: parts list and part positions.

## License

These files are under the CERN Open Hardware Licence Version 2 - Strongly Reciprocal (CERN-OHL-S-2.0). See `LICENSE`. They come with no warranty, to the extent the law allows.

The source location for this board is https://github.com/Advanced-Crypto-Services/acs-bitaxe.
