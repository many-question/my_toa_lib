# ZIC_ADC:_tb_L1_ADC_core_FV:1 of l1-adc-core-fv

The test `ZIC_ADC:_tb_L1_ADC_core_FV:1` of the Maestro view `ZIC_ADC/_tb_L1_ADC_core_FV`, exported by toa-virtuoso 0.1.1. It measures the module `l1-adc-core-fv`.

## Files

- `tb.scs`: the testbench's own netlist: stimuli, loads, the block measured as an instance of the socket, the analyses and options. It holds no models, no circuit of the block, and declares no parameters.
- `analyze/main.py`: the outputs of the test, translated from the Virtuoso calculator into Python (standard library only). Called as `analyze/main.py <results> <output>` on the PSF ASCII results.
- `eda-symbol.rnl`: an RNL package of rnl-virtuoso that the drawing uses (CC0-1.0).
- `eda-style.rnl`: an RNL package of rnl-virtuoso that the drawing uses (CC0-1.0).

The block measured is the instance `I0` of the socket `L1_ADC_core_FV`.

## Metrics

| id | unit | expression |
|---|---|---|
| `output52` | V | `value(VT("/DOUT") 2.2e-05 ?extrapolate nil)` |
