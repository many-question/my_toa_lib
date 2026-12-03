# L1_clk_src_FV

Schematic of the Virtuoso cell `ZIC_ADC/L1_clk_src_FV` (view schematic), exported with rnl-virtuoso and turned into a TOA circuit with toa-virtuoso.

- `L1_clk_src_FV.scs`: the Spectre netlist, with its drawing in RNL 0.4 records.
- `eda-symbol.rnl`, `eda-style.rnl`: the symbol and style packages the drawing uses (CC0-1.0).
- Subcircuits, each a circuit of its own (see `uses`): `L2_ringosc_stg_V1`.
- The devices of the process `tsmc28` are defined in the device definition file of `dependencies.file`; their models are not included.
- 5 standard cell(s) of the process, not included.
