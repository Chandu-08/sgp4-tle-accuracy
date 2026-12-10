# Sentinel-3A · NORAD 41335

The [Shorten et al. benchmark](https://github.com/dpshorten/TLE_observation_benchmark_dataset/tree/5ea648955cc65dddd355f167ba1b51cff6cb8648/processed_files) supplies both inputs. Download the following files into `data/raw/` using their original names. Links point to a fixed revision.

| Download | Records | Coverage by month (UTC) |
|---|---:|---|
| [Sentinel-3A.tle](https://raw.githubusercontent.com/dpshorten/TLE_observation_benchmark_dataset/5ea648955cc65dddd355f167ba1b51cff6cb8648/processed_files/Sentinel-3A.tle) | 2,387 paired records | March 2016 through September 2022 |
| [manoeuvres_Sentinel-3A.yaml](https://raw.githubusercontent.com/dpshorten/TLE_observation_benchmark_dataset/5ea648955cc65dddd355f167ba1b51cff6cb8648/processed_files/manoeuvres_Sentinel-3A.yaml) | 64 timestamps | February 2016 through October 2022 |

Preserve line endings and spaces. From the repository root, run `sha256sum -c data/SHA256SUMS` to verify the downloaded files against the original copies.

[Monthly coverage](monthly_coverage.csv) counts TLE epochs and manoeuvre timestamps by calendar month. A zero means the file has no entries for that month. These counts do not establish completeness.

## Independent reference

The benchmark describes DORIS-derived orbits. The Sentinel-3A reference CSV could not be retrieved at the documented path. The reference folder remains empty. Verify the frame, units, time scale and overlap before comparing positions. Comparing two TLE predictions only measures disagreement.
