# Diagramas de Estado — Entidades Principales

Cada diagrama se construyó leyendo el código fuente real.
Estados y transiciones extraídos de `voice/events.py`, `voice/agent_session.py`,
`voice/agent_activity.py`, `voice/speech_handle.py`, `ipc/job_executor.py`,
`ipc/supervised_proc.py`.

---

## 1. AgentState — Estado del Agente de IA

**Definición en código** (`voice/events.py:99`):
```python
AgentState = Literal["initializing", "idle", "listening", "thinking", "speaking"]
```

- `initializing` → estado al llamar `start()`, se cargan modelos con `prewarm()`
- `thinking` → LLM está generando, el audio aún no empezó, tool calls ocurren aquí
- `speaking` → primer AudioFrame ya fue enviado al track de LiveKit

```mermaid
stateDiagram-v2
    [*] --> initializing : AgentSession.start(agent)

    initializing --> listening : prewarm() completo

    listening --> thinking : on_end_of_turn() LLM comienza

    thinking --> speaking : primer AudioFrame a LiveKit

    speaking --> listening : playout terminado sin tools

    speaking --> thinking : hay tool calls nueva pasada LLM

    thinking --> speaking : tools procesados sigue audio

    speaking --> listening : usuario interrumpe

    listening --> [*] : session.shutdown() o error
```

---

## 2. UserState — Estado del Usuario en la Sala

**Definición en código** (`voice/events.py:98`):
```python
UserState = Literal["speaking", "listening", "away"]
```

- `away` → timer configurable via `options.user_away_timeout`, solo activo cuando agente también está en `listening`
- En modelos realtime, las transiciones las dispara `InputSpeechStartedEvent` del servidor, no el VAD local

```mermaid
stateDiagram-v2
    [*] --> listening : AgentSession inicia

    listening --> speaking : VAD detecta inicio de voz

    speaking --> listening : VAD detecta fin de voz

    listening --> away : timeout de inactividad expirado

    away --> listening : usuario habla o transcript final

    speaking --> [*] : session cerrada
    listening --> [*] : session cerrada
    away --> [*] : session cerrada
```

---

## 3. SpeechHandle — Ciclo de Vida de una Respuesta del Agente

El `SpeechHandle` no tiene un campo `state` explícito; su estado se infiere
de los `asyncio.Future` internos (`voice/speech_handle.py`, `voice/agent_activity.py`).

- `SCHEDULED` → prioridades: LOW=0, NORMAL=5, HIGH=10, desencola con `heapq`
- `GENERATING` → tres tareas corren en paralelo: `_llm_inference_task`, `_tts_inference_task`, `_execute_tools_task`
- `INTERRUPTED` → si las tareas no terminan en 5s, se cancelan forzosamente (`INTERRUPTION_TIMEOUT`)

```mermaid
stateDiagram-v2
    [*] --> CREATED : SpeechHandle.create()

    CREATED --> SCHEDULED : encolado en speech_q

    SCHEDULED --> GENERATING : scheduler lo desencola y autoriza

    GENERATING --> PLAYING : primer AudioFrame a LiveKit

    PLAYING --> DONE : audio_output.flush() mark_done

    GENERATING --> DONE : sin audio solo texto

    CREATED --> INTERRUPTED : interrupt() antes de schedulear
    SCHEDULED --> INTERRUPTED : interrupt() antes de autorizar
    GENERATING --> INTERRUPTED : usuario interrumpe
    PLAYING --> INTERRUPTED : usuario interrumpe audio pausado

    INTERRUPTED --> DONE : tareas canceladas timeout 5s
```

---

## 4. JobStatus — Estado de un Job en Ejecución

**Definición en código** (`ipc/job_executor.py:41`):
```python
class JobStatus(Enum):
    RUNNING = "running"
    FAILED  = "failed"
    SUCCESS = "success"
```

- `PENDING` → estado implícito: executor creado pero job aún no lanzado
- `RUNNING` → proceso hijo corre el entrypoint del usuario, AgentSession activa aquí

```mermaid
stateDiagram-v2
    [*] --> PENDING : WorkerServer recibe JobAssignment

    PENDING --> RUNNING : launch_job info

    RUNNING --> SUCCESS : entrypoint retorna exitcode 0

    RUNNING --> FAILED : excepcion no manejada exitcode distinto de 0

    RUNNING --> FAILED : ping timeout proceso no responde kill

    RUNNING --> FAILED : memory limit excedido kill

    SUCCESS --> [*]
    FAILED --> [*]
```

---

## 5. SupervisedProc — Estado del Proceso Supervisado

Cada job corre en un `SupervisedProc` con IPC, ping/pong y memory monitor.
Extraído de `ipc/supervised_proc.py`.

- `RUNNING` → tareas activas: `_ping_pong_task`, `_memory_monitor_task`, `_main_task`, `_read_ipc_task`
- `INITIALIZING` → timeout configurable, el proceso hijo llama `prewarm()` durante esta fase

```mermaid
stateDiagram-v2
    [*] --> NOT_STARTED : SupervisedProc init

    NOT_STARTED --> STARTING : start() socketpair mp.Process.start

    STARTING --> INITIALIZING : supervise_task lanzado PID asignado

    INITIALIZING --> RUNNING : InitializeResponse recibido

    INITIALIZING --> KILLED : initialize_timeout expirado

    RUNNING --> CLOSING : aclose() ShutdownRequest enviado

    RUNNING --> KILLED : ping_timeout proceso no responde

    RUNNING --> KILLED : memory_limit_mb excedido

    RUNNING --> CLOSED : proceso termina exitcode 0

    RUNNING --> CLOSED_ERROR : proceso termina exitcode distinto de 0

    CLOSING --> CLOSED : proceso termina en close_timeout

    CLOSING --> KILLED : close_timeout expirado

    KILLED --> CLOSED_ERROR : kill_sent proceso terminado

    CLOSED --> [*]
    CLOSED_ERROR --> [*]
```

---

## 6. AgentSession — Ciclo de Vida Completo de la Sesión

Combina los estados internos con las razones de cierre (`CloseReason`).
Extraído de `voice/agent_session.py`.

- `CLOSING_DRAIN` → `drain=True`: espera que el usuario termine de hablar y que el transcript se confirme (timeout 2s)
- Al cerrar se resetean: `_user_state="listening"`, `_agent_state="initializing"`, contadores de error LLM/TTS

```mermaid
stateDiagram-v2
    [*] --> CREATED : AgentSession()

    CREATED --> STARTING : start(agent, room)

    STARTING --> ACTIVE : prewarm RoomIO AudioRecognition listos

    state ACTIVE {
        [*] --> LISTENING
        LISTENING --> THINKING : on_end_of_turn
        THINKING --> SPEAKING : primer frame de audio
        SPEAKING --> LISTENING : playout done o interrupcion
        SPEAKING --> THINKING : tool calls
        THINKING --> SPEAKING : tool result nuevo audio
    }

    ACTIVE --> CLOSING_DRAIN : shutdown drain True

    ACTIVE --> CLOSING_FAST : error interno

    ACTIVE --> CLOSING_FAST : participante desconectado

    ACTIVE --> CLOSING_FAST : job shutdown

    CLOSING_DRAIN --> CLOSED : transcript confirmado activity cerrada

    CLOSING_FAST --> CLOSED : tareas canceladas

    CLOSED --> STARTING : start() con nuevo agente

    CLOSED --> [*] : sesion descartada
```

---

## Resumen de estados por entidad

| Entidad | Estados | Archivo |
|---------|---------|---------|
| **AgentState** | `initializing` `listening` `thinking` `speaking` | `voice/events.py:99` |
| **UserState** | `listening` `speaking` `away` | `voice/events.py:98` |
| **SpeechHandle** | `CREATED` `SCHEDULED` `GENERATING` `PLAYING` `DONE` `INTERRUPTED` | `voice/speech_handle.py` |
| **JobStatus** | `RUNNING` `FAILED` `SUCCESS` | `ipc/job_executor.py:41` |
| **SupervisedProc** | `NOT_STARTED` `STARTING` `INITIALIZING` `RUNNING` `CLOSING` `CLOSED` `KILLED` | `ipc/supervised_proc.py` |
| **AgentSession** | `CREATED` `STARTING` `ACTIVE` `CLOSING_DRAIN` `CLOSING_FAST` `CLOSED` | `voice/agent_session.py` |

## CloseReason — Razones de cierre de sesión

| Valor | Cuándo ocurre |
|-------|---------------|
| `ERROR` | Excepción no manejada en LLM / STT / TTS |
| `JOB_SHUTDOWN` | El worker recibe señal de apagado |
| `PARTICIPANT_DISCONNECTED` | El usuario se desconecta de la sala |
| `USER_INITIATED` | `session.shutdown()` llamado explícitamente |
