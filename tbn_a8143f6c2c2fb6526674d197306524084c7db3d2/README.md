# Noise, kickback, delay and supply charge of a clocked comparator by PSS and PNOISE

The test `RISCA_JL:_tb_L3_comparator_V1:1` of the Maestro view `RISCA_JL/_tb_L3_comparator_V1/maestro_adexl`, exported by toa-virtuoso 0.1.0. It measures the module `l3-comparator-v2`.

## Files

- `tb.scs`: the testbench's own netlist: stimuli, loads, the block measured as an instance of the socket, the analyses and options. It holds no models, no circuit of the block, and declares no parameters.
- `analyze/main.py`: the outputs of the test, translated from the Virtuoso calculator into Python (standard library only). Called as `analyze/main.py <results> <output>` on the PSF ASCII results.
- `eda-symbol.rnl`: an RNL package of rnl-virtuoso that the drawing uses (CC0-1.0).
- `eda-style.rnl`: an RNL package of rnl-virtuoso that the drawing uses (CC0-1.0).

The block measured is the instance `I0` of the socket `L3_comparator_V2`.

## Metrics

| id | unit | expression |
|---|---|---|
| `vnoise` | V | `sqrt(integ(rfInputNoise("V**2/Hz" ?result "pnoise") 10000000 2.5e+09 " "))` |
| `energy` | J | `-(integ(itime('pss "/V1/PLUS") 0 2e-10 " ") * VAR("VDD"))` (in place of the ADE output `integ(itime('pss "/V1/PLUS") 0 2e-10 " ")`) |
| `kickback` | V | `peakToPeak(((vtime('pss "/VINP") + vtime('pss "/VINN")) / 2))` |
| `tdel` | s | `cross((vtime('pss "/DCMPP") + vtime('pss "/DCMPN")) 0.45 1 "rising" nil nil nil)` |

`VAR("x")` is the value of x in the conditions of the run, which the run writes into `<results>/conditions.json`.

Outputs of the test that are not metrics here:

- `(average(average(clip(getData("/V1/PLUS" ?result "tran") 1e-10 3e-10 ?interpolate nil))) * 2e-10)`: needs the analysis tran, which the test does not run
- `average(int((value(VT("/DCMPP") 2e-10) + 0.45)))`: needs the analysis tran, which the test does not run
- `int((value(VT("/DCMPP") 2e-10) + 0.45))`: needs the analysis tran, which the test does not run
