# Liberty startup benchmark

A reproducible comparison of Open Liberty startup on Java 25. The benchmark measures elapsed time from process start until the runtime is ready and a functional REST endpoint succeeds. This repository contains the latest completed matrix, its measured-run evidence, the measurement contract, and a static report. [Leer en español](README.es.md).

## Java 25 matrix status

The matched matrix completed **30 accepted measurements per runtime**, after 10 warmups excluded from the aggregate. Open Liberty 26.0.0.11 reached functional API availability at **19,472 ms p50 / 20,442 ms p95** with IBM Semeru/OpenJ9 25.0.5.10, and **19,889 ms / 20,602 ms** with Eclipse Temurin/HotSpot 25.0.5.1.

In this workload, the OpenJ9 functional median was 417 ms (2.1%) lower than HotSpot; its p95 was 160 ms (0.8%) lower. The gap is small and workload-specific, not a universal JVM ranking.

:::important Historical values are not a Java upgrade experiment
The previously published batch mixed OpenJ9 21 with HotSpot 25. Its reported gap cannot establish a causal Java 21-to-25 improvement: the batches were not a controlled cross-version experiment. Compare the latest Java 25 runtimes as a matched pair; do not attribute cross-batch changes to Java version alone.
:::

## Report and evidence

- [Detailed HTML benchmark report (English)](https://olopezr.github.io/liberty-startup-benchmark/index.html)
- [Detailed HTML benchmark report (Español)](https://olopezr.github.io/liberty-startup-benchmark/index.es.html)
- [Measured-run JSONL](results/java25-matched-2026-12-23.jsonl): 60 records, 30 per runtime; warmups excluded.
- [SHA-256 of the evidence](#evidence-integrity): `6808df0ba02f321cf1700c39395ff48e2c5c98ca9772791a9c9bacb14b64a3a6`

The report and repository intentionally omit identification, inventory, and utilization data for the measurement host.

## Measurement contract

Each measurement records process start, HTTP readiness, and functional response timestamps. A run is accepted only when:

1. The readiness probe returns HTTP 200 with valid JSON.
2. The functional REST probe returns HTTP 200 with valid JSON.
3. The run status and scenario validation indicate success.
4. The timestamps are present and ordered: process start, readiness, then functional response.

The published matrix used 10 warmups followed by 30 interleaved measurements per scenario. Warmups are excluded from reported percentiles. The same application artifact, Liberty configuration, endpoints, runtime image composition, and resource limits were used for both scenarios. Input hashes are included in the evidence to identify the tested application and configuration.

## Scenarios

| ID | Runtime | Purpose |
|---|---|---|
| `oj-base` | IBM Semeru / OpenJ9 25.0.5.10 | Conventional startup baseline |
| `hs-base` | Eclipse Temurin / HotSpot 25.0.5.1 | Conventional startup baseline |

This matrix covers conventional startup only. It does not report Shared Classes Cache, InstantOn, AOT, sustained throughput, or scalability measurements.

## Measurement process

1. Prepare a compatible native Linux environment and pin runtime images by digest.
2. Build one application artifact and Liberty configuration; keep them identical across scenarios.
3. Validate runtime images and verify the application using readiness and functional smoke probes.
4. Run 10 warmups per scenario and exclude these runs from aggregation.
5. Alternate scenario order across 30 measured rounds.
6. Record timestamps for process start, readiness, and functional availability. Retain only runs that pass both HTTP/JSON probes and scenario acceptance checks.
7. Calculate p50 and p95 over accepted measurements sorted by elapsed time, using index `floor((n − 1) × percentile)`.
8. Publish the sample count, exact runtime versions, input hashes, evidence, and limitations alongside the summary.

The benchmark measures time to successful readiness and functional REST availability; it is not a throughput benchmark. For operational decisions, repeat the comparison under stable conditions and with the intended application workload.

## Evidence integrity

```bash
sha256sum -c <(printf '%s  %s\n' '6808df0ba02f321cf1700c39395ff48e2c5c98ca9772791a9c9bacb14b64a3a6' 'results/java25-matched-2026-12-23.jsonl')
jq -s 'group_by(.scenario) | map({scenario: .[0].scenario, runs: length, accepted: map(select(.status == "success" and .optimization.accepted == true)) | length})' \
  results/java25-matched-2026-12-23.jsonl
```

Expected: the SHA-256 above and 30 accepted records for each scenario.
