# Sentinel-3A orbit prediction with SGP4

**How much does a satellite’s predicted position change when its orbital data is a week old instead of six hours old?**

This project will measure how the age of a two-line element set (TLE) affects position estimates for Sentinel-3A (NORAD ID 41335). The goal is to help a mission analyst decide when to refresh orbital data for a given accuracy requirement.

> **Current status — data preparation.** The [monthly coverage table](data/monthly_coverage.csv), [input files and checksums](data/README.md) and [research references](papers/README.md) are available. The propagation code, plots and accuracy results are pending. An independent reference orbit is still needed to measure prediction error.

## Problem statement

A TLE describes a satellite’s orbit at a specific reference time, called its **epoch**. Simplified General Perturbations 4 (SGP4) uses those elements to estimate the satellite’s position and velocity at another time.

Suppose a ground station is planning for a satellite pass at noon UTC on Friday. One TLE has an epoch of Friday at 06:00 UTC, and another has an epoch of noon the previous Friday. Both can predict the satellite’s position at noon UTC on Friday. Which prediction is closer to the satellite’s actual position, and by how many kilometres?

The study will repeat this comparison across many timestamps. A satellite manoeuvre between the TLE epoch and the prediction time can also change the orbit, so the analysis will flag those cases separately.

## Available data

The [Shorten et al. benchmark](https://github.com/dpshorten/TLE_observation_benchmark_dataset/tree/5ea648955cc65dddd355f167ba1b51cff6cb8648) provides both historical inputs. The table below gives the first and last months with recorded entries. Gaps can occur within those ranges.

| Input | Records | First month | Last month | Purpose |
|---|---:|---|---|---|
| Sentinel-3A TLEs | 2,387 | Mar 2016 | Sep 2022 | Predict position and velocity |
| Manoeuvre timestamps | 64 | Feb 2016 | Oct 2022 | Identify predictions that span an orbit change |

### Get the data

1. Clone the repository and open the project directory.

   ```bash
   git clone https://github.com/Chandu-08/sgp4-tle-accuracy.git
   cd sgp4-tle-accuracy
   ```

2. Follow the [download links](data/README.md) and save both files in `data/raw/` with their original names. Git ignores local raw files.
3. From the project root in Linux or Git Bash, verify both downloads.

   ```bash
   sha256sum -c data/SHA256SUMS
   ```

   Both files should report `OK`. If a check fails, download the original file again without editing its spacing or line endings.

## Planned experiment

1. **Select a study period.** Find 30 days of overlapping TLE and reference data, plus seven earlier days of TLE history.
2. **Check the implementation.** Compare SGP4 output at two times against a published near-Earth test case from [Vallado et al.](https://celestrak.org/publications/AIAA/2006-6753/).
3. **Match predictions by time.** For each hourly reference sample, select earlier TLEs closest to **6, 24, 48, 72 and 168 hours** old, within six hours of each target. Calculate actual age from the epoch and record missing matches.
4. **Propagate and compare.** Predict each position at the same reference time. Convert positions to a common coordinate frame and units before measuring their three-dimensional distance in kilometres.
5. **Summarize by age.** Use the same comparison times across all age groups and exclude intervals containing known manoeuvres from the main comparison. Report the sample count, median, root mean square error (RMSE) and 95th percentile for each age group.

### How to interpret the results

| Comparison | What it tells us |
|---|---|
| SGP4 prediction against an independently estimated orbit | Position error relative to that reference |
| Older TLE against a newer TLE at the same time | How far the predictions disagree. Either prediction could be wrong. |

The benchmark describes orbit estimates derived from DORIS tracking data. The Sentinel-3A reference file has yet to be obtained and verified. Until then, the project can study **TLE disagreement** only. A refresh interval based on absolute accuracy would require independent validation.

## Planned outputs

- A 24-hour orbit plot and ground track sampled every 60 seconds, with altitude and speed over time.
- A chart of position error or TLE disagreement versus age, with sample counts and excluded intervals.
- A short report explaining what the results support for Sentinel-3A during the selected period.

## Repository guide

| Location | Contents |
|---|---|
| [data/](data/) | Monthly counts, checksums and instructions for obtaining the historical files |
| [papers/](papers/) | Three research papers with reading notes and full-text links |
| [src/](src/) and [notebooks/](notebooks/) | Reserved for the Python implementation and exploratory analysis |
| [tests/](tests/) | Reserved for SGP4 verification and coordinate checks |
| [reports/figures/](reports/figures/) | Reserved for plots |

For a first read, start with [Kovář et al., Figure 5](https://pmc.ncbi.nlm.nih.gov/articles/PMC9030488/). It shows how the authors used onboard GPS measurements to evaluate TLE-based position predictions for the Lucky 7 CubeSat.
