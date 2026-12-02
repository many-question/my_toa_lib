# tx_fll_dac_pdk110_75

Netlist of the subcircuit `tx_fll_dac_pdk110_75` of `pll`, turned into a TOA circuit with toa-virtuoso.

- `75_tx_fll_dac.scs`: the Spectre netlist, with its drawing in RNL 0.4 records.
- `pll_semantics.rnl`: the part of an RNL package of the source that the drawing uses.
- Subcircuits, each a circuit of its own (see `uses`): `pll_inv_pdk110_59`, `pll_inv_pdk110_76`.
- The devices of the process `tsmc180` are defined in the device definition file of `dependencies.file`; their models are not included.
