# Public GPU trace and reliability dataset catalog

This catalog lists **35 publicly accessible candidate artifacts** found during our GPU reliability dataset audit. It is a discussion index, not a claim that all 35 are continuous GPU telemetry datasets or contain validated GPU failures. No raw datasets are redistributed here.

The machine-readable catalog is [`datasets.csv`](datasets.csv). It records the source, reported release size, GPU count or scope, time span and cadence, time-series features, error or failure labels, workload information, topology, and the official download or landing page. `NR` means the public source or our audit did not establish a defensible value; it does **not** mean zero. Counts from a paper's study are identified as such and are not presented as the size of the public artifact.

## Reading the catalog

| Field | Meaning |
| --- | --- |
| `artifact_type` | What the public release actually contains: continuous telemetry, sampled windows, event records, workload trace, or aggregates. |
| `release_size` | Published size of the downloadable artifact, when established. Rows, jobs, and metric counts appear in `scale_notes`, not as byte sizes. |
| `gpu_count_or_scope` | Number of GPUs in the released trace or the source study, with the distinction stated when necessary. |
| `time_series_features` | GPU or system measurements in the public release. `None` means no numeric device time series is released; `NR` means not verified. |
| `error_failure_label` | The actual event or outcome definition. XID, job failure, operational incident, anomaly, and confirmed hardware failure are different labels. |
| `workload_information` | Jobs, allocations, requests, tasks, or controlled workloads, if present. This does not imply a safe GPU-level join. |
| `physical_topology` | Available identifiers such as GPU serial, node, slot, rack, or cluster. A logical ID is not automatically a permanent physical identity. |
| `access_scope` | Caveat about what is available publicly, particularly for event-selected and aggregate-only releases. |
