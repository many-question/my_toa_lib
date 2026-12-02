# Decision of a clocked comparator in one clock period, with transient noise

The test `RISCA_JL:_tb_L3_comparator_V1:1` of the Maestro view `RISCA_JL/_tb_L3_comparator_V1/maestro_adexl_mc`, exported by toa-virtuoso 0.1.0. It measures the module `l3-comparator-v2`.

## Files

- `tb.scs`: the testbench's own netlist: stimuli, loads, the block measured as an instance of the socket, the analyses and options. It holds no models, no circuit of the block, and declares no parameters.
- `analyze/main.py`: the outputs of the test, translated from the Virtuoso calculator into Python (standard library only). Called as `analyze/main.py <results> <output>` on the PSF ASCII results.
- `eda-symbol.rnl`: an RNL package of rnl-virtuoso that the drawing uses (CC0-1.0).
- `eda-style.rnl`: an RNL package of rnl-virtuoso that the drawing uses (CC0-1.0).

The block measured is the instance `I0` of the socket `L3_comparator_V2`.

## Metrics

| id | unit | expression |
|---|---|---|
| `decision` | 1 | `average(int((value(VT("/DCMPP") 2e-10) + 0.45)))` |
| `vout` | V | `average(value(VT("/DCMPP") 2e-10))` |
| `tdel` | s | `average(cross((VT("/DCMPP") + VT("/DCMPN")) 0.45 1 "rising"))` |

Outputs of the test that are not metrics here:

- `(average(average(clip(getData("/V1/PLUS" ?result "tran") 1e-10 3e-10 ?interpolate nil))) * 2e-10)`: an output without a name (give it an id in the configuration to keep it)
- `vnoise`: needs the analysis pnoise, which the test does not run
- `energy`: needs the analysis pss, which the test does not run
- `kickback`: needs the analysis pss, which the test does not run
- `tdel`: needs the analysis pss, which the test does not run
- `int((value(VT("/DCMPP") 2e-10) + 0.45))`: an output without a name (give it an id in the configuration to keep it)
