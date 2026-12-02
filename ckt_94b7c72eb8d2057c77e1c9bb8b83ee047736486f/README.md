# L1_RISCA_core_V1

Schematic of the Virtuoso cell `RISCA_JL/L1_RISCA_core_V1` (view schematic), exported with rnl-virtuoso and turned into a TOA circuit with toa-virtuoso.

- `L1_RISCA_core_V1.scs`: the Spectre netlist, with its drawing in RNL 0.4 records.
- `eda-symbol.rnl`, `eda-style.rnl`: the symbol and style packages the drawing uses (CC0-1.0).
- Subcircuits, each a circuit of its own (see `uses`): `L2_Ib_mirror`, `L2_frame_gen_V1`, `L2_single_ch_V2`.
- The devices of the process `tsmc28` are defined in the device definition file of `dependencies.file`; their models are not included.
- 5 standard cell(s) of the process, not included.
