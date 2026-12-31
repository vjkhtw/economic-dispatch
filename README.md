# Economic Dispatch

Economic dispatch (ED) in Python: meet demand at minimum generation cost, within generator limits.

## Contents

`economic-dispatch.ipynb` covers:

- ED formulation (Lagrangian, KKT conditions) for quadratic and linear costs
- NumPy implementation: lambda iteration (quadratic costs) and merit-order dispatch (linear costs)
- A Pyomo + HiGHS implementation, compared with the methods above

Test cases: a 3-generator example, IEEE 30-bus and PJM 5-bus generator data. All are single-node: network constraints and losses are not modelled.

## How to run

**Kaggle or Colab.** Upload the notebook and run it as is. The first cells install the dependencies (`pip install ...`). On Kaggle, turn on internet access first.

**Locally.** Install the dependencies and open the notebook:

```bash
pip install numpy pyomo highspy jupyter
jupyter notebook economic-dispatch.ipynb
```
When running locally, comment out the dependency-install cells at the top of each notebook so the packages are not installed twice.

## Credits

- The quadratic dispatch code and the 3-generator example are adapted, with modifications, from [Economic dispatch in Python](https://openflux.eu/learn/guides/economic-dispatch-python) by OpenFlux contributors, licensed under [CC BY 4.0](https://creativecommons.org/licenses/by/4.0/).
- IEEE 30-bus and PJM 5-bus data are from [PGLib-OPF](https://github.com/power-grid-lib/pglib-opf).

The remaining work is my own.
