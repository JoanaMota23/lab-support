# lab-support

Claude skill for chemistry and materials lab work: reagent hazards, materials, calculations, instrument parameters, waste management and full protocols.

## What it does

- **Reagent hazards:** GHS pictograms, H statements, PPE, incompatibilities and safer alternatives, in a table.
- **Materials and equipment:** checklist by category.
- **Calculations:** solutions, dilutions, concentrations and masses to weigh, showing data, formula, substitution, result and unit check.
- **Analytical instrument parameters:** starting-point settings for UV-Vis, fluorescence, etc.
- **Waste management:** one row per waste type.
- **Lab notebook summary:** compact text ready to paste.
- **Complete protocols:** all of the above in one printable sheet.

## How to use

Tell Claude which reagents and instruments you will use. If information is missing (concentration, volume, purity, method), the skill asks before calculating.

Example prompt:

> I need to prepare 100 mL of a 0.1 M HCl solution from concentrated HCl and measure it with a UV-Vis spectrophotometer. Prepare the protocol.

## Installation

1. Download this repository (Code → Download ZIP).
2. In Claude, go to Settings → Capabilities → Skills and upload the `lab-support` folder.

## Safety notice

Hazard information comes from Claude's general knowledge, not from a Safety Data Sheet, and may be incomplete or wrong. Always confirm in the supplier's SDS and follow your laboratory's safety and waste rules before handling any chemical.

## License

MIT
