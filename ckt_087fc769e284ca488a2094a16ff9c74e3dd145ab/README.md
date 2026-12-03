# L0_ZIC_ADC

Schematic of the Virtuoso cell `ZIC_ADC/L0_ZIC_ADC` (view schematic), exported with rnl-virtuoso and turned into a TOA circuit with toa-virtuoso.

- `L0_ZIC_ADC.scs`: the Spectre netlist, with its drawing in RNL 0.4 records.
- `eda-symbol.rnl`, `eda-style.rnl`: the symbol and style packages the drawing uses (CC0-1.0).
- Subcircuits, each a circuit of its own (see `uses`): `L1_ADC_core_FV`, `L1_IO_interface_FV`, `L1_IO_ring_FV`, `L1_clk_buff_FV`, `L1_clk_src_FV`, `LB_decap`, `LB_decap_notap`, `LB_gnd_swi`, `LB_pwr_swi`.
- The devices of the process `tsmc28` are defined in the device definition file of `dependencies.file`; their models are not included.
- The statement `global 0` that rnl-virtuoso writes at the outermost level is left out: node 0 is the global ground of Spectre anyway.
