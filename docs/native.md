# Native execution and resource reporting

Current setup: **blocked-platform-emulation**. The public Ubuntu 22.04 package installs with `libgomp1`; under local ARM emulation `wise --sysinfo` reports zero logical cores and the adapted offline demo crashes. A native x86_64 environment is required for the next check. No successful WISE simulation is claimed.

```sh
python automation/run_native.py --status
```
When a reviewed case and engine are available:

```sh
python automation/run_native.py --engine-root /path/to/pinned-engine --output results/native-001
```

The model-owned entry point uses administration's reviewed `automation/measure_native.py`
(`BURNAMENT_ADMIN_ROOT` can select that checkout). It records engine/executable/input
identities, wall and local process-tree CPU seconds, peak process RSS, declared
parameter dimensions and logical dataset/version counts. It preserves nonzero exits,
timeouts and missing expected outputs. Unknown effective defaults, GPU/remote costs,
training/preparation costs and transferred bytes remain unknown. Staged input size is
not the same as network transfer. Native runs are local ignored artifacts.

A successful smoke run does not establish model accuracy, a historical reconstruction
or eligibility for a leaderboard. `wise` remains unranked until native outputs are
converted with a reviewed observation operator, accepted by administration and scored
on a locked matched analytics campaign. Smoke cases are different workloads and
must not be ranked against each other by their raw timing.

Report a reviewed run's `accounting` under `manifest.parameters.accounting` before
normalization/receipt creation; never alter an accepted bundle. The
[analytics accounting policy](https://burnament.github.io/analytics/efficiency/)
defines separate simplicity, compute, data and predictive skill-yield boards.
Declared-only command-line/namelist inventories cannot earn an effective-parameter
rank. Review and complete the defaults/learned-parameter inventory first.

Use [data_supply](https://burnament.github.io/data_supply/) for bounded common
inputs and source receipts. Keep future FIRED geometry and completed-fire VASE
properties in evaluation, apart from predictive inputs.

The public/official build needs a compatible platform, native configuration and a small verified case before this entry point can execute it. Readiness stays incomplete; no invented native outputs or parameter counts are supplied.

## Isolated public-package setup

Build `containers/native/Dockerfile`. The package SHA-256 observed during this setup is `73fc9e16b25d17b1034f4fda54f7c8d3e6285e53daaab23be66fb66ac6104382`; this is an observed digest, not a publisher signature. The official demo was staged only in ignored `.local/`; its MQTT configuration was removed and every execution used `--network none`. No broker was contacted. The failed run is retained locally and stays unranked. The package source is AGPL-3.0; see the admin license dossier for unresolved component and deployment review.
