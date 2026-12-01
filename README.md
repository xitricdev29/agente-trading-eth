# Agente de trading ETH/USDT con IA local — v1.0.0

![versión](https://img.shields.io/badge/versión-1.0.0-blue) ![modo](https://img.shields.io/badge/modo-Paper%20(sin%20órdenes%20reales)-orange) ![LLM](https://img.shields.io/badge/LLM-Ollama%20local-black) ![licencia](https://img.shields.io/badge/licencia-MIT-green)

Agente que **observa** velas diarias de ETH/USDT en MEXC, **consulta** un modelo de deep learning entrenado en la práctica de *Deep Learning para Finanzas*, **pide una propuesta** a un LLM que corre localmente con Ollama, la **valida** con controles de riesgo deterministas y la **ejecuta solo en simulación (Paper)**. Todo queda registrado en SQLite y se muestra en un panel web.

> ⚠️ Proyecto académico. **No envía órdenes reales**: no existe ninguna ruta de código que opere en MEXC. No es asesoría financiera.

**Autor:** Sebastián López · Universidad Iberoamericana León · Deep Learning para Finanzas (Prof. Rubén Miguel Rodríguez Rangel)

---

## Versión

| Versión | Fecha | Contenido |
|---|---|---|
| **1.0.0** | 2026-12-01 | **Entrega final.** Evidencia de Ollama local (RTX 3050, 80% en GPU) con **prueba sin red válida**, 229 revisiones del ciclo programado con 5 decisiones en vivo y 2 incidentes reales de conexión gestionados, replay final de 30 velas y registros exportados en `evidencia/`. Informe en [`docs/INFORME.md`](docs/INFORME.md). 45 pruebas. |
| 0.3.2 | 2026-11-28 | El backend arranca aunque falte el certificado del asesor externo. |
| 0.3.1 | 2026-11-26 | **Modelo entrenado en Colab con GPU Tesla T4** (MLP de 32 neuronas, 3 semillas; `contrato.json → procedencia.valido_t4 = true`). Asesor externo: certificado raíz propio (`ASESOR_EXTERNO_CA`, sin instalarlo en Windows), formato OpenAI opcional y `scripts/probar_asesor.py` para detectar la API. 44 pruebas. |
| 0.3.0 | 2026-11-26 | **Asesor externo opcional** (agente de apoyo proporcionado por el profesor): su clave vive solo en `.env`, su opinión llega al LLM local como *dato* (nunca como instrucción) y su falla no detiene el ciclo. Informe del agente en `docs/INFORME.md`. 43 pruebas. |
| 0.2.0 | 2026-11-24 | **Herramientas de solo lectura para el LLM** (velas recientes, historial de decisiones, límites de riesgo) con lista blanca, máximo de 3 llamadas y registro por decisión. **Evidencia de Ollama local** (versión, modelo, cuantización, CPU/GPU, RAM, latencia y prueba sin red). **Bitácora del ciclo programado** (tabla `ciclos`). **Exportación de registros** a CSV desde la UI. Scripts `evidencia_ollama.py`, `exportar_registros.py` y `generar_informe.py`. 41 pruebas. |
| 0.1.2 | 2026-11-19 | Instrucciones del LLM sin doble negación: campo `situacion` en lenguaje claro (EN EFECTIVO / CON POSICIÓN y sus dos opciones) y guía de decisión explícita. El JSON pide la justificación **antes** de la acción para que el modelo razone antes de elegir. Corrige que `llama3.2:3b` interpretara "sin posición" como "no se puede comprar" y se quedara 30 de 30 velas en efectivo. 35 pruebas. |
| 0.1.1 | 2026-11-19 | El LLM solo puede proponer acciones válidas según la posición (esquema JSON con `enum` dinámico y `acciones_validas` en el contexto). Corrige que el modelo propusiera "comprar" con posición abierta y nunca vendiera (26 de 30 propuestas rechazadas en el primer replay con `llama3.2:3b`). 34 pruebas. |
| 0.1.0 | 2026-11-17 | Primera entrega: ciclo completo del agente (datos → modelo → LLM local → riesgo → Paper → registro → UI), gateway con API key, modo replay con comparación, 33 pruebas automatizadas. |

## Tecnologías aplicadas

| Capa | Tecnología | Uso |
|---|---|---|
| Interfaz | **React 18.3.1 + TypeScript 5.6.3 + Vite 5.4.11** | Panel: activo, fecha de vela, pronóstico, indicadores, acción propuesta y motivo, estado de riesgo, posición, patrimonio; botones iniciar, pausar y detener |
| Backend | **Python 3.10+ · FastAPI 0.165 · Uvicorn 0.54** | Coordina el ciclo, carga modelo y escalador, valida entradas y expone la API documentada (`/docs`) |
| Modelo predictivo | **PyTorch 2.15** | MLP del capítulo 8 (promedio de 3 semillas) que pronostica el rendimiento del día siguiente a partir de 20 rezagos |
| LLM local | **Ollama 0.40.17** con `llama3.2:3b` (Q4_K_M) | Propone *comprar / mantener / vender* en JSON con esquema fijo; puede consultar **herramientas de solo lectura** antes de decidir; inferencia 100% local, sin nube |
| Seguridad del LLM | **Gateway FastAPI con API key** | Ollama no tiene autenticación por defecto: el gateway exige `Bearer <clave>` y solo permite `/api/chat`, `/api/tags`, `/api/version`, `/api/show` y `/api/ps` (descargar o borrar modelos queda bloqueado) |
| Datos de mercado | **API pública de MEXC** (`/api/v3/klines`, `exchangeInfo`, `ticker/price`) | Solo lectura, sin claves de trading |
| Persistencia | **SQLite 3** | Velas procesadas, decisiones, órdenes Paper, patrimonio, errores, ciclos y estado (recuperación tras reinicio); exportación a CSV |
| Pruebas | **pytest 9.1** | Controles de riesgo, motor Paper, validación del LLM, gateway, idempotencia y los 9 escenarios de error |

### Versiones de frameworks y librerías

Hay dos entornos. En la laptop corre el bot en vivo, con Windows, una RTX 3050 y Ollama. El otro es el entorno de pruebas, donde pasan las 45 pruebas automatizadas. Versiones verificadas el 1 de diciembre de 2026; el frontend queda fijado en `frontend/package-lock.json`.

| Componente | Laptop (operación en vivo) | Entorno de pruebas |
|---|---|---|
| FastAPI | **0.165.0** | 0.163.2 |
| Uvicorn | **0.54.0** | 0.54.0 |
| Pydantic | **2.14.4** | 2.13.5 |
| NumPy | **2.5.5** | 2.5.3 |
| PyTorch | **2.15.0+cpu** (solo inferencia) | 2.15.0+cpu |
| Starlette | — | 1.7.0 |
| HTTPX | — | 0.28.1 |
| python-dotenv | — | 1.2.3 |
| scikit-learn / joblib | — | 1.9.1 / 1.6.0 |
| pytest | — | 9.1.1 |
| Python | 3.10+ | 3.13 |
| React / React DOM | **18.3.1** | 18.3.1 |
| TypeScript | **5.6.3** | 5.6.3 |
| Vite | **5.4.11** | 5.4.11 |
| @vitejs/plugin-react | **4.3.4** | 4.3.4 |
| Ollama | **0.40.17** | — |
| LLM | **`llama3.2:3b`**, cuantización Q4_K_M | — |
| SQLite | 3 | 3.53 |

## Arquitectura

```mermaid
flowchart LR
    UI["UI React + TypeScript<br/>(Vite, :5173)"] -- "lectura + controles con X-API-Key" --> API["Backend FastAPI<br/>(:8000)"]
    API -- "velas cerradas (GET público)" --> MEXC[("MEXC API<br/>solo lectura")]
    API --> MOD["Modelo DL<br/>MLP + escaladores"]
    API -- "Bearer API key" --> GW["Gateway API key<br/>(:8100)"]
    GW --> OLL["Ollama local<br/>(:11434)"]
    API --> RIES["Motor de riesgo<br/>determinista"]
    RIES --> PAPER["Motor Paper<br/>(simulado)"]
    PAPER --> DB[("SQLite")]
    API --> DB
```

### Ciclo del agente (una decisión por vela diaria cerrada)

1. **Observar:** pide las velas a MEXC, descarta la vela en curso, valida orden, duplicados, días consecutivos, precios y antigüedad (máximo 26 h).
2. **Pronosticar:** calcula los 20 rezagos con la misma definición del entrenamiento (contrato en `backend/modelo/contrato.json`) y obtiene el rendimiento esperado del día siguiente.
3. **Proponer:** envía al LLM local **solo datos** (precio, pronóstico, umbral δ, indicadores, situación de la cartera y acciones válidas). En una primera ronda el LLM puede llamar **herramientas de solo lectura**; en la segunda responde la decisión en JSON. El LLM nunca recibe claves ni configuración.
4. **Validar JSON:** Ollama genera con un esquema que solo admite las acciones válidas en ese estado (sin posición: mantener/comprar; con posición: mantener/vender). Además se exige `accion ∈ {comprar, mantener, vender}`, `simbolo = ETHUSDT`, la fecha exacta de la vela y una justificación. Cualquier desviación se rechaza.
5. **Riesgo:** reglas deterministas que el LLM no puede saltarse ni modificar (exposición máxima, pérdida diaria, sin apalancamiento, sin ventas en corto, estado del agente).
6. **Ejecutar en Paper** en la apertura de la vela siguiente (t+1), con deslizamiento, precisión y monto mínimo del par. Guarda decisión, orden y patrimonio en una sola transacción. **Una vela nunca se procesa dos veces.**
7. **Mostrar** en la UI y esperar la siguiente vela.

## Estructura

```
agente-trading-eth/
├── backend/
│   ├── agente/            # config, mexc, modelo, llm, riesgo, paper, db, nucleo (ciclo)
│   ├── config/riesgo.json # límites de riesgo (el LLM no puede modificarlos)
│   ├── modelo/            # contrato.json + pesos versionados del modelo
│   ├── scripts/           # exportar_modelo, evidencia_ollama, exportar_registros, generar_informe
│   ├── tests/             # 45 pruebas automatizadas
│   ├── gateway.py         # gateway con API key para Ollama
│   ├── main.py            # API FastAPI
│   ├── requirements.txt
│   └── .env.example
├── frontend/              # React + TypeScript + Vite
├── evidencia/             # evidencia_ollama*.json y registros exportados (CSV)
└── docs/                  # RESULTADOS.md (generado) e INFORME.md
```

## Instalación y ejecución

**Requisitos:** Python 3.10+, Node.js 18+, [Ollama](https://ollama.com/download).

### 1. Modelo local con Ollama
```bash
ollama pull llama3.2:3b
ollama serve            # si no está corriendo ya como servicio (escucha en 127.0.0.1:11434)
```

### 2. Backend
```bash
cd backend
python -m venv .venv
# Windows: .venv\Scripts\activate    ·    macOS/Linux: source .venv/bin/activate
pip install torch --index-url https://download.pytorch.org/whl/cpu
pip install -r requirements.txt
cp .env.example .env    # en Windows: copy .env.example .env
```
Edita `backend/.env` y genera dos claves distintas para `BACKEND_API_KEY` y `OLLAMA_GATEWAY_API_KEY`:
```bash
python -c "import secrets; print(secrets.token_urlsafe(32))"
```

En **dos terminales** (con el entorno virtual activado):
```bash
uvicorn gateway:crear_app --factory --host 127.0.0.1 --port 8100   # gateway autenticado de Ollama
uvicorn main:crear --factory --host 127.0.0.1 --port 8000          # API del agente  →  http://127.0.0.1:8000/docs
```

### 3. Interfaz
```bash
cd frontend
npm install
npm run dev             # → http://127.0.0.1:5173
```
En el panel, escribe tu `BACKEND_API_KEY` en el campo **API key** (se guarda solo en la pestaña) y pulsa **Iniciar**.

### 4. Pruebas
```bash
cd backend
pytest -q
```

## Uso

| Acción | Qué hace |
|---|---|
| **Iniciar** | Activa el ciclo programado. Cada `INTERVALO_REVISION_S` revisa si hay una vela diaria nueva; si la hay, decide una vez. |
| **Pausar** | Deja de tomar decisiones; conserva la posición. |
| **Detener** | Bloquea nuevas órdenes. **No liquida** la posición (`liquidar_al_detener: false`). |
| **Liquidar posición** | Acción explícita: vende toda la posición Paper al precio actual. |
| **Ejecutar ciclo ahora** | Ejecuta un ciclo inmediato; si la vela ya se procesó, responde `sin_vela_nueva`. |
| **Registrar evidencia del LLM** | Consulta a Ollama (versión, modelo, cuantización, CPU/GPU, RAM y latencia) y la guarda. |
| **Exportar registros (CSV)** | Descarga un ZIP con velas, decisiones, órdenes, patrimonio, errores, ciclos, replays y configuración (sin secretos). |
| **Ejecutar replay** | Repite las últimas N velas cerradas (mínimo 20) con una cartera separada, **etiquetadas como replay**. Compara *agente con LLM*, *modelo sin LLM* y *comprar y mantener* con el mismo periodo y costos. |

La frecuencia del modelo es diaria: el agente **no acelera artificialmente** las observaciones. Para demostrar 20 o más ciclos se usa el replay, que está etiquetado y separado de la operación en vivo.

## Resultados (entrega final)

| | |
|---|---|
| LLM local | `llama3.2:3b` Q4_K_M en Ollama 0.40.17 · RTX 3050 Laptop (80% en GPU) · **funciona sin internet** |
| Operación en vivo | 229 revisiones programadas, 5 decisiones, 3 órdenes Paper; 50,000 → 47,883.80 USDT (−4.2%) vs ETH −6.3% |
| Replay final (30 velas, nov 2026) | Agente con LLM −14.60% · regla sin LLM −20.71% · comprar y mantener −26.22% |
| Conclusión | El LLM no aporta un valor predictivo confiable (resultados inestables entre periodos y justificaciones incoherentes); el valor del sistema está en sus controles |

Detalle en [`docs/INFORME.md`](docs/INFORME.md).

## Capturas de la interfaz

Capturas tomadas el 1 de diciembre de 2026 en `http://127.0.0.1:5173`, con el bot en marcha en modo Paper. El encabezado muestra `v0.3.2` porque esa era la versión del backend que estaba corriendo. La v1.0.0 solo agrega la documentación y la evidencia final.

**1. Panel principal:** estado, controles, pronóstico, indicadores, acción propuesta, riesgo, posición y LLM local.
![Panel principal](docs/capturas/01_panel.png)

**2. Patrimonio en vivo y decisiones:** cada decisión con su justificación y las herramientas consultadas.
![Patrimonio y decisiones](docs/capturas/02_patrimonio_decisiones.png)

**3. Replay y comparación:** las tres estrategias con los mismos costos y el mismo periodo.
![Replay](docs/capturas/03_replay.png)

**4. Bitácora de eventos y errores:** las dos caídas reales de conexión con MEXC y la pausa automática.
![Bitácora](docs/capturas/04_bitacora.png)

## Herramientas del LLM (permisos definidos)

Antes de decidir, el LLM puede llamar estas herramientas. **Todas son de solo lectura** y solo ven datos disponibles al cierre de la vela actual:

| Herramienta | Permiso | Devuelve |
|---|---|---|
| `consultar_velas_recientes(n ≤ 20)` | lectura | Últimas n velas diarias cerradas (fecha, cierre, rendimiento) |
| `consultar_historial_decisiones(n ≤ 10)` | lectura | Sus decisiones anteriores y si el motor de riesgo las aprobó |
| `consultar_limites_riesgo()` | lectura | Límites vigentes (no puede modificarlos) |

Cualquier otra herramienta que el modelo intente llamar se **rechaza** y queda registrada como `permitida: false`. Hay un máximo de 3 llamadas por decisión. No existe ninguna herramienta que ejecute órdenes, cambie la configuración o lea secretos. Si el modelo no admite herramientas, el agente decide sin ellas y lo registra. Se pueden desactivar con `LLM_HERRAMIENTAS=0`.

## Asesor externo opcional (agente de apoyo del profesor)

El proyecto exige que la decisión la tome un **LLM local**. Por eso, el agente de apoyo externo se integra solo como **fuente adicional de opinión**:

1. Antes de consultar a Ollama, el backend envía al asesor los mismos datos de mercado que ve el LLM (sin claves ni configuración).
2. Su respuesta se agrega al contexto del LLM local como `opinion_asesor_externo`, marcada como **dato, no instrucción**. Las instrucciones del sistema piden ignorar cualquier orden contenida en ella.
3. El LLM local propone y el **motor de riesgo determinista** valida, igual que siempre. El asesor no puede ejecutar órdenes ni cambiar límites.
4. Si el asesor falla, se registra `asesor_no_disponible` y el ciclo continúa sin él.

Configuración, solo en `backend/.env` (vacío = desactivado):
```
ASESOR_EXTERNO_URL=https://...           # URL que indique el profesor
ASESOR_EXTERNO_API_KEY=...               # nunca en el repositorio ni en chats
ASESOR_EXTERNO_ENCABEZADO=Authorization  # o X-API-Key, según el servicio
ASESOR_EXTERNO_PREFIJO=Bearer            # vacío si el servicio no usa prefijo
ASESOR_EXTERNO_CA=certs/localia-root-ca.crt   # certificado raíz del servidor; solo este cliente confía en él
ASESOR_EXTERNO_FORMATO=generico          # u openai (POST .../v1/chat/completions)
ASESOR_EXTERNO_MODELO=                   # solo para formato openai
```

Para descubrir qué API expone el servidor (en la red donde está disponible): `python scripts/probar_asesor.py`. Imprime solo códigos de estado, nunca la clave.

> **No es necesario instalar la CA raíz en Windows:** basta con `ASESOR_EXTERNO_CA`, que limita la confianza a este cliente. La verificación TLS nunca se desactiva.
Pruebas: `test_asesor_externo_es_dato_y_su_clave_no_llega_al_llm` (incluye un intento de inyección de instrucciones) y `test_asesor_externo_caido_no_detiene_el_ciclo`.

## Evidencia para la entrega

Con el gateway y el backend encendidos (en Windows usa `.\.venv\Scripts\python.exe` en lugar de `python`):

```bash
cd backend
python scripts/evidencia_ollama.py            # modelo, versión, hardware y latencia → evidencia/ollama_*.json
python scripts/evidencia_ollama.py --sin-red  # con el Wi-Fi APAGADO: demuestra inferencia sin nube
python scripts/exportar_registros.py          # base SQLite → evidencia/registros/*.csv
python scripts/generar_informe.py             # tablas de resultados → docs/RESULTADOS.md
pytest -v tests/test_escenarios_error.py      # los 9 escenarios de error
```

## Seguridad y riesgo

- **Secretos solo en el servidor:** `backend/.env` está en `.gitignore`. Se entrega `.env.example` vacío. El frontend no contiene claves ni variables `VITE_*` con secretos.
- **El LLM no recibe API keys** ni datos de configuración (lo verifica `test_el_llm_no_recibe_secretos`). Los datos externos se tratan como datos, nunca como instrucciones.
- **Sin órdenes reales:** `ORDENES_REALES_HABILITADAS = False`. El cliente de MEXC solo hace `GET` a endpoints públicos (lo verifica `test_no_existen_rutas_de_ordenes_reales`).
- **Controles protegidos:** iniciar, pausar, detener, liquidar, ciclo, replay y registrar evidencia exigen `X-API-Key`. La configuración de riesgo solo se cambia editando `config/riesgo.json` en el servidor (no hay endpoint para cambiarla). Los intentos inválidos se rechazan con 401 y se registran.

Límites en `backend/config/riesgo.json` (definidos antes de la prueba; el LLM no puede modificarlos):

| Parámetro | Valor | Significado |
|---|---|---|
| `capital_inicial` | 50,000 USDT | Capital simulado |
| `costo` | 0.0% | Costo por compra o venta |
| `deslizamiento` | 0.05% | Supuesto: compra más cara y venta más barata que la apertura de referencia |
| `exposicion_maxima` | 90% | Fracción máxima del patrimonio en ETH (sin apalancamiento) |
| `perdida_diaria_maxima` | 5% | Si el patrimonio cae más entre dos velas, se bloquean nuevas órdenes |
| `antiguedad_maxima_horas` | 26 h | Antigüedad máxima de la última vela cerrada |
| `liquidar_al_detener` | `false` | Detener no equivale a liquidar |

## Manejo de errores

Cada escenario muestra un mensaje útil, se registra en la tabla `errores` y evita operaciones indebidas. Las fallas de dependencias usan reintentos limitados con espera creciente (1, 2 y 4 s) y después **pausan** nuevas decisiones.

| Escenario | Respuesta | Prueba |
|---|---|---|
| API de MEXC sin respuesta / límite de solicitudes (429) | Reintentos con espera creciente → pausa | `test_api_mexc_sin_respuesta…`, `test_mexc_limite_de_solicitudes…` |
| Dato atrasado | No decide → pausa | `test_dato_atrasado_no_decide` |
| Ollama detenido | No opera → pausa | `test_ollama_detenido_pausa_y_no_opera` |
| JSON inválido / acción, símbolo o fecha no permitidos | Propuesta rechazada, sin operación | `test_json_invalido_se_rechaza_sin_operar` |
| Clave incorrecta (backend y gateway) | 401 y registro | `test_clave_incorrecta_rechazada`, `test_gateway_exige_api_key…` |
| Saldo insuficiente | Orden rechazada | `test_saldo_insuficiente_rechaza_orden` |
| Evento duplicado | Se ignora y se registra | `test_evento_duplicado_no_opera_dos_veces` |
| Reinicio del backend | Recupera estado y cartera sin duplicar | `test_reinicio_recupera_estado_sin_duplicar` |
| Botón de detención | Bloquea órdenes, conserva la posición | `test_detener_bloquea_ordenes_y_no_liquida` |

## Modelo

El modelo proviene del notebook de la práctica (capítulos 7 a 11), **entrenado en Colab con GPU Tesla T4**: un MLP de 32 neuronas con 20 rezagos de rendimiento, cuyo pronóstico es el promedio de 3 semillas. La regla del capítulo 9 es comprar si el pronóstico es mayor que δ = 0.05%. `backend/modelo/contrato.json` versiona las variables, los escaladores (ajustados solo con TR), la arquitectura, el umbral y la procedencia.

Para actualizar el modelo con los artefactos entrenados en **Colab con GPU T4**:
```bash
python scripts/exportar_modelo.py --drive /ruta/a/DL_Finanzas_ETHUSDT --salida modelo --version 0.1.1
```

> En la práctica, el modelo **no supera de forma consistente al pronóstico cero** en validación. El agente no promete rentabilidad: su objetivo es demostrar un ciclo de decisión seguro, trazable y evaluable.

## Estado y pendientes

- [x] Ciclo completo: datos MEXC → modelo → LLM local → validación → riesgo → Paper → SQLite → UI
- [x] Gateway con API key para Ollama, con secretos solo en el servidor
- [x] Iniciar, pausar, detener y liquidar
- [x] Replay de 20 o más ciclos con comparación (LLM, sin LLM y comprar y mantener)
- [x] Los 9 escenarios de error, cubiertos con pruebas automatizadas
- [x] Pesos del modelo exportados del notebook ejecutado en **Tesla T4** (`contrato.json → procedencia`)
- [x] Herramientas de solo lectura para el LLM con lista blanca y registro
- [x] Evidencia de Ollama local (botón en la UI y `scripts/evidencia_ollama.py`)
- [x] Bitácora del ciclo programado y exportación de registros a CSV
- [x] Evidencia de Ollama (normal y `--sin-red`) en `evidencia/`
- [x] Operación en vivo con ciclo programado (24 nov – 1 dic) + replay de 30 velas con el LLM real
- [x] Asesor externo opcional, integrado como dato y con pruebas
- [ ] Activar el asesor externo en la red de la escuela (requiere su certificado raíz)
- [x] Informe final en `docs/INFORME.md` y tablas en `docs/RESULTADOS.md`

## Licencia

MIT. Ver [LICENSE](LICENSE).
