# Data directory guide

Archived snapshot: [Zenodo DOI 10.5281/zenodo.25381169](https://doi.org/10.5281/zenodo.25381169).

This folder contains the measurements used for the fixed-load relay-path comparison and the Raspberry Pi Pico 2 W USB-ground experiment. Original session folder names are retained to match the saved metadata and plots.

## Capture sessions and comparison

| Folder | Experiment and condition |
| --- | --- |
| `Ref_150Ohm_relay3_20261217_170810_271272` | 150 ohm fixed-load direct reference. |
| `Automation_150Ohm_relay3_20261217_171651_679437` | 150 ohm fixed-load measurement through Numato relay channel 3. |
| `XS_TurnOff_A1_relay3_20261217_161539_024593` | Pico 2 W A1: Yepkit hub connected, hub port off. |
| `XS_TurnOff_A1_relay3_20261217_162250_968418` | Pico 2 W B: USB cable disconnected. |
| `XS_TurnOff_A1_relay3_20261217_162945_798354` | Pico 2 W A2: hub reconnected, hub port off. |
| `XS_TurnOff_A1_izo_relay3_20261217_163750_154949` | Pico 2 W with ADuM3160 isolation and automated USB path. |
| `Ref__relay3_20261217_165751_394182` | Pico 2 W direct reference. |
| `comparison_20261217_182736_188637` | Saved comparison of the five Pico 2 W conditions above, ordered S5 through S1. |

## Files in a capture session

Each capture session contains ten `repeat_NNN` folders. A repeat includes the acquired samples (`samples.csv` and `stream.bin`), run metadata and instrument command log, analysis output, and current plot. At the session level, configuration, warm-up and excluded-run records accompany summary CSV files and plots.

The capture settings are 3.3 V, 10 kHz, ten 5 s runs, a 3 ms trigger delay, and a 3 min warm-up. The individual `session_config.json` and `repeat_NNN/metadata.json` files are the source of record for each session and run.

The saved comparison folder contains `summary.json` with the selected sessions and repeat-level statistics, `view.json` with plot limits, and PNG/SVG plots of the comparison traces and summary statistics. In the GUI, the same comparison can be recreated by selecting the five Pico 2 W capture sessions in the Results gallery and choosing **Compare selected**.

`SHA256SUMS.csv` lists a SHA-256 checksum and file size for every supplied source data file. It does not include itself.
