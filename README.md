# On CNF encoding for SAT and SMT enumeration

Code for the following papers:

Short version: [On CNF encoding for Disjoint SAT enumeration](https://doi.org/10.4230/LIPIcs.SAT.2023.14)<br/>
Gabriele Masina, Giuseppe Spallitta and Roberto Sebastiani, SAT '23.<br/>
[Code for the short version](https://github.com/masinag/allsat-cnf/releases/tag/SAT23)

Extended version: [On CNF encoding for SAT and SMT enumeration](https://doi.org/10.1613/jair.1.16870)<br/>
Gabriele Masina, Giuseppe Spallitta and Roberto Sebastiani, JAIR.<br/>
[Code for the long version](https://github.com/masinag/allsat-cnf/releases/tag/JAIR25)<br/>

## Zenodo Repositories

- [Source Code](https://doi.org/10.5281/zenodo.14033422)
- [Experimental Results](https://doi.org/10.5281/zenodo.14035595)

## Install

Requires Python >= 3.10.

### Remote installation

If you only want to use the package as a library, you can install it directly from GitHub with the following commands.

```bash
pip install git+https://github.com/masinag/allsat-cnf.git
pysmt-install --msat
```

Then see the `examples/` folder for usage examples.

### Local installation

Otherwise, you can clone the repository and then install the package from it.

```bash
git clone https://github.com/masinag/allsat-cnf.git
cd allsat-cnf
pip install -e .
pysmt-install --msat
```

Then see the `examples/` folder for usage examples.

For development, install the `[dev]` extra:

```bash
pip install -e ".[dev]"
```

## Run examples

E.g., to run the example of the paper:

```bash
python3 examples/example0.py
```

## Run tests

```bash
pytest test/
```

## Run benchmarks

The `[benchmark]` extra and paper benchmarks, including the original WMIPA
EUF encoding, now live on `legacy-benchmarks`. The library on `main` uses
upstream PySMT.
Use a separate worktree and virtual environment for the benchmarks because
`wmibench` installs a PySMT fork.

```bash
git fetch origin
git worktree add ../allsat-cnf-benchmarks legacy-benchmarks
cd ../allsat-cnf-benchmarks
python3 -m venv .venv
source .venv/bin/activate
pip install -e ".[benchmark]"
pysmt-install --msat
```

See `benchmark/README.md` in that worktree for the experiment scripts.
