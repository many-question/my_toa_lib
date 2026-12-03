# L2_active_part_FV

Schematic of the Virtuoso cell `ZIC_ADC/L2_active_part_FV` (view schematic), exported with rnl-virtuoso and turned into a TOA circuit with toa-virtuoso.

- `L2_active_part_FV.scs`: the Spectre netlist, with its drawing in RNL 0.4 records.
- `eda-symbol.rnl`, `eda-style.rnl`: the symbol and style packages the drawing uses (CC0-1.0).
- Subcircuits, each a circuit of its own (see `uses`): `L3_comparator_FV`, `L3_dac_swi2_FV`, `L3_gm_cell_FV`, `LB_trangate`, `LB_trangate_hvt`, `LB_unit_cap`.
- The devices of the process `tsmc28` are defined in the device definition file of `dependencies.file`; their models are not included.
- 9 standard cell(s) of the process, not included.
