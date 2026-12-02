# L0_RISCA

Schematic of the Virtuoso cell `RISCA_JL/L0_RISCA` (view schematic), exported with rnl-virtuoso and turned into a TOA circuit with toa-virtuoso.

- `L0_RISCA.scs`: the Spectre netlist, with its drawing in RNL 0.4 records.
- `eda-symbol.rnl`, `eda-style.rnl`: the symbol and style packages the drawing uses (CC0-1.0).
- Subcircuits, each a circuit of its own (see `uses`): `L1_IO_ring`, `L1_RISCA_core_V1`, `L1_clk_buffer`, `LB_RES50`, `V1_decap`, `V1_decap_notap`.
- The devices of the process `tsmc28` are defined in the device definition file of `dependencies.file`; their models are not included.
- 1 standard cell(s) of the process, not included.
- The statement `global 0` that rnl-virtuoso writes at the outermost level is left out: node 0 is the global ground of Spectre anyway.
