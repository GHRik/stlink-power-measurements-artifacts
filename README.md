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

Replace the path with any capture-session directory under `data/`. The command may refresh report and plot files inside that session. Run it on a copy if you need to preserve the checked-in outputs unchanged.

## Browse the captures in the desktop GUI

The GUI reads saved result folders from the `results/` directory in the software repository. Copy the seven capture-session folders from this repository's `data/` directory into `stlink-power-measurements/results/`. The saved `comparison_...` folder contains comparison exports, not a capture session, and is not needed for the GUI gallery.

From this repository's root, run:

```powershell
$results = ".\stlink-power-measurements\results"
New-Item -ItemType Directory -Force -Path $results | Out-Null
Get-ChildItem .\data -Directory |
  Where-Object { $_.Name -ne "comparison_20261217_182736_188637" } |
  Copy-Item -Destination $results -Recurse -Force
```

Then install and launch the GUI from the submodule:

```powershell
cd .\stlink-power-measurements
python -m pip install -e ".[gui]"
stlink-gui
```

The seven sessions will appear in the Results gallery. To compare the Pico 2 W conditions, select their result cards and use the GUI's comparison control.

## Data integrity and publication

The capture folders are copied from the original `C:\Users\P50\Desktop\XD` directory with their contents unchanged. Their `session_config.json` and per-repeat `metadata.json` files document the settings and instrument responses. The comparison directory records the five Pico 2 W conditions and their selected runs.

This public repository does not yet assign a separate license to the dataset. Add a data license if you intend to grant reuse rights. The copied metadata includes the STLINK-V3PWR device identifier and original host serial-port label. No archival DOI has been minted for this repository yet.



