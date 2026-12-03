# L3_dac_swi2_FV, view schematic_ideal

The view `schematic_ideal` of the Virtuoso cell `L3_dac_swi2_FV`, which the Maestro view `ZIC_ADC/_tb_L1_ADC_core_FV` simulates in place of the schematic (a config view binds it); exported with rnl-virtuoso and turned into a TOA circuit with toa-virtuoso. The schematic is the circuit `references` names.

- `L3_dac_swi2_FV.scs`: the Spectre netlist, with its drawing in RNL 0.4 records; its ports are in the order of the schematic, which rnl-virtuoso wrote in the order of the view.
- `eda-symbol.rnl`, `eda-style.rnl`: the symbol and style packages the drawing uses (CC0-1.0).
- The statement `global 0` that rnl-virtuoso writes at the outermost level is left out: node 0 is the global ground of Spectre anyway.
- Subcircuits: none.
