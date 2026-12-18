# Experimental Data and Reproduction Guide

This repository provides the measurement data and software needed to inspect and reproduce the experiments reported in **“An Open-Source Low-Cost Testbed for Evaluating USB Ground Effects in Embedded Energy Measurement.”** It accompanies the paper's evaluation of measurement repeatability, relay-path effects, and USB ground coupling in a single-DUT energy-profiling setup.

The repository contains seven capture sessions and one saved comparison for the resistor and Raspberry Pi Pico 2 W experiments. Each session includes repeated measurements, raw samples, instrument metadata, and generated reports. The NodeMCU V3 measurements are available separately from [Zenodo](https://doi.org/10.5281/zenodo.24862301).

## Repository contents

- [`data/`](data/) contains the capture sessions and the saved Pico 2 W comparison. See [`data/README.md`](data/README.md) for a guide to each folder.
- [`data/SHA256SUMS.csv`](data/SHA256SUMS.csv) lists the SHA-256 checksum and size of each supplied data file.
- [`stlink-power-measurements/`](stlink-power-measurements/) is the measurement software, included as a Git submodule at a fixed commit.

## Open the results in the desktop GUI

### 1. Download the repository and software

Install [Git](https://git-scm.com/) and [Python 3.10 or later](https://www.python.org/downloads/). Clone this repository with its submodule so the measurement software is downloaded too:

```console
git clone --recurse-submodules https://github.com/GHRik/stlink-power-measurements-artifacts.git
cd stlink-power-measurements-artifacts
```

### 2. Install the GUI

Create a Python virtual environment and activate it. In PowerShell on Windows:

```powershell
py -m venv .venv
.\.venv\Scripts\Activate.ps1
```

On macOS or Linux:

```sh
python3 -m venv .venv
source .venv/bin/activate
```

Install the GUI and its dependencies from the included software repository:

```console
python -m pip install -e "./stlink-power-measurements[gui]"
```

### 3. Copy the capture sessions to the software's results folder

The GUI finds saved measurements under `stlink-power-measurements/results/`. Copy the seven capture-session folders from `data/` there. The saved `comparison_...` folder contains comparison exports, so it does not need to be copied for the GUI to display the individual sessions.

On Windows, run this from the artifact repository's root directory:

```powershell
$results = ".\stlink-power-measurements\results"
New-Item -ItemType Directory -Force -Path $results | Out-Null
Get-ChildItem .\data -Directory |
  Where-Object { $_.Name -ne "comparison_20261217_182736_188637" } |
  Copy-Item -Destination $results -Recurse -Force
```

On macOS or Linux, run:

```sh
mkdir -p stlink-power-measurements/results
for session in data/*/; do
  case "$session" in data/comparison_*) continue ;; esac
  cp -R "${session%/}" stlink-power-measurements/results/
done
```

### 4. Launch the GUI and compare sessions

Launch the GUI from the software repository:

```console
cd stlink-power-measurements
stlink-gui
```

The copied measurement sessions appear in the **Results** gallery. Select the Pico 2 W sessions you want to compare and use **Compare selected**. The saved five-condition comparison is also preserved in `data/comparison_20261217_182736_188637/` for reference.

## Reanalyze saved measurements from the command line

The CLI can regenerate a report from saved samples without connecting to an STLINK-V3PWR. From the artifact repository's root, run:

```console
stlink-measure analyze --root "data/XS_TurnOff_A1_relay3_20261217_161539_024593"
```

Replace the example folder with another capture-session folder under `data/`. The command may update report and plot files in that folder. To preserve the supplied reports, first make a copy of the session.

## Measurement files and settings

The capture settings are recorded in each session's `session_config.json` and each repeat's `metadata.json`. The sessions use 3.3 V, 10 kHz sampling, ten 5 s runs, a 3 ms trigger delay, and a 3 min warm-up. Consult the per-run metadata when reproducing or interpreting a measurement.

The repository does not currently provide a separate data license or an archival DOI. The code remains available in the linked software repository under its own license.

