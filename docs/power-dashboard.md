# Power Dashboard

`dashboards/power.json` (uid `power`, title "Power Usage") tracks fleet
power draw and energy from node_exporter metrics. Three rows: Overview,
CPU, GPU.

## Metric Sources

- CPU power derives from the RAPL energy counters:
  `node_rapl_package_joules_total` (package) and
  `node_rapl_dram_joules_total` (DRAM). These are cumulative joule
  counters, so draw in watts is `rate(...[$__rate_interval])` and energy
  is `increase(...)`.
- GPU power reads `node_hwmon_power_watt` with
  `chip=~".*amdgpu.*|.*0000.*bd.*"`, the AMD hwmon power inputs. This is
  an instantaneous watt gauge, not a counter, so window energy needs
  `integrate()`, not `increase()`.

## Overview Window Stats

Added in #97, shipped in v0.4.44 (the tag manifests pins):

- **Fleet avg power (window)** (unit `watt`): time-averaged CPU package
  plus GPU power over the selected range:
  `avg_over_time(sum(rate(node_rapl_package_joules_total[5m]))[$__range:1m])`
  plus `avg_over_time(sum(node_hwmon_power_watt{...})[$__range:1m])`.
- **Fleet energy (window)** (unit `kWh`): energy consumed over the
  selected range: `sum(increase(node_rapl_package_joules_total[$__range]))`
  plus `integrate(sum(node_hwmon_power_watt{...})[$__range:1m])`, divided
  by 3600000 to convert joules to kWh. The RAPL half is a counter
  increase in joules; the GPU half is the integrated watt series.

The two live totals beside them are
`sum(rate(node_rapl_package_joules_total[$__rate_interval]))` (Fleet
total CPU power) and `sum(node_hwmon_power_watt{...})` (Fleet total GPU
power).

## Per-Node Panels

The CPU row plots package and DRAM power per node as
`sum by (instance) (rate(...))` timeseries; the GPU row plots
`sum by (instance) (node_hwmon_power_watt{...})`.

## Release and Rollout

Edit the JSON, tag a release on merge, then bump the pinned tag in the
consuming `GrafanaDashboard` CR `spec.url` in
[manifests](https://github.com/shikanime-labs/manifests) — the Grafana
operator pulls dashboards from this repo by tag.
