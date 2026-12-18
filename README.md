# Analysis Reproduction

[![DOI](https://zenodo.org/badge/DOI/10.5281/zenodo.25381169.svg)](https://doi.org/10.5281/zenodo.25381169)

This repository contains experimental current measurements and the software needed to inspect and reproduce their analysis. The data cover measurement repeatability across firmware states, relay-path effects under a fixed load, and USB-ground effects on a Raspberry Pi Pico 2 W in a single-DUT setup.

The repository contains seven capture sessions and one saved comparison for the fixed-load resistor and Raspberry Pi Pico 2 W experiments. Each capture session includes repeated measurements, raw samples, instrument metadata, and generated reports. The NodeMCU V3 dataset is available separately from [Zenodo](https://doi.org/10.5281/zenodo.24862301).

## Repository contents

- [`data/`](data/) contains the capture sessions and saved Pico 2 W comparison. See [`data/README.md`](data/README.md) for a description of each folder.
- [`data/SHA256SUMS.csv`](data/SHA256SUMS.csv) lists checksums and file sizes for the supplied data files.
- [`CITATION.cff`](CITATION.cff) provides citation metadata for the archived dataset.
- [`stlink-power-measurements/`](stlink-power-measurements/) contains the measurement software as a Git submodule pinned to a specific commit.

## Get the files

Install [Git](https://git-scm.com/) and [Python 3.10 or later](https://www.python.org/downloads/). Clone this repository with its submodule:

```console
git clone --recurse-submodules https://github.com/GHRik/stlink-power-measurements-artifacts.git
cd stlink-power-measurements-artifacts
```

Create and activate a Python virtual environment from the repository root. On Windows PowerShell:

```powershell
py -m venv .venv
.\.venv\Scripts\Activate.ps1
```

On macOS or Linux:

```sh
python3 -m venv .venv
source .venv/bin/activate
```

## Analysis reproduction

Choose one workflow below. Both use the saved measurements and do not require an STLINK-V3PWR to be connected.

<details>
<summary><strong>CLI</strong></summary>

Install the command-line tools from the included software repository. Run this command from the artifact repository's root directory:

```console
python -m pip install -e "./stlink-power-measurements[cli]"
```

Regenerate a report from one capture session's saved samples:

```console
stlink-measure analyze --root "data/XS_TurnOff_A1_relay3_20261217_161539_024593"
```

To analyze a different capture, replace the example folder with another session listed in [`data/README.md`](data/README.md). Analysis can update report and plot files inside the selected session. Make a copy first if you want to keep the supplied outputs unchanged.

</details>

<details>
<summary><strong>GUI</strong></summary>

Install the desktop application and its dependencies from the artifact repository's root directory:

```console
python -m pip install -e "./stlink-power-measurements[gui]"
```

The application looks for saved sessions in `stlink-power-measurements/results/`. Copy the seven capture-session folders from `data/` into that directory. The saved `comparison_...` folder contains comparison exports and is not required for browsing the individual sessions.

On Windows PowerShell:

```powershell
$results = ".\stlink-power-measurements\results"
New-Item -ItemType Directory -Force -Path $results | Out-Null
Get-ChildItem .\data -Directory |
  Where-Object { $_.Name -ne "comparison_20261217_182736_188637" } |
  Copy-Item -Destination $results -Recurse -Force
```

On macOS or Linux:

```sh
mkdir -p stlink-power-measurements/results
for session in data/*/; do
  case "$session" in data/comparison_*) continue ;; esac
  cp -R "${session%/}" stlink-power-measurements/results/
done
```

Launch the GUI from the included software directory:

```console
cd stlink-power-measurements
stlink-gui
```

The capture sessions will appear in the **Results** gallery. Select the Pico 2 W sessions to compare and choose **Compare selected**. The original five-condition comparison is also preserved in `data/comparison_20261217_182736_188637/`.

</details>

## Data and citation

Capture settings are recorded in each session's `session_config.json` and each repeat's `metadata.json`. The sessions use 3.3 V, 10 kHz sampling, ten 5 s runs, a 3 ms trigger delay, and a 3 min warm-up. Consult the per-run metadata when reproducing or interpreting a measurement.

The experimental data and documentation in this repository are licensed under MIT (see [LICENSE](LICENSE)). The software submodule is also MIT-licensed; see its LICENSE.txt. For this dataset and reproduction guide, cite the archived record at [Zenodo DOI 10.5281/zenodo.25381169](https://doi.org/10.5281/zenodo.25381169). The citation metadata is also provided in [`CITATION.cff`](CITATION.cff).


