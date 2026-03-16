# Diagrama de Dependencias entre Modulos Internos

Solo se muestran importaciones internas (`from livekit.agents.*`, imports relativos).
Dependencias externas (stdlib, openai, pydantic, aiohttp, etc.) omitidas.

---

## Diagrama principal

```mermaid
flowchart TD
    subgraph ENTRY["Entrypoints"]
        worker["worker.py AgentServer"]
        job["job.py JobContext"]
        init["__init__.py exports publicos"]
    end

    subgraph VOICE["voice/"]
        agent["agent.py Agent"]
        agent_session["agent_session.py AgentSession"]
        agent_activity["agent_activity.py state machine"]
        generation["generation.py"]
        audio_rec["audio_recognition.py"]
        speech_handle["speech_handle.py"]
        run_result["run_result.py"]
        room_io["room_io/"]
        io["io.py"]
    end

    subgraph LLM["llm/"]
        llm_mod["llm.py LLM base"]
        chat_ctx["chat_context.py"]
        tool_ctx["tool_context.py"]
        llm_realtime["realtime.py"]
        llm_fallback["fallback_adapter.py"]
    end

    subgraph STT["stt/"]
        stt_mod["stt.py STT base"]
        stt_stream["stream_adapter.py"]
        stt_fallback["stt fallback_adapter.py"]
        stt_multi["multi_speaker_adapter.py"]
    end

    subgraph TTS["tts/"]
        tts_mod["tts.py TTS base"]
        tts_stream["tts stream_adapter.py"]
        tts_pacer["stream_pacer.py"]
        tts_fallback["tts fallback_adapter.py"]
    end

    subgraph INFERENCE["inference/"]
        inf_llm["inference llm.py"]
        inf_stt["inference stt.py"]
        inf_tts["inference tts.py"]
    end

    subgraph IPC["ipc/"]
        proc_pool["proc_pool.py"]
        job_exec["job_executor.py"]
        channel["channel.py"]
        proto["proto.py"]
        job_proc["job_proc_executor.py"]
        job_thread["job_thread_executor.py"]
    end

    subgraph CLI["cli/"]
        cli_main["cli.py"]
        cli_watcher["watcher.py"]
    end

    subgraph SUPPORT["Soporte transversal"]
        telemetry["telemetry/"]
        tokenize["tokenize/"]
        utils["utils/ aio audio codecs hw"]
        metrics["metrics.py"]
        vad["vad.py"]
        plugin["plugin.py"]
        beta["beta/"]
        evals["evals/"]
        types["types.py"]
        language["language.py"]
    end

    init --> worker
    init --> job
    init --> VOICE
    init --> LLM
    init --> STT
    init --> TTS
    init --> IPC
    init --> CLI
    init --> INFERENCE
    init --> tokenize
    init --> metrics
    init --> utils

    worker --> telemetry
    worker --> utils
    worker --> job
    worker --> plugin

    job --> cli_main
    job --> telemetry
    job --> utils

    agent_session --> agent
    agent_session --> agent_activity
    agent_session --> audio_rec
    agent_session --> generation
    agent_session --> io
    agent_session --> run_result
    agent_session --> room_io
    agent_session --> speech_handle
    agent_session --> job
    agent_session --> LLM
    agent_session --> STT
    agent_session --> TTS
    agent_session --> INFERENCE
    agent_session --> telemetry
    agent_session --> utils
    agent_session --> cli_main

    agent --> LLM
    agent --> STT
    agent --> TTS
    agent --> INFERENCE
    agent --> tokenize
    agent --> utils
    agent --> vad
    agent --> types

    agent_activity --> agent
    agent_activity --> generation
    agent_activity --> audio_rec
    agent_activity --> speech_handle
    agent_activity --> io
    agent_activity --> LLM
    agent_activity --> STT
    agent_activity --> TTS
    agent_activity --> tokenize
    agent_activity --> telemetry
    agent_activity --> metrics
    agent_activity --> utils
    agent_activity --> vad
    agent_activity --> types

    generation --> io
    generation --> speech_handle
    generation --> LLM
    generation --> telemetry
    generation --> utils

    audio_rec --> agent
    audio_rec --> io
    audio_rec --> LLM
    audio_rec --> STT
    audio_rec --> vad
    audio_rec --> telemetry
    audio_rec --> utils
    audio_rec --> language
    audio_rec --> types

    io --> LLM
    io --> STT
    io --> types

    speech_handle --> LLM
    speech_handle --> utils

    run_result --> LLM

    llm_mod --> chat_ctx
    llm_mod --> tool_ctx
    llm_mod --> telemetry
    llm_mod --> metrics
    llm_mod --> utils
    llm_mod --> types

    chat_ctx --> utils
    chat_ctx --> types

    tts_stream --> tokenize
    tts_stream --> utils

    inf_llm --> llm_mod
    inf_llm --> utils
    inf_llm --> types

    inf_stt --> stt_mod
    inf_stt --> utils
    inf_stt --> language
    inf_stt --> types

    inf_tts --> tts_mod
    inf_tts --> tokenize
    inf_tts --> utils
    inf_tts --> language
    inf_tts --> types

    proc_pool --> job
    proc_pool --> utils
    proc_pool --> job_exec
    proc_pool --> job_proc
    proc_pool --> job_thread

    job_exec --> job
    job_proc --> channel
    job_proc --> proto
    job_thread --> channel
    job_thread --> proto
    job_thread --> utils
    proto --> channel
    channel --> utils

    cli_main --> job
    cli_main --> worker
    cli_main --> plugin
    cli_main --> LLM
    cli_main --> VOICE
    cli_main --> utils
    cli_watcher --> utils

    telemetry --> utils

    beta --> LLM
    plugin --> utils
    stt_mod --> utils
    stt_mod --> metrics
    stt_mod --> language
    stt_mod --> types
    tts_mod --> utils
    tts_mod --> metrics
    tts_mod --> telemetry
    tts_mod --> types
```

---

## Diagrama simplificado (modulos de alto nivel)

```mermaid
flowchart LR
    worker --> ipc
    worker --> telemetry
    worker --> job

    job --> cli
    job --> telemetry

    cli --> worker
    cli --> voice
    cli --> llm

    subgraph voice["voice/"]
        agent_session --> agent
        agent_session --> agent_activity
        agent_activity --> generation
        agent_activity --> audio_rec
    end

    voice --> llm
    voice --> stt
    voice --> tts
    voice --> vad
    voice --> inference
    voice --> telemetry
    voice --> tokenize

    subgraph inference["inference/"]
        inf_llm["llm"] --> llm
        inf_stt["stt"] --> stt
        inf_tts["tts"] --> tts
    end

    inference --> tokenize
    inference --> utils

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

    utils["utils hub central"]
    metrics["metrics"]
    vad["vad"]
```

---

## Patrones clave identificados

| Patron | Descripcion |
|--------|-------------|
| **Hub central** | `utils/` es importado por absolutamente todos los modulos |
| **Modulo mas complejo** | `agent_session.py` y `agent_activity.py` tienen ~12 dependencias internas cada uno |
| **Flujo principal** | `worker → ipc → job → AgentSession → STT → LLM → TTS` |
| **Capa de abstraccion** | `inference/` actua como proxy sobre `llm/`, `stt/`, `tts/` para inferencia remota |
| **Sin ciclos** | Las dependencias fluyen en una sola direccion: soporte → dominio → orquestacion |
| **Telemetria transversal** | `telemetry/` se inyecta en `llm`, `tts`, `voice/generation`, `voice/audio_recognition` |
| **Tokenizacion compartida** | `tokenize/` es usado por `tts/stream_adapter`, `inference/tts` y `voice/agent` |
