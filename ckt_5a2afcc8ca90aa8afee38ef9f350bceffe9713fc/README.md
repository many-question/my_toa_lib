# L1_ADC_core_FV

Schematic of the Virtuoso cell `ZIC_ADC/L1_ADC_core_FV` (view schematic), exported with rnl-virtuoso and turned into a TOA circuit with toa-virtuoso.

- `L1_ADC_core_FV.scs`: the Spectre netlist, with its drawing in RNL 0.4 records.
- `eda-symbol.rnl`, `eda-style.rnl`: the symbol and style packages the drawing uses (CC0-1.0).
- Subcircuits, each a circuit of its own (see `uses`): `L2_active_part_FV`, `L2_digital_part_FV`, `L2_passive_part_FV`.

This is a variant of the circuit `references` names for the Maestro view `ZIC_ADC/_tb_L1_ADC_core_FV`, which simulates L2_digital_part_FV as Verilog-A, L3_comparator_FV as Verilog-A, L2_active_part_FV with its view schematic_ideal, L2_passive_part_FV with its view schematic_ideal, L3_dac_swi_FV with its view schematic_ideal, L3_dac_swi2_FV with its view schematic_ideal, L3_gm_cell_FV with its view schematic_ideal (a config view binds them); see `references`.
