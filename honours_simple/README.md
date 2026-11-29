# honours_simple

This folder holds the code for my Economics Honours thesis, *When Does Cheaper Search Raise Employment? Distance and Job Availability in an Agent-Based Model*. The thesis describes the model (Section 3) and the results (Section 5). This file only explains how to run the code and where each result in the thesis comes from.

The thesis uses this folder, `tests/test_honours_simple.py` and the four `results/honours_simple*` folders listed below.

## Set up

The code needs Python 3.12 or later and four packages. Clone the repository with git rather than downloading a ZIP file, because each run records the git commit it came from and stops if there is no git history.

```
git clone --branch honours-simple-model https://github.com/Aakashanil67/spatial-labour-trap.git
cd spatial-labour-trap
python -m pip install numpy==2.5.2 pandas==3.0.5 matplotlib==3.11.1 pytest==9.1.1
```
## Check the code

Run all commands from the repository root.

```
python -m pytest tests/test_honours_simple.py -q
```

The 15 tests include the check against the urn-ball formula in Section 3.3 of the thesis.

## Reproduce the results

Each command runs the four scenarios with 30 seeds and takes about ten seconds.

| Command | Output folder | Used in the thesis |
|---|---|---|
| `python -m honours_simple.run --output results/honours_simple` | `results/honours_simple` | Sections 5.1 to 5.3, Tables 5.1 to 5.3, Figures 5.1 to 5.3 |
| `python -m honours_simple.run --allowance 4 --no-figures --output results/honours_simple_allowance4` | `results/honours_simple_allowance4` | Section 5.4, Table 5.4 |
| `python -m honours_simple.run --separation 0.1 --no-figures --output results/honours_simple_separation010` | `results/honours_simple_separation010` | Section 5.5, Table 5.5 |
| `python -m honours_simple.run --separation 0.2 --no-figures --output results/honours_simple_separation020` | `results/honours_simple_separation020` | Section 5.5, Table 5.5 |

The output folders already hold the results reported in the thesis. The runs use fixed seeds, so rerunning a command gives the same numbers. Only `manifest.json` changes, because it records the command and commit of the new run. To keep the committed files untouched, give `--output` a new folder and compare its `summary.csv` with the committed one.

## What each run writes

- `summary.csv`: one row per scenario, with the means and the 10th and 90th percentiles reported in the thesis tables.
- `run_summary.csv`: one row per scenario and seed, averaged over periods 91 to 120.
- `periods.csv`: every period of every run.
- `manifest.json`: the parameters, seeds, command and git commit of the run.
- `fig1_employment_paths.png`, `fig2_employment_by_group.png` and `fig3_applications_by_group.png`: Figures 5.1, 5.2 and 5.3, written by the baseline run only.

## Where things are in the code

- `model.py` holds the parameters (the `Params` class, whose defaults are the baseline values in Table 3.1), the application limits and the matching and separation steps.
- `run.py` defines the four scenarios, runs the seeds, averages the results and writes the files above. `--allowance` and `--separation` change those two parameters in all four scenarios.
- `tests/test_honours_simple.py` holds the tests.
