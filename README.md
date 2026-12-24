# G33 water level sender adapter

A small board that lets a generic 3-float water level sender replace the original G33 fresh water sender of the VW T4 California Exclusive. Three resistors, four terminal blocks, no firmware.

![Top view of the board](img/board.svg)

Orange is the top copper, blue is the bottom copper.

Open `index.html` for the circuit, the board, the parts list and the assembly notes. It is plain HTML and CSS, there is nothing to build.

| Water | Resistance W to M |
|---|---|
| Empty | 6.2 kohm |
| 1/3 | 1.62 kohm |
| 2/3 | 0.69 kohm |
| Full | 0 ohm |

## Schematic

![Schematic](img/schematic.svg)

W is the white wire, M is the brown one (ground). Each reed switch goes on its own terminal.

## Source files

In [`hardware/`](hardware):

- `g33_3boyas.kicad_pcb`, `g33_3boyas.kicad_pro`: the board, KiCad 7. This is the original design file.
- `g33_3boyas.kicad_sch`: the schematic. It was drawn afterwards from the board, and its connections match the board's.
- `g33_3boyas_gerber.zip`: Gerber and drill files, exported from the board file with KiCad 7.0.11.

56 x 41 mm, 2 layers, 1.6 mm. The design rule check reports three errors, all of them the terminal blocks overlapping. That is on purpose, they clip together. The rest are silkscreen and library warnings.

## Status

Work in progress. The connector for the original wiring is still to be confirmed.

This is a hobby project, build it at your own risk.

## License

Copyright 2026 Carlos Díaz Cánovas. Licensed under the CERN Open Hardware Licence Version 2 - Strongly Reciprocal (CERN-OHL-S-2.0). See [LICENSE](LICENSE).

Source location: https://github.com/cdiazc/g33-float-sender
