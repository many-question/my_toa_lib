# L2_passive_part_FV, view schematic_ideal

The view `schematic_ideal` of the Virtuoso cell `L2_passive_part_FV`, which the Maestro view `ZIC_ADC/_tb_L1_ADC_core_FV` simulates in place of the schematic (a config view binds it); exported with rnl-virtuoso and turned into a TOA circuit with toa-virtuoso. The schematic is the circuit `references` names.

- `L2_passive_part_FV.scs`: the Spectre netlist, with its drawing in RNL 0.4 records; its ports are in the order of the schematic, which rnl-virtuoso wrote in the order of the view.
- `eda-symbol.rnl`, `eda-style.rnl`: the symbol and style packages the drawing uses (CC0-1.0).
- The statement `global 0` that rnl-virtuoso writes at the outermost level is left out: node 0 is the global ground of Spectre anyway.
- `L2_passive_part_FV_pins.scs`: the subcircuits `L3_shift_reg_FV_pins`, `L3_FIR_reg_FV_pins`: a Verilog-A model with its ports in the order the drawing connects them, and the parameters the Maestro view gives it.
- `and_gate`, `not_gate`, `or_gate`, `xnor_gate`: cells of `ahdlLib`, a library not exported: devices, defined in the device definition file `ahdllib-devices.scs` of `dependencies.file`; their Verilog-A is a model of the test plan.
- `veriloga/L3_shift_reg_FV.va`: a Verilog-A model it instantiates.
- `veriloga/L3_FIR_reg_FV.va`: a Verilog-A model it instantiates.
- Subcircuits, each a circuit of its own (see `uses`), as the Maestro view simulates them: `L3_cap_array_FV`, `L3_dac_swi_FV`.
