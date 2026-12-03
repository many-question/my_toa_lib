# ZIC_ADC__tb_L3_gm_cell_FV_1 of l3-gm-cell-fv

The test `ZIC_ADC__tb_L3_gm_cell_FV_1` of the Maestro view `ZIC_ADC/_tb_L3_gm_cell_FV`, exported by toa-virtuoso 0.1.1. It measures the module `l3-gm-cell-fv`.

## Files

- `tb.scs`: the testbench's own netlist: stimuli, loads, the block measured as an instance of the socket, the analyses and options. It holds no models, no circuit of the block, and declares no parameters.
- `analyze/main.py`: the outputs of the test, translated from the Virtuoso calculator into Python (standard library only). Called as `analyze/main.py <results> <output>` on the PSF ASCII results.
- `eda-symbol.rnl`: an RNL package of rnl-virtuoso that the drawing uses (CC0-1.0).
- `eda-style.rnl`: an RNL package of rnl-virtuoso that the drawing uses (CC0-1.0).

The block measured is the instance `I0` of the socket `L3_gm_cell_FV`.

## Metrics

| id | unit | expression |
|---|---|---|
| `output4` | A | `(value(IT("/R2/PLUS") 0 ?extrapolate nil) - IT("/R2/PLUS"))` |
| `output15` | unknown | `((VT("/VINTP") + VT("/VINTN")) / 2)` |

Outputs of the test that are not metrics here:

- `v /VINTP; ac dB20(V)`: needs the analysis ac, which the test does not run
- `v /VINTN; ac dB20(V)`: needs the analysis ac, which the test does not run
- `v /I0/net3; ac mag(V)`: needs the analysis ac, which the test does not run
- `v /I0/net4; ac mag(V)`: needs the analysis ac, which the test does not run
