# Benchmark de inicio de Liberty

Comparación reproducible del inicio de Open Liberty con Java 25. El benchmark mide el tiempo desde el inicio del proceso hasta que el runtime está listo y responde correctamente un endpoint REST funcional. Este repositorio contiene la última matriz completada, su evidencia medida, el contrato de medición y un informe estático. [Read in English](README.md).

## Estado de la matriz Java 25

La matriz igualada completó **30 mediciones aceptadas por runtime**, después de excluir 10 warmups del agregado. Open Liberty 26.0.0.11 alcanzó disponibilidad de la API funcional en **19.472 ms p50 / 20.442 ms p95** con IBM Semeru/OpenJ9 25.0.5.10, y **19.889 ms / 20.602 ms** con Eclipse Temurin/HotSpot 25.0.5.1.

En esta carga, la mediana funcional de OpenJ9 fue 417 ms (2,1 %) menor que la de HotSpot; su p95 fue 160 ms (0,8 %) menor. La diferencia es pequeña y específica de esta carga; no establece un ranking general de JVM.

:::important Los datos históricos no son un experimento de actualización de Java
El lote publicado anteriormente mezclaba OpenJ9 21 con HotSpot 25. La diferencia informada no demuestra una mejora causal de Java 21 a Java 25: los lotes no fueron un experimento controlado entre versiones. Comparar los runtimes Java 25 como pareja igualada y no atribuir cambios entre lotes únicamente a la versión de Java.
:::

## Informe y evidencia

- [Detailed HTML report (English)](https://olopezr.github.io/liberty-startup-benchmark/index.html)
- [Informe HTML detallado (Español)](https://olopezr.github.io/liberty-startup-benchmark/index.es.html)
- [JSONL de mediciones](results/java25-matched-2026-12-23.jsonl): 60 registros, 30 por runtime; warmups excluidos.
- [SHA-256 de la evidencia](#integridad-de-la-evidencia): `6808df0ba02f321cf1700c39395ff48e2c5c98ca9772791a9c9bacb14b64a3a6`

El informe y el repositorio omiten intencionalmente datos de identificación, inventario y utilización del host de medición.

## Contrato de medición

Cada medición registra los timestamps del inicio del proceso, readiness y respuesta funcional. Una ejecución se acepta solo cuando:

1. La sonda de readiness devuelve HTTP 200 y JSON válido.
2. La sonda REST funcional devuelve HTTP 200 y JSON válido.
3. El estado y la validación del escenario indican éxito.
4. Los timestamps están presentes y ordenados: inicio del proceso, readiness y luego respuesta funcional.

La matriz publicada usó 10 warmups seguidos por 30 mediciones intercaladas por escenario. Los warmups se excluyen de los percentiles publicados. Se usaron el mismo artefacto de aplicación, configuración Liberty, endpoints, composición de imágenes runtime y límites de recursos en ambos escenarios. La evidencia incluye hashes de entradas para identificar la aplicación y configuración probadas.

## Escenarios

| ID | Runtime | Propósito |
|---|---|---|
| `oj-base` | IBM Semeru / OpenJ9 25.0.5.10 | Línea base de inicio convencional |
| `hs-base` | Eclipse Temurin / HotSpot 25.0.5.1 | Línea base de inicio convencional |

Esta matriz cubre solo el inicio convencional. No informa mediciones de Shared Classes Cache, InstantOn, AOT, rendimiento sostenido ni escalabilidad.

## Proceso de medición

1. Preparar un entorno Linux nativo compatible y fijar las imágenes runtime por digest.
2. Construir un artefacto de aplicación y una configuración Liberty; mantenerlos idénticos entre escenarios.
3. Validar las imágenes runtime y verificar la aplicación con sondas smoke de readiness y funcionalidad.
4. Ejecutar 10 warmups por escenario y excluirlos del agregado.
5. Alternar el orden de escenarios durante 30 rondas medidas.
6. Registrar los timestamps de inicio del proceso, readiness y disponibilidad funcional. Conservar solo ejecuciones que superen ambas sondas HTTP/JSON y los criterios de aceptación.
7. Calcular p50 y p95 sobre mediciones aceptadas ordenadas por tiempo transcurrido, usando el índice `floor((n − 1) × percentil)`.
8. Publicar el número de muestras, versiones exactas del runtime, hashes de entradas, evidencia y limitaciones junto con el resumen.

El benchmark mide el tiempo hasta readiness y disponibilidad REST funcional; no mide throughput. Para decisiones operativas, repetir la comparación en condiciones estables y con la carga de aplicación prevista.

## Integridad de la evidencia

```bash
sha256sum -c <(printf '%s  %s\n' '6808df0ba02f321cf1700c39395ff48e2c5c98ca9772791a9c9bacb14b64a3a6' 'results/java25-matched-2026-12-23.jsonl')
jq -s 'group_by(.scenario) | map({scenario: .[0].scenario, runs: length, accepted: map(select(.status == "success" and .optimization.accepted == true)) | length})' \
  results/java25-matched-2026-12-23.jsonl
```

Resultado esperado: el SHA-256 anterior y 30 registros aceptados para cada escenario.
