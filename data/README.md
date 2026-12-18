# Data directory

This directory preserves the original folder names from the experiment-data collection. Each capture session includes ten `repeat_NNN` subdirectories and session-level metadata, statistics, and plots. Per-repeat data includes `samples.csv`, `stream.bin`, `metadata.json`, `analysis.json`, and run plots.

| Original folder | Experiment represented |
| --- | --- |
| `Automation_150Ohm_relay3_20261217_171651_679437` | 150 ohm fixed-load measurement through the automated Numato relay path, channel 3. |
| `Ref_150Ohm_relay3_20261217_170810_271272` | 150 ohm fixed-load direct reference measurement. |
| `Ref__relay3_20261217_165751_394182` | Raspberry Pi Pico 2 W direct reference condition (S1). |
| `XS_TurnOff_A1_relay3_20261217_161539_024593` | Pico 2 W A1: Yepkit hub connected, port off (S5). |
| `XS_TurnOff_A1_relay3_20261217_162250_968418` | Pico 2 W B: USB cable disconnected (S4). |
| `XS_TurnOff_A1_relay3_20261217_162945_798354` | Pico 2 W A2: hub reconnected, port off (S3). |
| `XS_TurnOff_A1_izo_relay3_20261217_163750_154949` | Pico 2 W automated path with ADuM3160 isolation (S2). |
| `comparison_20261217_182736_188637` | Saved five-condition Pico 2 W A–B–A, isolation, and direct-reference comparison (S5 through S1). |

Capture sessions used 3.3 V, 10 kHz, ten 5 s runs, a 3 ms trigger delay, and a 3 min warm-up, as recorded in the session configuration and run metadata. These settings describe the listed captures; refer to the metadata for each run as the source of record.

The comparison's `summary.json` stores the selected condition names, repeat-level means, sample SDs, and energy estimates. `view.json` stores its plot limits. The PNG and SVG files are rendered views of the saved analysis.


SHA256SUMS.csv lists a SHA-256 checksum and byte size for each source file copied from C:\Users\P50\Desktop\XD. The manifest does not include itself.

