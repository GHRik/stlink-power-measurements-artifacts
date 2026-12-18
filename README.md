# STLINK Power Measurements: Reproducibility Data

Raw measurement sessions and comparison outputs for the experiments reported in the accompanying paper. This repository keeps the original session directory names and files so that the published summaries can be inspected and regenerated with the measurement software.

## Contents

- `data/` contains seven STLINK-V3PWR capture sessions and one saved comparison. The raw sample CSVs, binary streams, per-run metadata, session configuration, and generated plots/statistics are retained.
- `stlink-power-measurements/` is a Git submodule of the open-source measurement software, pinned by this repository to commit `d210afd34962f029db72bc03c851636fd502a5bd`.
- [`data/README.md`](data/README.md) maps the original session names to the experiments and lists the capture settings.
- [`data/SHA256SUMS.csv`](data/SHA256SUMS.csv) contains SHA-256 checksums and byte sizes for every copied source file.

The NodeMCU V3 dataset is distributed separately at [Zenodo DOI 10.5281/zenodo.24862301](https://doi.org/10.5281/zenodo.24862301); it is not part of the `XD` data folder copied here.

## Reanalyze a session

Requirements: Python 3.10 or later and Git. Clone this repository with its submodule:

```powershell
git clone --recurse-submodules <repository-url>
cd stlink-power-measurements-artifacts
```

Install the CLI from the pinned submodule:

```powershell
py -m venv .venv
.\.venv\Scripts\Activate.ps1
python -m pip install -e "./stlink-power-measurements[cli]"
```

Rebuild a session report from its saved samples without connecting to an STLINK-V3PWR. For example:

```powershell
stlink-measure analyze --root "data/XS_TurnOff_A1_relay3_20261217_161539_024593"
```

Replace the path with any capture-session directory under `data/`. The command may refresh report and plot files inside that session. Run it on a copy if you need to preserve the checked-in outputs unchanged. The saved comparison directory contains the comparison inputs and outputs; use the desktop GUI's comparison view to inspect or recreate a comparison.

## Data integrity and publication

The capture folders are copied from the original `C:\Users\P50\Desktop\XD` directory with their contents unchanged. Their `session_config.json` and per-repeat `metadata.json` files document the settings and instrument responses. The comparison directory records the five Pico 2 W conditions and their selected runs.

Before public release, choose and add an explicit license for the dataset. The copied metadata also contains the STLINK-V3PWR device identifier and the original host serial-port label. Review whether to retain or redact those identifiers in a public release. No DOI has been minted for this repository yet.


