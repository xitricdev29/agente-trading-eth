# Informe del proyecto final: agente de trading ETH/USDT con LLM local

**Autor:** Sebastián López · **Materia:** Deep Learning para Finanzas · **Profesor:** Rubén Miguel Rodríguez Rangel · Universidad Iberoamericana León
**Repositorio:** https://github.com/xitricdev29/agente-trading-eth · **Versión:** 1.0.0 · **Fecha:** 1 de diciembre de 2026

> Todas las cifras provienen de los registros del agente: [`RESULTADOS.md`](RESULTADOS.md) (generado con `scripts/generar_informe.py`) y [`evidencia/`](../evidencia/) (registros exportados a CSV y evidencia de Ollama).

---

## 1. Objetivo y alcance
Se construyó un agente que hace cuatro cosas:
- observa velas diarias de ETH/USDT en MEXC;
- consulta el modelo predictivo de la práctica;
- pide una propuesta a un **LLM ejecutado localmente con Ollama** y la valida con controles de riesgo deterministas;
- ejecuta **solo en modo Paper**, con 50,000 USDT simulados y 0% de comisión.

El agente **no envía órdenes reales**: no existe ninguna ruta de código que opere en MEXC.

## 2. Arquitectura y tecnologías
La interfaz está hecha en **React + TypeScript + Vite** y se conecta a un backend **FastAPI** (Python). El backend usa los datos públicos de **MEXC**, el modelo en **PyTorch**, un **gateway con API key** hacia **Ollama local**, el motor de riesgo, el motor Paper y la persistencia en **SQLite**. El diagrama y las instrucciones están en el [README](../README.md).

**Ciclo (una decisión por vela diaria cerrada):**
1. Observar y validar los datos.
2. Calcular las variables con el contrato del entrenamiento.
3. Obtener el pronóstico.
4. Consultar al LLM local, que primero puede llamar herramientas de solo lectura y después responde en JSON.
5. Validar el JSON.
6. Aplicar los controles de riesgo.
7. Ejecutar en Paper en la apertura de t+1.
8. Registrar todo y mostrarlo en la UI.

## 3. Modelo predictivo
- **Modelo:** MLP de 32 neuronas con 20 rezagos de rendimiento diario, **entrenado en Colab con GPU Tesla T4** (PyTorch 2.14, CUDA 13.0). El pronóstico es el promedio de 3 semillas.
- **Regla (capítulo 9):** comprar si el pronóstico es mayor que δ = 0.05%.
- **Versionado:** `backend/modelo/contrato.json` fija las variables, los escaladores (ajustados solo con TR), la arquitectura, el umbral y la procedencia (`valido_t4 = true`). Los pesos son idénticos, bit a bit, a los del notebook entregado.

**Limitación conocida (práctica, capítulos 8, 9 y 11):** el modelo no supera de forma distinguible al pronóstico cero, ni en VA ni en TE. El agente no promete rentabilidad: su objetivo es un ciclo de decisión **seguro, trazable y evaluable**.

## 4. LLM local: evidencia
| Concepto | Valor registrado |
|---|---|
| Ollama | v0.40.17 |
| Modelo | `llama3.2:3b` (3.2B parámetros, cuantización Q4_K_M) |
| Hardware | Intel Core i7-11800H, 16 núcleos lógicos, 12.6 GB RAM, **NVIDIA GeForce RTX 3050 Laptop (4 GB)**, Windows 11 |
| Procesador de inferencia | mixto: 80% del modelo en GPU |
| Velocidad | 52.9–55.8 tokens/s |
| Latencia | 187 ms con el modelo cargado; 7.9 s si Ollama tiene que cargarlo en memoria |
| Dirección | gateway 127.0.0.1:8100 → Ollama 127.0.0.1 (local) |
| **Prueba sin red** | **con el Wi-Fi apagado: `internet_disponible: false`, `inferencia_exitosa: true`** → no hay inferencia en la nube |

Fuentes: `evidencia/ollama_20261201_1940.json` y `evidencia/ollama_20261201_1941_sin_red.json`.

## 5. Herramientas, permisos y asesor externo
**Herramientas.** El LLM puede consultar tres herramientas **de solo lectura**:
- velas recientes cerradas;
- su historial de decisiones;
- los límites de riesgo.

Funcionan con lista blanca y un máximo de 3 llamadas por decisión; cualquier otra llamada se rechaza y queda registrada. En el replay final, el LLM consultó `consultar_velas_recientes` en las 30 decisiones.

**Asesor externo.** El agente de apoyo del profesor quedó **integrado pero no activado**. El código lo trata como dato y no como instrucción, su clave vive solo en el `.env` y su falla no detiene el ciclo; hay pruebas automatizadas para todo esto. No se activó porque su servidor (192.168.4.59) solo es accesible en la red de la escuela y requiere un certificado raíz que no llegó a tiempo. El agente cumple el requisito de **consumir solo un LLM local**.

## 6. Seguridad
- **Ollama no tiene autenticación por defecto.** El gateway exige `Bearer <clave>` (comparada con `hmac.compare_digest`) y solo permite `/api/chat`, `/tags`, `/version`, `/show` y `/ps`. Descargar o borrar modelos queda bloqueado.
- **Controles protegidos.** Iniciar, pausar, detener, liquidar, ciclo, replay y evidencia exigen `X-API-Key`; un intento inválido recibe 401 y queda registrado.
- **Secretos.** Viven solo en `backend/.env`, que está excluido del repositorio. El frontend no contiene claves. Una prueba verifica que **el LLM no recibe secretos**, y se revisó que ningún archivo de `evidencia/` contenga claves.
- **Datos externos.** Los datos de MEXC y del asesor se tratan como datos, nunca como instrucciones.

## 7. Riesgo y ejecución Paper
**Límites** (`config/riesgo.json`, fijados antes de la prueba; el LLM no puede modificarlos):
- exposición máxima de 90%;
- pérdida diaria máxima de 5% (bloquea órdenes);
- antigüedad máxima del dato de 26 h;
- sin apalancamiento ni ventas en corto.

**Ejecución:** en la apertura de t+1, con 0.05% de deslizamiento y la precisión y el monto mínimo del par según MEXC. **Detener no liquida**; liquidar es una acción explícita.

## 8. Operación en vivo con ciclo programado
| Concepto | Resultado |
|---|---|
| Periodo | del 18 nov al 1 dic 2026, con ciclo programado cada 300 s desde el 24 nov |
| Revisiones registradas | **229** automáticas: 223 sin vela nueva, 4 con decisión y 2 con error |
| Decisiones en vivo | **5** (velas del 18, 23, 24, 28 y 30 nov) |
| Órdenes Paper | 3: compra 19 nov a 1,778.08; venta 24 nov a 1,710.09; compra 25 nov a 1,680.91 |
| Patrimonio | 50,000 → **47,883.80 USDT (−4.2%)**; ETH cayó −6.3% en el mismo periodo (1,777.19 → 1,665.61) |

**Incidentes reales.** Hubo dos fallas de conexión, el **25 nov 19:10 UTC** y el **30 nov 18:31 UTC** (`getaddrinfo failed`, se perdió el internet de la laptop). En ambas el agente hizo 4 intentos con espera creciente, registró `mexc_sin_respuesta` y **se pausó sin operar a ciegas**; se reanudó a mano. Esto demuestra en condiciones reales el escenario "API sin respuesta". El costo fue que no hubo decisiones mientras estuvo pausado, porque el agente no rellena velas pasadas.

La frecuencia es diaria y el agente **no acelera artificialmente** las observaciones. Los 20 o más ciclos de evaluación se obtienen con un **replay etiquetado**, con cartera separada (sección 10).

## 9. Manejo de errores
Los nueve escenarios del protocolo tienen respuesta definida y prueba automatizada (`backend/tests/test_escenarios_error.py`):
1. MEXC sin respuesta o con límite de solicitudes: reintentos de 1, 2 y 4 s, y luego pausa.
2. Dato atrasado.
3. Ollama detenido.
4. JSON inválido.
5. Clave incorrecta.
6. Saldo insuficiente.
7. Evento duplicado.
8. Reinicio del backend.
9. Botón de detención.

En total pasan **45 pruebas**, que incluyen herramientas, gateway, evidencia, exportación y asesor externo. El escenario 1 además ocurrió dos veces en la operación real (sección 8).

## 10. Evaluación: ¿el LLM aporta valor?
### 10.1 Iteraciones durante el desarrollo
Las primeras pruebas con el LLM real mostraron fallas de razonamiento del modelo pequeño. Se corrigieron sin quitarle autonomía:

| Versión | Problema observado (replay de 30 velas) | Corrección |
|---|---|---|
| 0.1.0 | Propuso "comprar" con posición abierta en casi todas las velas: **26 de 30 propuestas rechazadas** por el motor de riesgo, y nunca vendió | Esquema JSON con `enum` dinámico: solo puede elegir acciones válidas en su estado |
| 0.1.1 | Eligió "mantener" en **30 de 30 velas**, con la justificación *"no hay posición abierta… por lo que no se puede ejecutar una acción de compra"* (error de lógica con la doble negación) | Contexto en lenguaje claro (`situacion`), guía de decisión explícita y justificación **antes** de la acción |
| 0.1.2 en adelante | Comportamiento coherente con su estado: opera y respeta la posición | — |

En la versión 0.1.0, el motor de riesgo bloqueó las 26 propuestas inválidas **sin ninguna operación indebida**. Por eso el control determinista es indispensable.

### 10.2 Comparación final en replay (mismo periodo y costos)
Corrida `replay-20261201T194204`: 30 ciclos con ejecución del 1 al 30 de noviembre de 2026, Ollama local real y versión 0.3.2.

| Estrategia | Rend. neto | Máx. drawdown | Operaciones | Win Rate | Rechazadas | Latencia media |
|---|---|---|---|---|---|---|
| Modelo sin LLM (regla δ) | −20.71% | −28.08% | 6 | 50% | 3 | — |
| **Agente con LLM** | **−14.60%** | **−22.48%** | 8 | 38% | 2 | 3,538 ms |
| Comprar y mantener | −26.22% | −33.05% | 1 | 0% | — | — |

Las rechazadas son bloqueos por la pérdida diaria máxima (5%), así que el control funcionó. Además:
- el LLM decidió distinto que la regla en **18 de 30** velas;
- en el replay anterior (25 oct al 23 nov, versión 0.2.0), el resultado fue el inverso: LLM −22.34% contra regla −20.83%.

### 10.3 Conclusión
**En el replay final, el agente con LLM perdió menos que la regla y que comprar y mantener. Aun así, no hay evidencia de que el LLM aporte un valor confiable.** Hay tres razones:
1. **Sus justificaciones contradicen sus acciones.** Por ejemplo, el 4 de noviembre escribió que *"el precio seguirá subiendo"* y eligió **vender**. Un resultado mejor con un razonamiento incoherente se debe a la suerte, no a una habilidad.
2. **El resultado no es estable:** en el replay anterior el LLM quedó por debajo de la regla. Con dos periodos de 30 días en un mercado bajista, la diferencia no se distingue del azar.
3. **Agrega costo:** 3.5 s de latencia por decisión (hasta 20 s en vivo, por la ronda de herramientas) y más operaciones.

Su aporte claro es la **explicación en lenguaje natural** y la **trazabilidad**: cada decisión queda con su justificación y las herramientas consultadas. La conclusión honesta: con `llama3.2:3b` y estas variables, el LLM **no aporta un valor predictivo confiable**, y el valor del sistema está en sus controles.

## 11. Limitaciones y trabajo futuro
- El modelo predictivo no supera al pronóstico cero; el cuello de botella son las variables, no el agente.
- Pocas decisiones en vivo (frecuencia diaria y dos pausas por conexión) y un solo régimen de mercado (bajista).
- Modelo de lenguaje pequeño (3B); probar un modelo de 8B si el hardware lo permite.
- Siguientes pasos:
  - reanudar automáticamente cuando vuelva la conexión;
  - medir la coherencia entre la justificación y la acción;
  - replay de más de 100 velas en varios regímenes;
  - evaluar el filtro SMA20 como control de riesgo.

## Anexos
- **Capturas de la interfaz** (1 de diciembre de 2026, bot en marcha):
  - ![Panel principal](capturas/01_panel.png)
  - ![Patrimonio y decisiones](capturas/02_patrimonio_decisiones.png)
  - ![Replay](capturas/03_replay.png)
  - ![Bitácora](capturas/04_bitacora.png)
- **Instrucciones de ejecución:** [README](../README.md).
- **Tablas generadas:** [`RESULTADOS.md`](RESULTADOS.md).
- **Evidencia:** `evidencia/ollama_*.json` (normal y sin red) y `evidencia/registros/*.csv`, con velas, decisiones, órdenes, patrimonio, errores y ciclos.
- **Pruebas:** `cd backend && pytest -v`.
