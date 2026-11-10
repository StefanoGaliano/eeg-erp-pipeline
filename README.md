# eegunify: any EEG file to ERPs, in one pipeline

[![CI](https://github.com/StefanoGaliano/eeg-erp-pipeline/actions/workflows/ci.yml/badge.svg)](https://github.com/StefanoGaliano/eeg-erp-pipeline/actions/workflows/ci.yml)
[![Integration](https://github.com/StefanoGaliano/eeg-erp-pipeline/actions/workflows/integration.yml/badge.svg)](https://github.com/StefanoGaliano/eeg-erp-pipeline/actions/workflows/integration.yml)
![Python](https://img.shields.io/badge/python-3.11%20%7C%203.12%20%7C%203.13-blue)
![License](https://img.shields.io/badge/license-MIT-green)

Every EEG system stores channels, units, references and triggers its own way. **eegunify reads
them all, converts each recording into one standard form (BIDS-EEG), and runs the same ERP
pipeline on it**, from raw file to grand averages and statistics. One YAML file describes a
dataset; the same file reproduces every result.

- **Reads:** BioSemi, Brain Products, EGI, ANT, Neuroscan, g.tec, OpenBCI, LSL/XDF, EEGLAB and more
  ([formats](docs/formats.md)).
- **Checks:** every conversion is validated and comes with a QA report; bad files are refused, not guessed.
- **Analyses:** filtering, ICA, epochs, ERPs, component measures and group statistics, focused on
  visual ERPs (VEP, P1/N1, N170, P3, N2pc).
- **Use it your way:** command line, a point-and-click app, or MATLAB (EEGLAB, FieldTrip, ERPLAB).

![ERP CORE N170 through the eegunify ERP stages](docs/img/erpcore_n170_erp.png)

*ERP CORE N170, sub-015: faces evoke a larger negativity than cars at PO8. The figure is the
pipeline's own output.*

## How it works

```mermaid
flowchart LR
    A["Raw file<br/>(any format)"] --> B["convert<br/>→ BIDS-EEG + QA"]
    B --> C["preproc<br/>filter, bad channels,<br/>reference"]
    C --> D["ica<br/>remove blinks<br/>(ICLabel)"]
    D --> E["epochs<br/>cut + reject"]
    E --> F["erp<br/>averages +<br/>measures"]
    F --> G["group<br/>grand averages +<br/>statistics"]
```

1. **convert** reads the file, names channels in the 10-05 system, maps trigger codes to
   conditions and writes BIDS-EEG in µV. The raw data are never filtered or changed here.
2. **preproc** filters, finds bad channels and re-references.
3. **ica** removes artefact components such as blinks (ICLabel plus an EOG vote).
4. **epochs** cuts trials and rejects artefacts with ERPLAB's rules.
5. **erp** averages conditions, builds difference waves and measures components (mean amplitude,
   peak, fractional-area latency) from a built-in component library.
6. **group** computes grand averages, paired tests, effect sizes and cluster permutation tests, and
   compares them with published values.

Every stage is cached: change one setting and only the stages after it run again.

## Install

```bash
git clone https://github.com/StefanoGaliano/eeg-erp-pipeline.git
cd eeg-erp-pipeline
conda env create -f environment.yml && conda activate eegunify
```

## Try it in 5 minutes (ERP CORE N170)

```bash
eegunify fetch erpcore -s 015 --dest sourcedata/erpcore    # 1. download one subject (~80 MB)
eegunify convert code/configs/erpcore_n170.yaml -s 015     # 2. → rawdata/ (BIDS) + QA report
eegunify erp run code/configs/erpcore_n170.yaml -s 015      # 3. preproc → ica → epochs → erp
python code/scripts/erp_preview.py                          # 4. the figure above
```

Result (`measures.tsv`, N170 window 110–150 ms at PO8; 13 of 320 epochs rejected):

| wave | measure | value | trials |
|---|---|---|---|
| face − car | mean amplitude | −1.22 µV | 77 |
| face − car | 50 % area latency | 144.5 ms | 77 |
| face | mean amplitude | 4.42 µV | 77 |
| car | mean amplitude | 5.64 µV | 78 |

## Use it on your own data

```bash
eegunify inspect sourcedata/study/sub-01/eeg/sub-01_task-faces_eeg.bdf   # 1. what is in the file?
eegunify config init <that file> --out code/configs/study.yaml          # 2. draft a config
#                                                                         3. edit the YAML: event codes → conditions
eegunify convert code/configs/study.yaml                                # 4. BIDS + QA for every subject
eegunify erp run code/configs/study.yaml                                # 5. the ERP stages
eegunify erp status code/configs/study.yaml                             #    which subject is at which stage
```

Every config key is documented in [config_reference.md](docs/config_reference.md).

### Prefer clicking? Use the app

```bash
eegunify app
```

Eight pages walk through the same steps: **Inspect → Configure → Convert + QA → Preprocess → ICA
review → Epochs → Components → Group**. Each page shows its effect on the data (spectra before and
after, ICA decisions, rejected epochs, ERPs), and every choice is saved as a config key, so the
YAML reproduces the run from the command line.

![The Components page: moving the N170 window writes an override of the preset](docs/img/app_components.gif)

### MATLAB users

- `eegunify export <config> --to eeglab` writes `.set` files.
- `matlab/load_canonical.m` loads a converted recording into EEGLAB or FieldTrip.
- `matlab/+eegunify/` runs conversion and a short ERP chain natively in MATLAB from the same config,
  and matches Python (N170 amplitude within 0.004 µV).

## What you get

| Folder | Contents |
|---|---|
| `rawdata/` | the BIDS-EEG dataset: data in µV, 10-05 channel names, `events.tsv` with the **original trigger codes** next to condition names |
| `derivatives/eegunify-qa/` | an HTML + JSON QA report per recording and a `summary.tsv` |
| `derivatives/eegunify-<stage>/` | the output of each ERP stage, with its provenance |

The rules every converted recording follows are in [canonical_contract.md](docs/canonical_contract.md):
data exactly as recorded, online reference recorded but never changed, bad channels marked (not
removed), and the sha256 of every source file. Source files are never modified.

## Why trust it

- **It reproduces published results.** On the 40-subject ERP CORE N170, face − car at PO8 is
  −3.31 µV against ERP CORE's −3.37 µV, with the default recipe (38 subjects) and with ERP CORE's
  own per-subject parameters (37 subjects; d_z −1.22 vs −1.24). On the five subjects of the ERP
  CORE BIDS archive, ERP CORE's own choices put every compared subject of the N170, P3 and N2pc
  within tolerance ([details](docs/validation_erp.md)).
- **It matches the reference tools.** All 640 ERP CORE N170 event codes match ERP CORE's own
  `events.tsv` (onsets within 0.05 ms); ERPLAB rejects the same epochs and measures the same
  amplitudes (|Δ| < 10⁻⁶ µV); the same recording exported in two formats gives identical data.
- **It works on data it has never seen.** Of 21 open datasets run with automatically drafted
  configs, 19 convert; the 2 refused have real defects in their files
  ([results](docs/validation_results.md)).
- **It refuses rather than guesses:** µV stored as V is refused with the fix suggested, and a
  dropped trigger leaves one trial unmatched instead of shifting the rest.
- **It is tested:** CI on Linux, macOS and Windows (Python 3.11–3.13), strict typing and ~390 tests,
  with a regression test for every bug found on real data.

![ERP CORE N170, P3 and N2pc grand averages](docs/img/erpcore_grand_average.png)

*Grand-average difference waves (blue) and every included subject (grey) for the five subjects of
the ERP CORE BIDS archive; shaded: measurement window.*

## Documentation

| Doc | What it covers |
|---|---|
| [formats.md](docs/formats.md) | supported formats, where events come from, how each is tested |
| [config_reference.md](docs/config_reference.md) | every config key (generated from the schema) |
| [canonical_contract.md](docs/canonical_contract.md) | what later stages can rely on |
| [validation_erp.md](docs/validation_erp.md) | ERP CORE reproduction, per subject and component |
| [validation_datasets.md](docs/validation_datasets.md) / [validation_results.md](docs/validation_results.md) | the 40-dataset test bed and its results |
| [BLUEPRINT.md](docs/BLUEPRINT.md) / [BLUEPRINT_PHASES.md](docs/BLUEPRINT_PHASES.md) | architecture, decisions and milestones |
| [CHANGELOG.md](CHANGELOG.md) | release history |

## Repository layout

| Folder | Contents |
|---|---|
| `src/eegunify/` | the Python package (`readers/`, `events/`, `channels/`, `qa/`, `erp/`, `app/`) |
| `code/configs/` | ready-made dataset configs (ERP CORE N170, P3, N2pc, VEP; validation catalog) |
| `code/scripts/` | scripts that make the figures above |
| `matlab/` | the MATLAB package, loaders and cross-checks |
| `tests/` | unit, synthetic round-trip, real-data (`pytest -m realdata`) and MATLAB tests |

## Status

Complete and stable: every planned milestone is done (v0.9.2, 2026-11-02; bug-fix release 0.9.3).
The project now receives bug fixes only.

## License and citation

Code: MIT. Documentation: CC-BY-4.0. ERP CORE data: CC-BY-4.0 (Kappenman et al., 2021,
*NeuroImage* 225, 117465). To cite eegunify, see [CITATION.cff](CITATION.cff).
