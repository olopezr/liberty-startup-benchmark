# Liberty startup benchmark

A comparison of Open Liberty startup on Java 21 and Java 25 for five scenarios: `oj-base`, `oj-scc-warm`, `oj-instanton-restore`, `hs-base`, and `hs-aot-warm`. The evidence currently available is incomplete for a full Java-version comparison; missing measurements are explicitly marked rather than inferred. [Leer en español](README.es.md).

## Java 21 and Java 25 comparison status

The available evidence does **not** contain a complete five-scenario matrix for both Java versions. Historical Java 21 runs cover only the three OpenJ9 scenarios; the new Java 21 batch adds 30 accepted `hs-base` measurements. Java 21 `hs-aot-warm` was not measured because the tested Temurin 21 runtime lacks `AOTCacheOutput`. New Java 25 batches contain 30 accepted measurements each for `oj-base`, `oj-scc-warm`, `oj-instanton-restore`, and `hs-base`; Java 25 current-batch AOT remains unmeasured. Missing cells below are not measured results.

| Scenario | Java 21 runtime and functional p50 / p95 (ms) | Java 25 runtime and functional p50 / p95 (ms) | Evidence status |
|---|---|---|---|
| `oj-base` | Semeru / OpenJ9 21.0.13.10 · 27,452 / 32,321 (historical, n=30) | Semeru / OpenJ9 25.0.5.10 · 19,472 / 20,442 (current batch, n=30) | Java 21 historical; Java 25 current batch |
| `oj-scc-warm` | Semeru / OpenJ9 21.0.13.10 + SCC · 23,058 / 31,620 (historical, n=30) | Semeru / OpenJ9 25.0.5.10 + SCC · 18,865 / 19,647 (current batch, n=30) | Historical Java 21; current Java 25 batch |
| `oj-instanton-restore` | Semeru / OpenJ9 21.0.13.10 + InstantOn · 5,449 / 9,944 (historical, n=30) | Semeru / OpenJ9 25.0.5.10 + InstantOn · 5,680 / 5,855 (current batch, n=30) | Historical Java 21; current Java 25 batch |
| `hs-base` | Temurin / HotSpot 21.0.13.1 · 19,350 / 20,625 (current batch, n=30) | Temurin / HotSpot 25.0.5.1 · 19,889 / 20,602 (current batch, n=30); 20,123 / 20,863 (historical, n=30) | One Java 21 and two Java 25 batches |
| `hs-aot-warm` | Not measured: tested Temurin 21 lacks `AOTCacheOutput` | HotSpot 25 + AOT cache · 20,132 / 25,107 (historical, n=30) | Java 21 runtime unsupported; current Java 25 batch missing |

The Java 21 `hs-base` and Java 25 measurements are separate batches with different application artifact hashes; their timing difference is not a controlled Java-version comparison and must not be attributed causally to Java. Historical values are transcribed from the previously published report; they were not recalculated from raw records. Java 21 HotSpot AOT was not measured: its preflight rejects `-XX:AOTCacheOutput` on the tested Temurin 21 runtime. The Java 25 `oj-scc-warm` and `oj-instanton-restore` evidence each contains 30 accepted measurements after 10 excluded warmups. The InstantOn batch uses Open Liberty 26.0.0.11 and Semeru / OpenJ9 25.0.5.10; each measured run contains a `CWWKC0452I` restore marker. Java 25 current-batch AOT remains unmeasured.

The Java 25 batches measured `oj-base`, `oj-scc-warm`, `oj-instanton-restore`, and `hs-base` with 30 accepted runs each. Historical Java 25 observations for `hs-base` and `hs-aot-warm` remain labeled historical and are not part of those batches.

## Report and evidence

- [Detailed HTML benchmark report (English)](https://olopezr.github.io/liberty-startup-benchmark/index.html)
- [Detailed HTML benchmark report (Español)](https://olopezr.github.io/liberty-startup-benchmark/index.es.html)
- [Java 25 baseline measured-run JSONL](results/java25-matched-2026-12-23.jsonl): 60 records; 30 each for `oj-base` and `hs-base`.
- [Java 25 SCC measured-run JSONL](results/java25-oj-scc-warm-2026-12-23.jsonl): 30 accepted `oj-scc-warm` records; 10 warmups excluded.
- [Java 21 HotSpot baseline JSONL](results/java21-hs-base-2026-12-23.jsonl): 30 accepted records; 10 warmups excluded.
- [Java 25 InstantOn restore JSONL](results/java25-oj-instanton-restore-2026-12-23.jsonl): 30 accepted restores; 10 warmups excluded, with `CWWKC0452I` in every measured run.
- SHA-256 of baseline Java 25 evidence: `6808df0ba02f321cf1700c39395ff48e2c5c98ca9772791a9c9bacb14b64a3a6`
- SHA-256 of Java 25 SCC evidence: `bd459a9e24980edd21a5d46c933471f63578fd7074b0400cefcab3c29ba52c9e`
- Java 21 evidence SHA-256: `1d07bc0af0ddfaac3cf38550816f3a2d05502fff827c07c55cc445490cda03a2`
- Java 25 InstantOn evidence SHA-256: `93fb3737af4459df699d1d7ca16cd009f14e5a79930c5f7d265a0e050d5d9be6`

The report and repository intentionally omit identification, inventory, and utilization data for the measurement host.

## Measurement contract

Each measurement records process start, HTTP readiness, and functional response timestamps. A run is accepted only when:

1. The readiness probe returns HTTP 200 with valid JSON.
2. The functional REST probe returns HTTP 200 with valid JSON.
3. The run status and scenario validation indicate success.
4. The timestamps are present and ordered: process start, readiness, then functional response.

The 2026-12-23 Java 25 baseline batch used 10 warmups and 30 accepted interleaved measurements for each of `oj-base` and `hs-base`; separate SCC and InstantOn batches each used 10 excluded warmups and 30 accepted measurements. No batch measures all five scenarios. The Java 21 Temurin / HotSpot `hs-base` batch used 10 excluded warmups and 30 accepted measurements. Its application hash is `e8d4a9653201af3a40a1c2643d51522a032df33c735aa8ced79193a574dfb418`; the Java 25 batch uses `457e801461959c6edc2522aa38376fe6bbf5ed5672c4aafc6c231b96bb3c414f`, so timings across these batches are not controlled for artifact identity. Historical values for optimized scenarios are transcribed from a previously published report. Input hashes in each JSONL identify the tested application and configuration.

## Scenario coverage

The requested comparison contains `oj-base`, `oj-scc-warm`, `oj-instanton-restore`, `hs-base`, and `hs-aot-warm` for Java 21 and Java 25. Java 21 measurements include the historical OpenJ9 scenarios and a new 30-run `hs-base` batch; Java 21 HotSpot AOT is unavailable because the tested Temurin 21 rejects `-XX:AOTCacheOutput`. Current Java 25 measurements cover `oj-base`, `oj-scc-warm`, `oj-instanton-restore`, and `hs-base`; current-batch AOT remains unmeasured. Historical HotSpot runs used Java 25, not Java 21. Missing cells are identified in the comparison table above. The Java 21 and Java 25 HotSpot baseline artifacts have different hashes, so those samples are not a controlled version comparison. Neither batch reports sustained throughput or scalability.

## Measurement process

1. Prepare a compatible native Linux environment and pin runtime images by digest.
2. Build one application artifact and Liberty configuration; keep them identical across scenarios.
3. Validate runtime images and verify the application using readiness and functional smoke probes.
4. Run 10 warmups per scenario and exclude these runs from aggregation.
5. Interleave scenarios within a batch across 30 measured rounds. The Java 25 baseline, SCC, and InstantOn scenarios were measured in separate batches.
6. Record timestamps for process start, readiness, and functional availability. Retain only runs that pass both HTTP/JSON probes and scenario acceptance checks.
7. Calculate p50 and p95 over accepted measurements sorted by elapsed time, using index `floor((n − 1) × percentile)`.
8. Publish the sample count, exact runtime versions, input hashes, evidence, and limitations alongside the summary.

The benchmark measures time to successful readiness and functional REST availability; it is not a throughput benchmark. For operational decisions, repeat the comparison under stable conditions and with the intended application workload.

## Evidence integrity

```bash
sha256sum -c <(printf '%s  %s\n' '6808df0ba02f321cf1700c39395ff48e2c5c98ca9772791a9c9bacb14b64a3a6' 'results/java25-matched-2026-12-23.jsonl')
sha256sum -c <(printf '%s  %s\n' '1d07bc0af0ddfaac3cf38550816f3a2d05502fff827c07c55cc445490cda03a2' 'results/java21-hs-base-2026-12-23.jsonl')
sha256sum -c <(printf '%s  %s\n' 'bd459a9e24980edd21a5d46c933471f63578fd7074b0400cefcab3c29ba52c9e' 'results/java25-oj-scc-warm-2026-12-23.jsonl')
sha256sum -c <(printf '%s  %s\n' '93fb3737af4459df699d1d7ca16cd009f14e5a79930c5f7d265a0e050d5d9be6' 'results/java25-oj-instanton-restore-2026-12-23.jsonl')
jq -s 'group_by(.scenario) | map({scenario: .[0].scenario, runs: length, accepted: map(select(.status == "success" and .optimization.accepted == true)) | length})' \
  results/java25-matched-2026-12-23.jsonl results/java25-oj-scc-warm-2026-12-23.jsonl results/java25-oj-instanton-restore-2026-12-23.jsonl results/java21-hs-base-2026-12-23.jsonl
```

Expected: 60 accepted baseline Java 25 records, 30 accepted Java 25 SCC records, 30 accepted Java 25 InstantOn restores, and 30 accepted Java 21 `hs-base` records. Current-batch AOT remains unmeasured. InstantOn JSONL SHA-256: `93fb3737af4459df699d1d7ca16cd009f14e5a79930c5f7d265a0e050d5d9be6`.
