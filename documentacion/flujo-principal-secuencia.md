# Flujo Principal: Conversación de Voz de Punta a Punta

El flujo más importante del sistema es el **ciclo completo de conversación de voz**:
desde que el servidor LiveKit asigna un job, hasta que el agente responde al usuario
con audio en tiempo real.

---

## Diagrama completo (punta a punta)

```mermaid
sequenceDiagram
    autonumber
    participant LK as LiveKit Server
    participant W as worker.py
    participant IPC as ipc/proc_pool.py
    participant J as JobContext
    participant RIO as room_io/
    participant AR as AudioRecognition
    participant VAD as VAD
    participant STT as STT
    participant AA as AgentActivity
    participant GEN as generation.py
    participant LLM as LLM
    participant TTS as TTS
    participant OUT as AudioOutput

    Note over LK,IPC: FASE 1 - Dispatch del Job
    LK->>W: job_request (room_id, metadata)
    W->>IPC: dispatch_job(request, executor_type)
    IPC->>J: create JobContext(job, room)
    J->>LK: room.connect(url, token)
    LK-->>J: connected ok
    J->>J: entrypoint(ctx)

    Note over J,AR: FASE 2 - Setup de AgentSession
    J->>AA: AgentSession.start(agent, room)
    AA->>RIO: RoomIO.start()
    RIO->>RIO: crea AudioInputStream y AudioOutput
    AA->>AR: AudioRecognition.start()
    AR->>VAD: lanza _vad_task async
    AR->>STT: lanza _stt_task async
    AA->>LLM: llm.prewarm()
    AA->>STT: stt.prewarm()
    AA->>TTS: tts.prewarm()
    AA->>AA: lanza _scheduling_task async

    Note over RIO,STT: FASE 3 - El usuario habla
    LK->>RIO: AudioFrame desde track del participante
    RIO->>AA: push_audio(frame)
    AA->>AR: audio_recognition.push_audio(frame)

    par VAD y STT en paralelo
        AR->>VAD: _vad_ch.send(frame)
        VAD-->>AR: SpeechEvent START_OF_SPEECH
        AR->>AA: on_start_of_speech
        AA->>AA: user_state = speaking
    and
        AR->>STT: _stt_ch.send(frame)
        STT-->>AR: SpeechEvent INTERIM
        AR->>AA: on_interim_transcript
    end

    STT-->>AR: SpeechEvent FINAL transcript ok
    AR->>AA: on_final_transcript
    VAD-->>AR: SpeechEvent END_OF_SPEECH
    AR->>AA: on_end_of_speech
    AA->>AA: user_state = listening

    Note over AA,LLM: FASE 4 - Fin de turno e inferencia LLM
    AR->>AA: on_end_of_turn(transcript)
    AA->>AA: chat_ctx.append user_message
    AA->>AA: crea SpeechHandle SCHEDULED
    AA->>AA: _speech_q.push speech_handle
    AA->>AA: speech._authorize_generation
    AA->>GEN: _pipeline_reply_task(speech, chat_ctx, tools)
    GEN->>GEN: crea text_ch audio_ch function_ch

    Note over GEN,OUT: FASE 5 - Pipeline LLM a TTS a Audio streaming concurrente
    par LLM stream a text_ch
        GEN->>LLM: llm_node(chat_ctx, tools)
        LLM-->>GEN: chunk Hola
        GEN->>GEN: text_ch.send
        LLM-->>GEN: chunk estoy bien
        GEN->>GEN: text_ch.send
    and text_ch a TTS a audio_ch
        GEN->>TTS: tts_node(text_stream)
        TTS-->>GEN: AudioFrame 1
        GEN->>GEN: audio_ch.send
        AA->>AA: agent_state = speaking
    and audio_ch a LiveKit
        GEN->>OUT: capture_frame AudioFrame 1
        OUT->>LK: push_frame al track
        GEN->>OUT: capture_frame AudioFrame 2
        OUT->>LK: push_frame al track
        OUT->>OUT: flush
    end

    Note over GEN,AA: FASE 6 - Cierre del turno
    GEN->>AA: await gather llm tts audio tools
    AA->>AA: chat_ctx actualizado con respuesta
    AA->>AA: agent_state = listening

    Note over RIO,AA: FASE 7 - Interrupcion si el usuario habla mientras el agente responde
    LK->>RIO: AudioFrame usuario interrumpe
    VAD-->>AR: SpeechEvent START_OF_SPEECH
    AR->>AA: on_interim_transcript
    AA->>AA: _interrupt_by_audio_activity
    AA->>AA: current_speech.interrupt
    AA->>OUT: audio_output.pause
```

---

## Diagrama simplificado (happy path)

```mermaid
sequenceDiagram
    autonumber
    participant U as Usuario
    participant LK as LiveKit Server
    participant W as AgentServer
    participant S as AgentSession
    participant V as VAD
    participant T as STT
    participant L as LLM
    participant P as TTS
    participant O as Audio Output

    W->>LK: connect(url, token)
    LK-->>W: joined room ok

    Note over U,O: Ciclo de conversacion

    U->>LK: habla
    LK->>S: AudioFrame
    S->>V: push_audio frame
    V-->>S: START_OF_SPEECH

    S->>T: push_audio frame
    T-->>S: interim transcript
    T-->>S: final transcript ok

    V-->>S: END_OF_SPEECH

    S->>L: generate con chat_ctx y user_message

    loop streaming
        L-->>S: text chunk
        S->>P: tts_node text
        P-->>S: AudioFrame
        S->>O: capture_frame
        O->>LK: push_frame
    end

    LK->>U: escucha respuesta
    S->>S: chat_ctx actualizado
```

---

## Canales async internos (aio.Chan)

```mermaid
flowchart LR
    ROOM["LiveKit Room"] -->|AudioFrame| VAD_CH["_vad_ch Chan AudioFrame"]
    ROOM -->|AudioFrame| STT_CH["_stt_ch Chan AudioFrame"]

    VAD_CH --> VAD["VAD _vad_task"]
    STT_CH --> STT["STT _stt_task"]

    VAD -->|SpeechEvent| AA["AgentActivity orquestador"]
    STT -->|transcript| AA

    AA -->|chat_ctx tools| LLM["LLM llm_node"]

    LLM -->|str chunks| TEXT_CH["text_ch Chan str"]
    LLM -->|FunctionCall| FUNC_CH["function_ch Chan FunctionCall"]

    TEXT_CH --> TTS["TTS tts_node"]
    FUNC_CH --> TOOLS["Tool Executor _execute_tools_task"]

    TTS -->|AudioFrame| AUDIO_CH["audio_ch Chan AudioFrame"]

    AUDIO_CH --> OUT["Audio Output _audio_forwarding_task"]
    TOOLS -->|ToolCallOutput| AA

    OUT -->|push_frame| ROOM2["LiveKit Room playback"]
```

---

## Jerarquía de tareas async

```
AgentActivity._scheduling_task()
└── SpeechHandle._wait_for_generation()
    ├── _llm_inference_task()      LLM stream → text_ch
    ├── _tts_inference_task()      text_ch → audio_ch
    ├── _audio_forwarding_task()   audio_ch → LiveKit
    ├── _text_forwarding_task()    text_ch → transcripcion
    └── _execute_tools_task()      function_ch → tools

AudioRecognition (tareas permanentes paralelas)
├── _vad_task()      audio → SpeechEvents
└── _stt_task()      audio → transcripts

RoomIO._forward_audio_atask()   track LiveKit → push_audio
```

---

## Timing del happy path

| Tiempo | Evento | Componente |
|--------|--------|------------|
| T+0.0s | Usuario empieza a hablar | LiveKit Room |
| T+0.1s | VAD detecta inicio de voz | VAD |
| T+0.2s | Primer transcript interim | STT |
| T+1.5s | VAD detecta fin de voz | VAD |
| T+1.6s | STT emite transcript final | STT |
| T+1.7s | on_end_of_turn → generate_reply | AgentActivity |
| T+1.8s | LLM inference comienza | LLM |
| T+2.1s | Primer chunk de texto → TTS arranca | TTS |
| **T+2.3s** | **Primer AudioFrame → playback inicia (TTFB)** | Audio Output |
| T+4.5s | Ultimo frame reproducido | LiveKit Room |
