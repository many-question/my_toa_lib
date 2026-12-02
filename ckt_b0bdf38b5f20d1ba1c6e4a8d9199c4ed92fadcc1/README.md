# lc_core_physical_v14_pdk110_2

Netlist of the subcircuit `lc_core_physical_v14_pdk110_2` of `pll`, turned into a TOA circuit with toa-virtuoso.

- `02_lc_core_physical_v14.scs`: the Spectre netlist, with its drawing in RNL 0.4 records.
- `pll_semantics.rnl`: the part of an RNL package of the source that the drawing uses.
- Subcircuits, each a circuit of its own (see `uses`): `tx_inductor_pi_pdk110_3`.
- The devices of the process `tsmc180` are defined in the device definition file of `dependencies.file`; their models are not included.
