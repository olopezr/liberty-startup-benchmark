# Benchmark de inicio de Liberty

Comparación del inicio de Open Liberty con Java 21 y Java 25 para cinco escenarios: `oj-base`, `oj-scc-warm`, `oj-instanton-restore`, `hs-base` y `hs-aot-warm`. La evidencia disponible aún no completa la comparación entre versiones; las mediciones ausentes se señalan explícitamente y no se infieren. [Read in English](README.md).

## Estado de la comparación Java 21 y Java 25

La evidencia disponible **no contiene una matriz completa de cinco escenarios para ambas versiones de Java**. Los resultados históricos Java 21 cubren solo los tres escenarios OpenJ9; el nuevo lote Java 21 añade 30 mediciones aceptadas de `hs-base`. `hs-aot-warm` no se midió con Java 21 porque el runtime Temurin 21 probado carece de `AOTCacheOutput`. Los nuevos lotes Java 25 contienen 30 mediciones aceptadas por escenario para `oj-base`, `oj-scc-warm`, `oj-instanton-restore` y `hs-base`; AOT del lote actual sigue sin medirse. Las celdas vacías no son resultados medidos.

| Escenario | Runtime Java 21 y p50 / p95 funcional (ms) | Runtime Java 25 y p50 / p95 funcional (ms) | Estado de evidencia |
|---|---|---|---|
| `oj-base` | Semeru / OpenJ9 21.0.13.10 · 27.452 / 32.321 (histórico, n=30) | Semeru / OpenJ9 25.0.5.10 · 19.472 / 20.442 (lote actual, n=30) | Java 21 histórico; lote Java 25 actual |
| `oj-scc-warm` | Semeru / OpenJ9 21.0.13.10 + SCC · 23.058 / 31.620 (histórico, n=30) | Semeru / OpenJ9 25.0.5.10 + SCC · 18.865 / 19.647 (lote actual, n=30) | Java 21 histórico; lote Java 25 actual |
| `oj-instanton-restore` | Semeru / OpenJ9 21.0.13.10 + InstantOn · 5.449 / 9.944 (histórico, n=30) | Semeru / OpenJ9 25.0.5.10 + InstantOn · 5.680 / 5.855 (lote actual, n=30) | Java 21 histórico; lote Java 25 actual |
| `hs-base` | Temurin / HotSpot 21.0.13.1 · 19.350 / 20.625 (lote actual, n=30) | Temurin / HotSpot 25.0.5.1 · 19.889 / 20.602 (lote actual, n=30); 20.123 / 20.863 (histórico, n=30) | Un lote Java 21 y dos Java 25 |
| `hs-aot-warm` | No medido: el Temurin 21 probado carece de `AOTCacheOutput` | HotSpot 25 + caché AOT · 20.132 / 25.107 (histórico, n=30) | Runtime Java 21 no compatible; falta lote Java 25 actual |

Las mediciones `hs-base` Java 21 y Java 25 provienen de lotes distintos con hashes de artefacto de aplicación diferentes; la diferencia de tiempo no es una comparación controlada por versión de Java y no debe atribuirse causalmente a Java. Los valores históricos se transcriben del informe publicado anteriormente; no se recalcularon desde registros originales. No se midió AOT HotSpot Java 21: el preflight rechaza `-XX:AOTCacheOutput` en el Temurin 21 probado. Los lotes Java 25 `oj-scc-warm` y `oj-instanton-restore` contienen 30 mediciones aceptadas cada uno tras excluir 10 warmups. Cada medición InstantOn incluye el marcador de restauración `CWWKC0452I`. AOT del lote actual sigue sin medirse.

Los lotes Java 25 midieron `oj-base`, `oj-scc-warm`, `oj-instanton-restore` y `hs-base` con 30 ejecuciones aceptadas cada uno. Las observaciones Java 25 históricas para `hs-base` y `hs-aot-warm` siguen identificadas como históricas y no forman parte de esos lotes.

## Informe y evidencia

- [Detailed HTML report (English)](https://olopezr.github.io/liberty-startup-benchmark/index.html)
- [Informe HTML detallado (Español)](https://olopezr.github.io/liberty-startup-benchmark/index.es.html)
- [JSONL de líneas base Java 25](results/java25-matched-2026-12-23.jsonl): 60 registros; 30 por cada uno de `oj-base` y `hs-base`.
- [JSONL de SCC Java 25](results/java25-oj-scc-warm-2026-12-23.jsonl): 30 registros aceptados `oj-scc-warm`; 10 warmups excluidos.
- [JSONL de restauración InstantOn Java 25](results/java25-oj-instanton-restore-2026-12-23.jsonl): 30 restauraciones aceptadas; 10 warmups excluidos y marcador `CWWKC0452I` en cada medición.
- [JSONL de línea base HotSpot Java 21](results/java21-hs-base-2026-12-23.jsonl): 30 registros aceptados; 10 warmups excluidos.
- SHA-256 de evidencia base Java 25: `6808df0ba02f321cf1700c39395ff48e2c5c98ca9772791a9c9bacb14b64a3a6`
- SHA-256 de evidencia SCC Java 25: `bd459a9e24980edd21a5d46c933471f63578fd7074b0400cefcab3c29ba52c9e`
- SHA-256 de evidencia Java 21: `1d07bc0af0ddfaac3cf38550816f3a2d05502fff827c07c55cc445490cda03a2`
- SHA-256 de evidencia InstantOn Java 25: `93fb3737af4459df699d1d7ca16cd009f14e5a79930c5f7d265a0e050d5d9be6`

El informe y el repositorio omiten intencionalmente datos de identificación, inventario y utilización del host de medición.

## Contrato de medición

Cada medición registra los timestamps del inicio del proceso, readiness y respuesta funcional. Una ejecución se acepta solo cuando:

1. La sonda de readiness devuelve HTTP 200 y JSON válido.
2. La sonda REST funcional devuelve HTTP 200 y JSON válido.
3. El estado y la validación del escenario indican éxito.
4. Los timestamps están presentes y ordenados: inicio del proceso, readiness y luego respuesta funcional.

El lote base Java 25 del 2026-12-23 usó 10 warmups y 30 mediciones aceptadas intercaladas para `oj-base` y `hs-base`; los lotes SCC e InstantOn fueron separados, cada uno con 10 warmups excluidos y 30 mediciones aceptadas. Ningún lote midió los cinco escenarios. El lote Java 21 Temurin / HotSpot `hs-base` usó 10 warmups excluidos y 30 mediciones aceptadas. Su hash de aplicación es `e8d4a9653201af3a40a1c2643d51522a032df33c735aa8ced79193a574dfb418`; el lote Java 25 usa `457e801461959c6edc2522aa38376fe6bbf5ed5672c4aafc6c231b96bb3c414f`, así que las mediciones entre lotes no controlan la identidad del artefacto. Los valores históricos de los escenarios optimizados se transcriben de un informe publicado anteriormente. Los hashes de cada JSONL identifican la aplicación y configuración probadas.

## Cobertura de escenarios

La comparación solicitada incluye `oj-base`, `oj-scc-warm`, `oj-instanton-restore`, `hs-base` y `hs-aot-warm` para Java 21 y Java 25. Las mediciones Java 21 incluyen los escenarios OpenJ9 históricos y un nuevo lote `hs-base` de 30 ejecuciones; el Temurin 21 probado rechaza `-XX:AOTCacheOutput`, así que AOT HotSpot Java 21 no se midió. Las mediciones actuales Java 25 cubren `oj-base`, `oj-scc-warm`, `oj-instanton-restore` y `hs-base`; AOT del lote actual Java 25 sigue sin medirse. Las ejecuciones históricas HotSpot usaban Java 25, no Java 21. Las celdas faltantes se identifican en la tabla. Los artefactos Java 21 y Java 25 para `hs-base` tienen hashes distintos, por lo que no forman una comparación controlada de versiones. Ningún lote mide throughput sostenido o escalabilidad.

## Proceso de medición

1. Preparar un entorno Linux nativo compatible y fijar las imágenes runtime por digest.
2. Construir un artefacto de aplicación y una configuración Liberty; mantenerlos idénticos entre escenarios.
3. Validar las imágenes runtime y verificar la aplicación con sondas smoke de readiness y funcionalidad.
4. Ejecutar 10 warmups por escenario y excluirlos del agregado.
5. Intercalar los escenarios dentro de cada lote durante 30 rondas medidas. Los escenarios base, SCC e InstantOn de Java 25 se midieron en lotes separados.
6. Registrar los timestamps de inicio del proceso, readiness y disponibilidad funcional. Conservar solo ejecuciones que superen ambas sondas HTTP/JSON y los criterios de aceptación.
7. Calcular p50 y p95 sobre mediciones aceptadas ordenadas por tiempo transcurrido, usando el índice `floor((n − 1) × percentil)`.
8. Publicar el número de muestras, versiones exactas del runtime, hashes de entradas, evidencia y limitaciones junto con el resumen.

El benchmark mide el tiempo hasta readiness y disponibilidad REST funcional; no mide throughput. Para decisiones operativas, repetir la comparación en condiciones estables y con la carga de aplicación prevista.

## Integridad de la evidencia

```bash
sha256sum -c <(printf '%s  %s\n' '6808df0ba02f321cf1700c39395ff48e2c5c98ca9772791a9c9bacb14b64a3a6' 'results/java25-matched-2026-12-23.jsonl')
sha256sum -c <(printf '%s  %s\n' '1d07bc0af0ddfaac3cf38550816f3a2d05502fff827c07c55cc445490cda03a2' 'results/java21-hs-base-2026-12-23.jsonl')
sha256sum -c <(printf '%s  %s\n' 'bd459a9e24980edd21a5d46c933471f63578fd7074b0400cefcab3c29ba52c9e' 'results/java25-oj-scc-warm-2026-12-23.jsonl')
sha256sum -c <(printf '%s  %s\n' '93fb3737af4459df699d1d7ca16cd009f14e5a79930c5f7d265a0e050d5d9be6' 'results/java25-oj-instanton-restore-2026-12-23.jsonl')
jq -s 'group_by(.scenario) | map({scenario: .[0].scenario, runs: length, accepted: map(select(.status == "success" and .optimization.accepted == true)) | length})' \
  results/java25-matched-2026-12-23.jsonl results/java25-oj-scc-warm-2026-12-23.jsonl results/java25-oj-instanton-restore-2026-12-23.jsonl results/java21-hs-base-2026-12-23.jsonl
```

Resultado esperado: 60 registros base Java 25 aceptados, 30 registros SCC Java 25 aceptados, 30 restauraciones InstantOn Java 25 aceptadas y 30 registros Java 21 `hs-base` aceptados. AOT del lote actual sigue sin medirse. SHA-256 JSONL InstantOn: `93fb3737af4459df699d1d7ca16cd009f14e5a79930c5f7d265a0e050d5d9be6`.
