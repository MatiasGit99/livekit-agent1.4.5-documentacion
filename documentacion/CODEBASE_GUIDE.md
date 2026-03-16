# CODEBASE GUIDE — livekit-agents

> Guia completa del repositorio. Generada el 2026-03-16.
> Fuente: analisis estatico del codigo fuente en `livekit-agents/livekit/agents/`.

---

## Tabla de contenidos

1. [Resumen del sistema](#1-resumen-del-sistema)
2. [Diagrama de arquitectura](#2-diagrama-de-arquitectura)
3. [Flujo principal de conversacion](#3-flujo-principal-de-conversacion)
4. [Descripcion de cada modulo clave](#4-descripcion-de-cada-modulo-clave)
5. [Como correr el proyecto localmente](#5-como-correr-el-proyecto-localmente)

---

## 1. Resumen del sistema

**livekit-agents** es un framework Python para construir **agentes de IA en tiempo real** que corren en servidores y participan en salas de LiveKit como si fueran personas: escuchan, procesan y responden por voz.

### Que hace

- Recibe audio del usuario via WebRTC (LiveKit)
- Detecta cuando el usuario habla (VAD) y transcribe lo que dice (STT)
- Envia el texto a un LLM para generar una respuesta
- Convierte la respuesta a audio (TTS) y la reproduce en la sala en tiempo real
- Ejecuta herramientas (function tools) cuando el LLM las solicita
- Soporta interrupciones: si el usuario habla mientras el agente responde, el agente se detiene

### Escala y alcance

| Concepto | Detalle |
|----------|---------|
| Version Python | 3.10 - 3.14 |
| Plugins disponibles | 59 proveedores de LLM, STT, TTS y Avatar |
| Modos de ejecucion | consola local, dev (hot reload), produccion, IVR, multi-agente |
| Protocolos | WebRTC (LiveKit), WebSocket, SIP/PSTN, MCP |
| Observabilidad | OpenTelemetry traces + Prometheus metrics |

### Variables de entorno requeridas

```bash
LIVEKIT_URL=wss://tu-servidor.livekit.cloud
LIVEKIT_API_KEY=...
LIVEKIT_API_SECRET=...

# Segun los proveedores que uses:
OPENAI_API_KEY=...
ANTHROPIC_API_KEY=...
DEEPGRAM_API_KEY=...
ELEVENLABS_API_KEY=...
```

---

## 2. Diagrama de arquitectura

### Vista de alto nivel

```mermaid
flowchart TD
    LK["LiveKit Server WebRTC SFU"]

    subgraph ENTRY["Entrypoints"]
        worker["worker.py AgentServer"]
        job["job.py JobContext"]
        cli["cli/ console dev start"]
    end

    subgraph VOICE["voice/ nucleo de conversacion"]
        agent_session["AgentSession orquestador"]
        agent["Agent configuracion y tools"]
        agent_activity["AgentActivity state machine"]
        generation["generation.py pipeline"]
        audio_rec["audio_recognition.py VAD+STT"]
    end

    subgraph MODELS["Modelos de IA"]
        llm["llm/ LLM chat context tools"]
        stt["stt/ Speech-to-Text"]
        tts["tts/ Text-to-Speech"]
        vad["vad Voice Activity Detection"]
    end

    subgraph INFRA["Infraestructura"]
        ipc["ipc/ proc pool thread pool"]
        inference["inference/ proxy remoto"]
        telemetry["telemetry/ OTel Prometheus"]
        utils["utils/ aio audio codecs hw"]
    end

    subgraph PLUGINS["livekit-plugins 59 providers"]
        p_llm["OpenAI Anthropic Google Groq Mistral"]
        p_stt["Deepgram AssemblyAI Azure Google"]
        p_tts["ElevenLabs Cartesia Azure Google"]
        p_av["Tavus Hedra Simli Bithuman"]
    end

    LK -->|job request| worker
    worker -->|dispatch| ipc
    ipc -->|JobContext| job
    job -->|entrypoint fn| agent_session

    agent_session --> agent
    agent_session --> agent_activity
    agent_activity --> audio_rec
    agent_activity --> generation

    audio_rec --> vad
    audio_rec --> stt
    generation --> llm
    generation --> tts

    agent_session -->|audio out| LK
    LK -->|audio in| agent_session

    llm --> p_llm
    stt --> p_stt
    tts --> p_tts
    agent_session --> p_av

    agent_activity --> inference
    inference --> llm
    inference --> stt
    inference --> tts

    worker --> telemetry
    agent_session --> telemetry
    llm --> telemetry
    tts --> telemetry

    ipc --> utils
    telemetry --> utils
    VOICE --> utils

    cli --> agent_session
    cli --> worker
```

### Dependencias entre modulos internos

```mermaid
flowchart LR
    worker --> ipc
    worker --> telemetry
    worker --> job
    worker --> plugin

    job --> cli
    job --> telemetry
    job --> utils

    cli --> worker
    cli --> llm

    subgraph VOICE["voice/"]
        agent_session --> agent
        agent_session --> agent_activity
        agent_activity --> generation
        agent_activity --> audio_rec
    end

    VOICE --> llm
    VOICE --> stt
    VOICE --> tts
    VOICE --> vad
    VOICE --> inference
    VOICE --> telemetry
    VOICE --> tokenize

    inference --> llm
    inference --> stt
    inference --> tts
    inference --> utils
    inference --> tokenize

    llm --> telemetry
    llm --> metrics
    llm --> utils

    stt --> utils
    stt --> metrics

    tts --> telemetry
    tts --> tokenize
    tts --> utils

    ipc --> job
    ipc --> utils

    telemetry --> utils
    beta --> llm
    tokenize --> utils

    utils["utils hub central importado por todo"]
```

---

## 3. Flujo principal de conversacion

El flujo mas importante es el **ciclo completo de voz**: desde que el usuario habla
hasta que el agente responde con audio en tiempo real.

### Diagrama de secuencia (happy path)

```mermaid
sequenceDiagram
    autonumber
    participant LK as LiveKit Server
    participant W as AgentServer
    participant J as JobContext
    participant S as AgentSession
    participant AR as AudioRecognition
    participant VAD as VAD
    participant STT as STT
    participant AA as AgentActivity
    participant LLM as LLM
    participant TTS as TTS
    participant OUT as AudioOutput

    Note over LK,J: Inicializacion
    LK->>W: job_request
    W->>J: dispatch JobContext
    J->>LK: room.connect
    J->>S: AgentSession.start agent
    S->>AR: AudioRecognition.start
    AR->>VAD: lanza _vad_task
    AR->>STT: lanza _stt_task
    S->>AA: lanza _scheduling_task

    Note over LK,STT: Usuario habla
    LK->>S: AudioFrame
    S->>AR: push_audio frame
    par VAD y STT en paralelo
        AR->>VAD: _vad_ch.send frame
        VAD-->>AA: START_OF_SPEECH user_state speaking
    and
        AR->>STT: _stt_ch.send frame
        STT-->>AA: interim transcript
    end
    VAD-->>AA: END_OF_SPEECH user_state listening
    STT-->>AA: transcript final

    Note over AA,LLM: Fin de turno e inferencia LLM
    AR->>AA: on_end_of_turn transcript
    AA->>AA: agent_state thinking
    AA->>AA: SpeechHandle creado encolado
    AA->>LLM: llm_node chat_ctx tools

    Note over LLM,OUT: Pipeline streaming concurrente
    par LLM stream a text_ch
        LLM-->>AA: chunk Hola
        LLM-->>AA: chunk estoy bien
    and TTS consume text_ch
        AA->>TTS: tts_node text_stream
        TTS-->>OUT: AudioFrame 1
        AA->>AA: agent_state speaking
    and Audio a LiveKit
        OUT->>LK: push_frame AudioFrame 1
        OUT->>LK: push_frame AudioFrame 2
        OUT->>OUT: flush
    end

    Note over AA: Cierre del turno
    AA->>AA: chat_ctx actualizado
    AA->>AA: agent_state listening
```

### Jerarquia de tareas async

```
AgentActivity._scheduling_task
    SpeechHandle._wait_for_generation
        _llm_inference_task   -> LLM stream   -> text_ch
        _tts_inference_task   -> text_ch       -> audio_ch
        _audio_forwarding_task -> audio_ch     -> LiveKit
        _text_forwarding_task  -> text_ch      -> transcripcion
        _execute_tools_task    -> function_ch  -> tools

AudioRecognition (tareas permanentes paralelas)
    _vad_task   -> audio -> SpeechEvents
    _stt_task   -> audio -> transcripts

RoomIO._forward_audio_atask -> track LiveKit -> push_audio
```

### Timing del happy path

| Tiempo | Evento |
|--------|--------|
| T+0.0s | Usuario empieza a hablar |
| T+0.1s | VAD detecta voz, user_state = speaking |
| T+1.5s | VAD detecta silencio, user_state = listening |
| T+1.6s | STT emite transcript final |
| T+1.7s | on_end_of_turn, agent_state = thinking |
| T+2.1s | Primer chunk LLM, TTS arranca |
| T+2.3s | **Primer AudioFrame, playback inicia (TTFB)** |
| T+4.5s | Ultimo frame reproducido, agent_state = listening |

---

## 4. Descripcion de cada modulo clave

### `worker.py` — AgentServer

Proceso principal. Conecta con el servidor LiveKit via WebSocket, recibe
solicitudes de jobs, evalua disponibilidad (carga de CPU/memoria) y
despacha jobs al pool de procesos/threads.

**Clases clave:** `AgentServer`, `WorkerOptions`, `WorkerPermissions`
**Flujo:** `_answer_availability()` → `_handle_assignment()` → `proc_pool.launch_job()`

---

### `job.py` — JobContext

Contexto inyectado en la funcion entrypoint del usuario. Provee acceso
a la sala LiveKit, al proceso del job y a callbacks de ciclo de vida.

**Clases clave:** `JobContext`, `JobProcess`, `RunningJobInfo`
**Metodo central:** `ctx.connect()` — conecta el agente a la sala

---

### `voice/agent_session.py` — AgentSession

Contenedor que gestiona todo el ciclo de vida de una conversacion.
Coordina el `Agent`, la `AgentActivity`, el `RoomIO`, el `AudioRecognition`
y emite los eventos publicos de la sesion.

**Estados de agente:** `initializing → listening → thinking → speaking`
**Estados de usuario:** `listening ↔ speaking → away`
**Eventos publicos:** `AgentStateChangedEvent`, `UserStateChangedEvent`, `CloseEvent`

---

### `voice/agent.py` — Agent

Clase de configuracion del agente. Define instrucciones del sistema, modelos
(LLM, STT, TTS, VAD), tools disponibles y hooks de ciclo de vida.

```python
agent = Agent(
    instructions="Eres un asistente util.",
    llm=openai.LLM(model="gpt-4o"),
    stt=deepgram.STT(),
    tts=elevenlabs.TTS(),
    tools=[my_tool],
)
await AgentSession().start(agent, room=ctx.room)
```

---

### `voice/agent_activity.py` — AgentActivity

La state machine central del sistema (~2800 lineas). Orquesta:
- `_scheduling_task()` — desencola `SpeechHandle`s por prioridad
- `_pipeline_reply_task()` — ejecuta LLM + TTS + tools en paralelo
- `_interrupt_by_audio_activity()` — maneja interrupciones del usuario
- `push_audio()` — distribuye frames a VAD y STT

---

### `voice/generation.py` — Pipeline de generacion

| Funcion | Que hace |
|---------|----------|
| `perform_llm_inference()` | LLM stream → `text_ch` y `function_ch` |
| `perform_tts_inference()` | `text_ch` → `audio_ch` via TTS |
| `perform_audio_forwarding()` | `audio_ch` → LiveKit track |
| `perform_tool_executions()` | `function_ch` → ejecuta tools async |
| `perform_text_forwarding()` | `text_ch` → transcripcion de salida |

---

### `voice/audio_recognition.py` — VAD + STT

Corre dos tareas async permanentes (`_vad_task` y `_stt_task`) en paralelo.
Detecta inicio/fin de habla y emite transcripts interim y finales.

---

### `voice/speech_handle.py` — SpeechHandle

Representa una respuesta del agente en vuelo. Gestiona su ciclo de vida
con `asyncio.Future`s internos. Permite interrupciones con timeout de 5s.

**Estados:** `CREATED → SCHEDULED → GENERATING → PLAYING → DONE | INTERRUPTED`

---

### `llm/` — LLM y contexto de chat

| Archivo | Contenido |
|---------|-----------|
| `llm.py` | Clase base `LLM`, `LLMStream`, `ChatChunk` |
| `chat_context.py` | `ChatContext`, `ChatMessage`, `Instructions` |
| `tool_context.py` | `FunctionTool`, `ToolContext`, `@function_tool` |
| `realtime.py` | `RealtimeModel` para modelos de baja latencia (OpenAI RT) |
| `fallback_adapter.py` | Fallback automatico entre multiples LLMs |

---

### `stt/` y `tts/` — Interfaces de voz

Ambos siguen el mismo patron:
- Clase base con interfaz agnostica al proveedor
- `FallbackAdapter` — cambia de proveedor automaticamente si uno falla
- `StreamAdapter` — convierte modelos chunk-based a streaming

---

### `ipc/` — Comunicacion entre procesos

| Archivo | Contenido |
|---------|-----------|
| `proc_pool.py` | Pool de procesos supervisados con warm-up |
| `supervised_proc.py` | Proceso hijo con ping/pong, memory monitor, kill |
| `job_proc_executor.py` | Ejecutor de jobs en proceso separado |
| `job_thread_executor.py` | Ejecutor de jobs en thread (modo dev) |
| `channel.py` | Canal IPC sobre Unix socket |
| `proto.py` | Mensajes IPC serializados |

---

### `inference/` — Inferencia remota

Proxy que implementa las mismas interfaces de `llm/`, `stt/` y `tts/`,
pero enruta las llamadas al servidor de inferencia de LiveKit.

---

### `telemetry/` — Observabilidad

- **Traces:** OpenTelemetry con spans para cada turno, llamadas LLM, sintesis TTS y tools
- **Metrics:** Prometheus con contadores de tokens, latencias TTFB, duracion de sesion
- **Cloud:** Puede subir reportes de sesion al dashboard de LiveKit

---

### `livekit-plugins/` — Ecosistema de proveedores

59 plugins, cada uno en su propio paquete `livekit-plugins-<proveedor>`.

| Categoria | Proveedores destacados |
|-----------|----------------------|
| LLM | OpenAI, Anthropic, Google Gemini, Groq, Mistral, xAI |
| STT | Deepgram, AssemblyAI, Azure, Google, Soniox, Rime |
| TTS | ElevenLabs, Cartesia, Azure, Google, LMNT, Neuphonic |
| Avatar | Tavus, Hedra, Simli, Bithuman |
| VAD | Silero |
| Turn detection | livekit-plugins-turn-detector (transformer-based) |

---

## 5. Como correr el proyecto localmente

### Prerequisitos

- Python 3.10+
- `uv` (package manager)
- Cuenta en LiveKit Cloud o servidor LiveKit local

### Instalacion

```bash
git clone https://github.com/livekit/agents.git
cd agents
make install
# equivale a: uv sync --all-extras --dev
```

### Configurar variables de entorno

```bash
cp examples/.env.example .env
# editar .env con tus claves
```

### Correr un agente de ejemplo

```bash
# Modo consola: sin servidor, audio local (microfono + parlantes)
python examples/basic_agent.py console

# Modo desarrollo: hot reload, conecta a LiveKit
python examples/basic_agent.py dev

# Modo produccion
python examples/basic_agent.py start

# Conectar a sala especifica
python examples/basic_agent.py connect --room mi-sala --identity mi-agente
```

### Escribir tu propio agente

```python
# myagent.py
from livekit.agents import Agent, AgentSession, JobContext, WorkerOptions, cli
from livekit.plugins import openai, deepgram, elevenlabs, silero

async def entrypoint(ctx: JobContext):
    await ctx.connect()
    session = AgentSession()
    await session.start(
        Agent(
            instructions="Eres un asistente de voz util y conciso.",
            llm=openai.LLM(model="gpt-4o-mini"),
            stt=deepgram.STT(),
            tts=elevenlabs.TTS(),
            vad=silero.VAD.load(),
        ),
        room=ctx.room,
    )
    await session.generate_reply(
        instructions="Saluda al usuario y preguntale en que podes ayudarlo."
    )

if __name__ == "__main__":
    cli.run_app(WorkerOptions(entrypoint_fnc=entrypoint))
```

```bash
python myagent.py console
```

### Comandos de calidad de codigo

```bash
make format      # formatea con ruff
make lint        # linter ruff
make lint-fix    # linter con autofix
make type-check  # mypy strict
make check       # todos los checks juntos
```

### Correr los tests

```bash
uv run pytest                                              # todos los tests
cd tests && make unit-tests                                # solo unitarios (sin cloud)
uv run pytest tests/test_tools.py                         # archivo especifico
uv run pytest tests/test_agent_session.py -k "test_name"  # test especifico
```

---

## Documentos de referencia en esta carpeta

| Archivo | Contenido |
|---------|-----------|
| `resumen-repositorio.md` | Estructura de carpetas y dependencias detalladas |
| `dependencias-modulos.md` | Diagrama Mermaid de imports internos |
| `flujo-principal-secuencia.md` | Secuencia de punta a punta con actores reales del codigo |
| `diagramas-de-estado.md` | Maquinas de estado de AgentState, UserState, SpeechHandle, etc. |
| `CODEBASE_GUIDE.md` | Este archivo - vista consolidada |
