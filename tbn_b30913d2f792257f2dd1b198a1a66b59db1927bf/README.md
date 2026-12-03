# ZIC_ADC__tb_L3_comparator_1 of l3-comparator-fv

The test `ZIC_ADC__tb_L3_comparator_1` of the Maestro view `ZIC_ADC/_tb_L3_comparator`, exported by toa-virtuoso 0.1.1. It measures the module `l3-comparator-fv`.

## Files

- `tb.scs`: the testbench's own netlist: stimuli, loads, the block measured as an instance of the socket, the analyses and options. It holds no models, no circuit of the block, and declares no parameters.
- `analyze/main.py`: the outputs of the test, translated from the Virtuoso calculator into Python (standard library only). Called as `analyze/main.py <results> <output>` on the PSF ASCII results.
- `eda-symbol.rnl`: an RNL package of rnl-virtuoso that the drawing uses (CC0-1.0).
- `eda-style.rnl`: an RNL package of rnl-virtuoso that the drawing uses (CC0-1.0).

The block measured is the instance `I0` of the socket `L3_comparator_FV`.

## Metrics

| id | unit | expression |
|---|---|---|
| `pwr` | A | `average(i("/V0/PLUS" ?result "tran"))` |
| `pwr_clk` | A | `average(i("/V1/PLUS" ?result "tran"))` |
| `P` | unknown | `average(int((value(VT("/DOUT") 1e-09 ?period 1.25e-09 ?xName "cycle" ?extrapolate nil) + 0.5)))` |
