# Tests of lb-trangate from the Maestro view ZIC_ADC/_tb_LB_trangate

The Maestro view `ZIC_ADC/_tb_LB_trangate`, exported by toa-virtuoso 0.1.1 as a test plan: each test is a testbench and a config, each corner a config (a corner group split by its values into `<corner>_<k>`), the nominal corner the config `nom`, each value of a global sweep a config `<variable>_<k>`; one row per test, the corners on the right so that their variables win as in Maestro.

| Maestro test | Config | Testbench |
|---|---|---|
| `ZIC_ADC__tb_LB_trangate_1` | `tb_LB_trangate_1` | `lb-trangate/tb-lb-trangate-1.g1` |
