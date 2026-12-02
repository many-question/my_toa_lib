# lc_vco_physical_v14_pdk110_1

Netlist of the subcircuit `lc_vco_physical_v14_pdk110_1` of `pll`, turned into a TOA circuit with toa-virtuoso.

- `01_lc_vco_physical_v14.scs`: the Spectre netlist, with its drawing in RNL 0.4 records.
- `pll_semantics.rnl`: the part of an RNL package of the source that the drawing uses.
- Subcircuits, each a circuit of its own (see `uses`): `lc_core_physical_v14_pdk110_2`, `tx_cap_bank_switched_v4_pdk110_4`.
- The devices of the process `tsmc180` are defined in the device definition file of `dependencies.file`; their models are not included.
