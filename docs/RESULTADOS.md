# Resultados del agente (generado automáticamente, v0.3.2)

> Cifras calculadas desde `backend/datos/agente.db`. Regenerar con `python scripts/generar_informe.py`.

## 1. LLM local (Ollama)

| Ollama | Modelo | Procesador | CPU | RAM | GPU | Latencia prueba | Tokens/s | Local |
|---|---|---|---|---|---|---|---|---|
| 0.40.17 | llama3.2:3b (3.2B, Q4_K_M) | mixto (80% en GPU) | 11th Gen Intel(R) Core(TM) i7-11800H @ 2.30GHz | 12.6 GB | NVIDIA GeForce RTX 3050 Laptop GPU, 4096 MiB | 324 ms | 49.3 | sí |

Registrada el 2026-11-24T20:30:11+00:00. Ver también `evidencia/ollama_*.json`.

## 2. Ciclo programado (operación en vivo con MEXC)

- Revisiones registradas: **229** (229 automáticas), del 2026-11-24T20:29:04+00:00 al 2026-12-01T19:42:45+00:00 (UTC).
- Resultados: {'decision': 4, 'sin_vela_nueva': 223, 'error': 2}.
- Decisiones en vivo (una por vela diaria cerrada): **5**.

| Vela | Pronóstico | Propuesta | Final | Riesgo | Latencia |
|---|---|---|---|---|---|
| 2026-11-18 | +0.414% | comprar | comprar | aprobada | 9564 ms |
| 2026-11-23 | -0.132% | vender | vender | aprobada | 12160 ms |
| 2026-11-24 | +0.363% | comprar | comprar | aprobada | 19922 ms |
| 2026-11-28 | +0.040% | mantener | mantener | aprobada | 12486 ms |
| 2026-11-30 | +0.196% | mantener | mantener | aprobada | 6262 ms |

## 3. Comparación en replay (mismo periodo y costos)

Corrida `replay-20261201T194204` (etiquetada como **replay**): ejecución del 2026-11-01 al 2026-11-30, 30 ciclos, costo 0.00%, deslizamiento 0.05%.

| Estrategia | Rend. neto | Máx. drawdown | Operaciones | Win Rate | Rechazadas | Latencia media |
|---|---|---|---|---|---|---|
| Modelo sin LLM (regla δ) | -20.71% | -28.08% | 6 | 50% | 3 | — |
| Agente con LLM | -14.60% | -22.48% | 8 | 38% | 2 | 3538 ms |
| Comprar y mantener | -26.22% | -33.05% | 1 | 0% | — | — |

- Velas en que el LLM decidió distinto que la regla: **18 de 30**.
- Herramientas usadas por el LLM: {'consultar_velas_recientes': 30}.

Ejemplos de desacuerdo (justificación del LLM):

- **2026-11-04**: LLM `vender` vs regla `mantener`. *"El precio ha subido durante la semana y el rendimiento del día anterior es positivo, lo que sugiere que el precio seguirá subiendo. Además, el umbral de delta es muy bajo, lo que indica una alta probabilidad de que el precio siga subiendo."*
- **2026-11-05**: LLM `comprar` vs regla `ninguna`. *"Pronostico de compra para el dia siguiente con un umbral de delta de 0.0005 y un rendimiento previsto de 0.005433. El patrimonio actual es de 53326.73 USDT."*
- **2026-11-08**: LLM `vender` vs regla `mantener`. *"El precio cierre de la vela anterior es 2127.5 y el pronostico de rendimiento del dia siguiente es 0.002526, lo que indica una tendencia a subir. Además, el umbral de delta es 0.0005, lo que sugiere una alta probabilidad de compra. La senal regla es 'comprar', lo que coincide con la tendencia a subir."*
- **2026-11-09**: LLM `comprar` vs regla `mantener`. *"Pronostico de crecimiento del dia siguiente y umbral de delta por debajo de 0.0005 indican una tendencia a comprar. El patrimonio actual es suficiente para abrir una posicion con el efectivo."*
- **2026-11-10**: LLM `vender` vs regla `mantener`. *"El precio cierre de la vela anterior es 2053.52 y el pronostico de rendimiento del dia siguiente es 0.004744, lo que indica una tendencia a subir. Además, el umbral_delta es 0.0005, lo que sugiere una alta volatilidad. La senal_regla es 'comprar', lo que indica que la opción por defecto es comprar. Sin embargo, dado que estás CON POSICIÓN, la opción por defecto es 'vender'. Por lo tanto, la acción"*

## 4. Bitácora de errores y eventos

| Tipo | Eventos |
|---|---|
| cambio_estado | 6 |
| mexc_sin_respuesta | 2 |

Los nueve escenarios de error se demuestran con pruebas automatizadas: `cd backend && pytest -v tests/test_escenarios_error.py`.
