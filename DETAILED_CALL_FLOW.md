# QWR AI Voice Bot — Detailed Execution & Connection Flow Guide

This document provides a step-by-step breakdown of how the Gemini Live engine initializes, connects, and interacts with the telephony layer. It also details the workings of the legacy/normal Google Speech-to-Text (STT) pipeline for contrast, complete with flowcharts.

---

## 1. Gemini Live API Call Connection Flow

This flow describes what happens when a call connects via the **Gemini Live API** (the default voice engine).

### Sequence Flow Diagram

```mermaid
sequenceDiagram
    autonumber
    actor Caller
    participant Exotel as Exotel Telephony
    participant Consumer as GeminiLiveConsumer<br/>(telephony/consumers_live.py)
    participant DB as Supabase/PostgreSQL
    participant GeminiSession as GeminiLiveSession<br/>(ai_agent/gemini_live.py)
    participant GeminiAPI as Gemini Live WebSocket API<br/>(Google Cloud)
    participant Watchdog as SilenceWatchdog<br/>(telephony/silence_watchdog.py)

    %% Step 1: Handshake
    Caller->>Exotel: Dial Phone Number
    Exotel->>Consumer: WebSocket Handshake (wss://.../ws/exotel/voicebot/)
    Note over Consumer: Parse query params<br/>(agent name, prompt, welcome msg)
    Consumer-->>Exotel: Accept Connection (accept())

    %% Step 2: Call Start
    Exotel->>Consumer: Event: "start" (call_sid, stream_sid, from_number)
    Note over Consumer: Normalize from_number to E.164
    Consumer->>DB: create_call() & get_or_create_profile()
    DB-->>Consumer: Returns Call record & Profile record (known/unknown)

    %% Step 3: Initialization
    Consumer->>GeminiSession: Instantiate with system prompt, callbacks, & caller profile
    Note over GeminiSession: Compile custom system instructions:<br/>- If known: Inject name & details<br/>- If unknown: Inject Intake & Anonymous instructions
    Consumer->>GeminiSession: connect()
    GeminiSession->>GeminiAPI: Connect WebSocket (client.aio.live.connect)
    GeminiAPI-->>GeminiSession: Connection Established
    Note over GeminiSession: Spin up background _receive_loop() task

    %% Step 4: Watchdog & Playback
    Consumer->>Watchdog: Instantiate and start()
    Note over Watchdog: Start timer (default 15s)
    Note over Consumer: Spin up background _playback_loop() task

    %% Step 5: Greeting
    Consumer->>GeminiSession: send_greeting_prompt()
    GeminiSession->>GeminiAPI: Text: "The phone call has just connected..." OR configured Welcome Message
    GeminiAPI-->>GeminiSession: Stream response audio (24kHz PCM chunks)
    
    loop Realtime Audio Streaming
        GeminiSession->>GeminiSession: Resample chunk: 24kHz -> 8kHz
        GeminiSession->>Consumer: Callback: _on_audio(pcm_8khz)
        Consumer->>Consumer: Push bytes to _audio_queue
        Note over Consumer: _playback_loop() drains queue,<br/>chunks to 20ms frames, base64 encodes
        Consumer->>Exotel: Event: "media" (payload)
        Exotel->>Caller: Plays Audio
    end

    GeminiAPI-->>GeminiSession: Event: turn_complete
    GeminiSession->>Consumer: Callback: _on_turn_complete(LiveTranscript)
    Consumer->>DB: Log bot transcript turn & latency
```

### Detailed Code Walkthrough (Step-by-Step)

#### Step 1: WebSocket Handshake (`connect`)
* **Trigger:** Exotel opens a connection to the path `/ws/exotel/voicebot/`.
* **Execution:**
  1. `GeminiLiveConsumer.connect()` runs inside `telephony/consumers_live.py`.
  2. The consumer parses URL query parameters (`welcome_message`, `aiagent_name`, `aiagent_prompt`, `business_url`).
  3. It instantiates a clean `LiveCallState` to store metadata (SID, duration, transcripts, packet counts).
  4. It calls `await self.accept()` to finalize the handshake with Exotel.

#### Step 2: Call Start Handling (`on_start`)
* **Trigger:** Exotel transmits a JSON event with `{ "event": "start", "start": { "call_sid": "...", "from": "..." } }`.
* **Execution:**
  1. The consumer receives the payload in `receive_json` and routes it to `on_start(content)`.
  2. It saves a `Call` record to the database via `CallStorage.create_call()`.
  3. It queries the caller profile via `CallStorage.get_or_create_profile(from_number)`.
  4. It inspects the profile record to check if the caller is known or unknown.

#### Step 3: Session Initialization & Prompt Injection (`GeminiLiveSession.connect`)
* **Trigger:** Consumer calls `await self.gemini_session.connect()`.
* **Execution:**
  1. `GeminiLiveSession` imports the `google-genai` SDK and creates a client using your `GEMINI_API_KEY`.
  2. It dynamically builds the system instruction block:
     * **Known Caller:** Appends a `--- CALLER IDENTITY ---` block instructing the AI to greet the caller by name (e.g. *"This is a KNOWN caller. Name: John Doe..."*).
     * **Unknown Caller:** Appends instructions directing the bot to ask the user whether they would like to share their name/details or continue anonymously. It defines the natural conversational intake sequence.
  3. It defines the four conversation modes (Think, Challenge, Explore, Guide) and call boundaries (ignoring non-QWR topics, terminating call).
  4. It defines tool declarations (schemas) for GenAI function calling:
     * `select_mode(mode)`: Sets the conversation mode.
     * `update_profile(name, company, role, city)`: Saves caller details extracted from conversational dialogue.
     * `end_call(reason)`: Terminates the telephony connection.
     * Built-in `google_search` tool for live queries.
  5. It initiates the WebSocket handshake to Google's Live API endpoint: `client.aio.live.connect(model="gemini-3.1-flash-live-preview", config=config)`.
  6. It launches a background task `_receive_loop()` to process messages streamed from the Gemini Live API.

#### Step 4: Watchdogs & Loop Threads
* **Trigger:** Consumer finishes establishing the Gemini connection.
* **Execution:**
  1. It instantiates `SilenceWatchdog` with callbacks `_handle_silence_reprompt` and `_handle_silence_hangup`.
  2. It launches `_playback_loop()` as a background task. This loop waits for audio packets to appear in `self._audio_queue`, chunks them into 20ms frames, and sends them to Exotel.

#### Step 5: Greeting Execution
* **Trigger:** Consumer calls `await self.gemini_session.send_greeting_prompt()`.
* **Execution:**
  1. The session sends a text command to Gemini (e.g. *"Say exactly: 'Welcome to QWR...'"*).
  2. Gemini begins streaming audio chunks (24kHz) back to `_receive_loop()`.
  3. The receive loop resamples them down to Exotel's sample rate (8kHz) and feeds the audio queue.
  4. Once Gemini finishes generating, it sends a `turn_complete` event. The callback `_on_gemini_turn_complete` stores the transcript text to the database.

---

## 2. Real-Time Interaction Handling (User Speaks)

This details what happens during the active conversation phase.

```mermaid
sequenceDiagram
    autonumber
    actor Caller
    participant Exotel as Exotel Telephony
    participant Consumer as GeminiLiveConsumer<br/>(telephony/consumers_live.py)
    participant GeminiSession as GeminiLiveSession<br/>(ai_agent/gemini_live.py)
    participant GeminiAPI as Gemini Live WebSocket API<br/>(Google Cloud)
    participant Watchdog as SilenceWatchdog<br/>(telephony/silence_watchdog.py)

    %% Step 1: User speaks
    Caller->>Exotel: Speaks ("Who founded QWR?")
    Exotel->>Consumer: Event: "media" (base64 audio chunk)
    Note over Consumer: Decode base64 bytes
    Consumer->>Watchdog: on_speech_detected() (Resets silence timers)
    Consumer->>GeminiSession: send_audio(pcm_8khz)
    
    %% Step 2: Resampling and Forwarding
    Note over GeminiSession: Resample chunk:<br/>8kHz -> 16kHz
    GeminiSession->>GeminiAPI: Blob: "audio/pcm;rate=16000"

    %% Step 3: Interruption (Barge-in)
    Note over Consumer: (If bot was playing audio when user spoke)
    GeminiAPI-->>GeminiSession: Event: "interrupted"
    GeminiSession->>Consumer: Callback: _on_interrupted()
    Note over Consumer: 1. Flushes _audio_queue<br/>2. Sends clear event to Exotel
    Consumer->>Exotel: Event: "clear" (Stops handset audio playback)
    
    %% Step 4: Bot Response Generation
    GeminiAPI-->>GeminiSession: User transcript events (STT)
    GeminiAPI-->>GeminiSession: Stream response audio (24kHz chunks)
    Note over GeminiSession: Resample 24kHz -> 8kHz
    GeminiSession->>Consumer: Callback: _on_audio(pcm_8khz)
    Consumer->>Exotel: Event: "media" (chunks)
    
    GeminiAPI-->>GeminiSession: Event: turn_complete
    GeminiSession->>Consumer: Callback: _on_turn_complete(LiveTranscript)
```

### Key Interactive Features

1. **How Interruption (Barge-In) Works:**
   * When the user speaks while the bot is talking, the Gemini Live API detects it on their server and instantly stops generating.
   * It sends a message with `"interrupted": true`.
   * The background `_receive_loop()` catches this and fires the `self._on_interrupted` callback.
   * The consumer immediately clears its local `_audio_queue` and sends a `"clear"` event back to Exotel. Exotel drops any remaining buffered audio on the telephony server, creating an instant, natural interruption.

2. **How DTMF Keypad Digits are Handled:**
   * When a caller presses a key (e.g. `1`), Exotel transmits `{ "event": "dtmf", "dtmf": { "digit": "1" } }`.
   * The consumer captures this in `on_dtmf(content)`.
   * It logs the digit and calls `await self.gemini_session.send_text("User pressed key 1 on keypad")`.
   * Gemini treats this text input as a conversational turn and executes the requested logic (such as setting the mode to Think).

---

## 3. How the Legacy / Normal Google STT Pipeline Works

For comparison, here is how the traditional pipelined consumer works (`telephony/consumers.py`).

### Pipeline Block Diagram

```text
[Exotel 8kHz PCM] 
       │
       ▼ (Accumulates bytes in buffer until silence threshold is hit)
[Audio Buffer]
       │
       ▼ (Flush buffer on silence detection)
[Google Speech-to-Text API] (REST HTTP POST)
       │
       ▼ (User Transcript Text)
[QWRAgent.chat()] (LLM REST Request)
       │
       ▼ (Agent Reply Text)
[Google Text-to-Speech API] (REST HTTP POST)
       │
       ▼ (Synthesized 8kHz PCM Bytes)
[Chunking Loop] (Exotel base64 media frames spaced at 20ms)
       │
       ▼
[Exotel Telephony Handset]
```

### Step-by-Step Pipeline Mechanics

#### 1. Inbound Audio Accumulation
* The consumer receives 8kHz base64 PCM frames via `on_media()`.
* It appends the raw bytes to `self.state.audio_buffer`.
* It runs `_is_silent(pcm_chunk)` on each chunk:
  * If the chunk's RMS energy is below `200`, it increments `state.silent_chunk_count`.
  * If energy is above `200`, it resets `state.silent_chunk_count` to `0`, increases `state.speech_chunk_count`, and triggers barge-in cancellation if the bot was speaking.

#### 2. Turn Detection (Silence Threshold)
* When the user stops talking, the buffer accumulates silence.
* Once `state.silent_chunk_count >= settings.stt_silence_chunks` (usually 10 chunks, equivalent to **200ms** of continuous silence) AND there is speech in the buffer, the consumer:
  1. Flushes `state.audio_buffer` into a local variable.
  2. Sets `state.is_processing_stt = True` (blocking subsequent turns until complete).
  3. Spins up `self._handle_user_speech(audio_data)` in a background task.

#### 3. Speech-to-Text (`ai_agent/stt.py` -> `_google_transcribe`)
* The audio buffer is wrapped in a WAV container and sent to the Google STT function.
* The Google STT code reads `GOOGLE_APPLICATION_CREDENTIALS` and requests an OAuth2 token using `google.auth.default()`.
* It base64 encodes the audio data and posts it to the REST endpoint:
  `https://speech.googleapis.com/v1/speech:recognize`.
* **Payload Config:**
  ```json
  {
      "config": {
          "encoding": "LINEAR16",
          "sampleRateHertz": 8000,
          "languageCode": "en-IN",
          "alternativeLanguageCodes": ["hi-IN"],
          "model": "phone_call",
          "useEnhanced": true
      },
      "audio": {"content": "<BASE64_AUDIO_DATA>"}
  }
  ```
  *(Note: The `phone_call` model is configured here because it is optimized for 8kHz telecom channels)*.
* It returns the text string (e.g. *"What does QWR stand for?"*).

#### 4. LLM Generation & TTS Synthesis
* The transcribed text is sent to the LLM agent (`QWRAgent.chat()`).
* The agent sends a REST request to the chosen provider (Gemini, OpenAI, or Anthropic) and returns the text reply.
* The text reply is sent to `synthesize_speech()` in `ai_agent/tts.py`.
* The TTS provider sends a request to Google Cloud Text-to-Speech API, which synthesizes the text into 8kHz PCM bytes.

#### 5. Streaming to Handset
* The consumer receives the PCM bytes from TTS, chunks them, base64 encodes them, and streams them back to Exotel in 20ms increments using `asyncio.sleep` to space packets correctly.

---

## 4. Main Differences & Architectural Tradeoffs

| Criterion | Gemini Live Multimodal Engine (`consumers_live.py`) | Legacy Google STT Pipeline (`consumers.py`) |
| :--- | :--- | :--- |
| **Communication Protocol** | Single persistent WebSockets (audio-in, audio-out) | Multiple serialized REST HTTP POST requests |
| **Response Latency (TTFA)** | **350ms - 500ms** (Very fluid) | **2000ms - 3000ms** (Robotic pauses) |
| **Interruption (Barge-in)** | Native. Gemini API detects voice and sends cancellation | Scripted. Requires server-side VAD analysis |
| **Audio Resampling** | Dual-way active resampling (8kHz <-> 16kHz/24kHz) | Direct 8kHz usage (both STT and TTS support 8kHz) |
| **Option Handlers** | Natural language reasoning (converts DTMF to text prompts) | Strict state-machine routing |
| **Implementation Complexity** | Simple state machine; relies on LLM reasoning | High complexity; manually manages buffers & SIDs |
