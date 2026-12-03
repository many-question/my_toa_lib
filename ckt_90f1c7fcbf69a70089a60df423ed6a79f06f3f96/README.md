# L1_ADC_core_FV

Schematic of the Virtuoso cell `ZIC_ADC/L1_ADC_core_FV` (view schematic), exported with rnl-virtuoso and turned into a TOA circuit with toa-virtuoso.

- `L1_ADC_core_FV.scs`: the Spectre netlist, with its drawing in RNL 0.4 records.
- `eda-symbol.rnl`, `eda-style.rnl`: the symbol and style packages the drawing uses (CC0-1.0).
- Subcircuits, each a circuit of its own (see `uses`): `L2_active_part_FV`, `L2_digital_part_FV`, `L2_passive_part_FV`.
