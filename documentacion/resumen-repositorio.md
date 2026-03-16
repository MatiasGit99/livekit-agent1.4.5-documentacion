# Resumen del Repositorio: livekit-agents

## Que hace este proyecto

LiveKit Agents es un **framework Python para construir agentes de IA en tiempo real** (principalmente de voz) que corren en servidores. Permite crear participantes de IA que pueden escuchar, hablar y entender usando proveedores de LLM, STT (speech-to-text), TTS (text-to-speech) y servicios multimodales. Se integra con la infraestructura de LiveKit (servidor WebRTC).

---

## Carpetas principales

### Raiz del repositorio

| Carpeta | Que hace |
|---------|----------|
| `livekit-agents/` | Nucleo del framework: toda la logica de agentes, sesiones, CLI, IPC, etc. |
| `livekit-plugins/` | 59 plugins para proveedores externos (OpenAI, Anthropic, Deepgram, ElevenLabs, etc.) |
| `examples/` | Agentes de ejemplo listos para correr |
| `tests/` | Suite de tests (unitarios e integracion) |
| `.github/` | Workflows de CI/CD (GitHub Actions) |
| `scripts/` | Scripts de utilidad y build |
| `documentacion/` | Documentacion generada en esta sesion |

---

### Dentro de `livekit-agents/livekit/agents/`

| Carpeta | Que hace |
|---------|----------|
| `voice/` | Nucleo de voz: `AgentSession`, `Agent`, manejo de eventos, generacion de respuestas, I/O de sala |
| `llm/` | Integracion con LLMs: contexto de chat, definicion de tools, soporte MCP |
| `stt/` | Speech-to-text: interfaces, fallback, adaptadores de stream |
| `tts/` | Text-to-speech: interfaces, fallback, pacing de streams |
| `ipc/` | Comunicacion entre procesos para ejecucion distribuida de jobs |
| `cli/` | Comandos CLI: `console`, `dev`, `start`, `connect` |
| `inference/` | Inferencia remota unificada (LLM, STT, TTS via servidor de inferencia) |
| `telemetry/` | Trazas OpenTelemetry y metricas Prometheus |
| `utils/` | Utilidades: audio, codecs, HTTP, async helpers |
| `tokenize/` | Tokenizacion de texto (blingfire, basica, streams) |
| `evals/` | Framework de evaluacion con jueces LLM |
| `beta/` | Features en beta: `end_call`, `send_dtmf`, workflows |

---

### Dentro de `livekit-plugins/`

59 plugins organizados por categoria:

| Categoria | Proveedores |
|-----------|-------------|
| **LLM** | OpenAI, Anthropic, Google (Gemini), Groq, Fireworks, Mistral, xAI, AWS Bedrock, Azure, Nvidia |
| **STT** | Deepgram, OpenAI Whisper, Google, Azure, AWS Transcribe, AssemblyAI, Gladia, Soniox, Speechmatics, Rime, Sarvam, Clova, Phonic |
| **TTS** | Cartesia, ElevenLabs, Google, Azure, AWS Polly, Lmnt, Neuphonic, Speechify, Resemble, Rime, FishAudio, Sarvam, Minimax |
| **Avatar/Video** | Tavus, Hedra, Bithuman, Simli, AvatarIO, LemonSlice, Keyframe, Gradium, Trugen |
| **Analisis de voz** | Hume (emociones), Turn-Detector (deteccion semantica de turnos) |
| **Especializados** | Langchain, Browser agents, Telnyx (telefonia), Ultravox, FAL |
| **NLP/Audio** | NLTK, Silero (VAD/STT), Blingfire (tokenizacion) |

Cada plugin sigue el patron `livekit-plugins-<proveedor>` y es un paquete independiente.

---

## Archivos de entrada (entry points)

| Archivo | Ubicacion | Proposito |
|---------|-----------|-----------|
| `__init__.py` | `livekit/agents/__init__.py` | Exportaciones publicas del paquete (227 lineas) |
| `worker.py` | `livekit/agents/worker.py` | `AgentServer`: proceso principal que coordina jobs (57KB) |
| `cli/cli.py` | `livekit/agents/cli/cli.py` | Implementacion completa del CLI (66KB) |
| `job.py` | `livekit/agents/job.py` | `JobContext`: contexto que reciben las funciones entrypoint (29KB) |
| `version.py` | `livekit/agents/version.py` | Metadata de version |
| `pyproject.toml` | `livekit-agents/pyproject.toml` | Configuracion del paquete y dependencias |
| `pyproject.toml` | `./pyproject.toml` | Configuracion del workspace uv (raiz) |

**CLI commands disponibles para agentes:**
```bash
python myagent.py console   # Modo terminal con audio local (sin servidor)
python myagent.py dev       # Modo desarrollo con hot reload
python myagent.py start     # Modo produccion
python myagent.py connect --room <room> --identity <id>
```

---

## Flujo de ejecucion de un job

```
AgentServer (worker.py)
  └── recibe job request del servidor LiveKit
       └── despacha a pool de procesos/threads (ipc/proc_pool.py)
            └── funcion entrypoint recibe JobContext
                 └── Agent se conecta a la sala via ctx.connect()
                      └── AgentSession gestiona el ciclo de vida de la conversacion
                           └── STT -> LLM -> TTS pipeline
```

---

## Tecnologias y dependencias clave

### Runtime
| Dependencia | Version | Para que sirve |
|-------------|---------|----------------|
| `livekit` | 1.1.2 | Cliente WebRTC para el servidor LiveKit |
| `livekit-api` | 1.0.7+ | Bindings de la API del servidor |
| `livekit-protocol` | 1.1+ | Definiciones Protocol Buffers |
| `aiohttp` | 3.10+ | Cliente HTTP asincrono |
| `pydantic` | 2.0+ | Validacion de datos y modelos |
| `av` (PyAV) | 14.0.0+ | Codecs de audio/video |
| `numpy` | 1.26.0+ | Computacion numerica (procesamiento de audio) |
| `sounddevice` | 0.5+ | I/O de audio (modo consola) |
| `openai` | 2.0+ | Cliente oficial OpenAI |
| `mcp` | 1.24.0+ | Model Context Protocol (opcional) |
| `typer` / `click` | - | Frameworks de CLI |
| `PyJWT` | 2.0+ | Autenticacion JWT con LiveKit |

### Observabilidad
| Dependencia | Para que sirve |
|-------------|----------------|
| `opentelemetry-api/sdk` (1.39.0) | Trazas distribuidas |
| `opentelemetry-exporter-otlp` | Exportacion de trazas |
| `prometheus-client` | Metricas en formato Prometheus |

### Desarrollo y calidad de codigo
| Herramienta | Proposito |
|-------------|-----------|
| `uv` | Package manager (Rust, mas rapido que pip) |
| `ruff` | Linter y formatter de Python |
| `mypy` (strict) | Type checking estatico estricto |
| `pytest` + `pytest-asyncio` | Testing framework |

### Python soportado
- **3.10 - 3.14**

---

## Variables de entorno requeridas

```bash
# LiveKit server
LIVEKIT_URL=wss://...
LIVEKIT_API_KEY=...
LIVEKIT_API_SECRET=...

# Proveedores (segun los que uses)
OPENAI_API_KEY=...
ANTHROPIC_API_KEY=...
DEEPGRAM_API_KEY=...
ELEVENLABS_API_KEY=...
GOOGLE_APPLICATION_CREDENTIALS=...
```

---

## Estructura de tests

```
tests/
├── fake_*.py          # Mocks: fake_llm, fake_stt, fake_tts, fake_vad, fake_session
├── test_agent_session.py
├── test_aio.py / test_aio_itertools.py
├── test_chat_ctx.py / test_llm.py / test_tools.py
├── test_stt.py / test_tts.py / test_vad.py
├── test_stt_fallback.py / test_tts_fallback.py
├── test_ipc.py / test_room.py / test_connection_pool.py
├── test_plugin_google_*.py / test_plugin_assemblyai_stt.py
└── test_evals.py / test_workflows.py / test_langgraph.py
```

Tests unitarios sin dependencias externas:
```bash
cd tests && make unit-tests
```

---

## Ejemplos incluidos

```
examples/
├── basic_agent.py           # Agente de voz basico
├── multi_agent.py           # Coordinacion multi-agente
├── restaurant_agent.py      # Caso de uso restaurante
├── push_to_talk.py          # Push-to-talk
├── background_audio.py      # Audio de fondo
├── text_only.py             # Solo texto (sin voz)
├── browser_agent.py         # Agente con navegador
├── bank-ivr/                # Sistema IVR bancario
├── drive-thru/              # Drive-thru automatizado
├── frontdesk/               # Recepcion virtual
├── avatar_agents/           # Agentes con avatar de video
├── voice_agents/mcp/        # Integracion MCP
└── dtmf/                    # Manejo de teclado telefonico
```
