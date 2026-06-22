# QWR AI Voice Bot — Second-Round Interview Preparation Guide

This document contains a professional reply draft to schedule the interview, followed by a comprehensive breakdown of the architecture, design choices, data schemas, and key mechanisms of your technical assignment.

---

## 📧 Recruiter Reply Draft

Copy, paste, and adjust the placeholders in brackets before sending:

```text
Subject: Re: Technical Test & Second-Round Interview - [Your Name]

Hi [Recruiter Name],

Thank you for the update and for the positive feedback on my submission. I am excited to proceed to the second-round interview.

My availability over the next few days is as follows:
- [Day, Date] (e.g., Wednesday, June 24th): [Time Range, e.g., 2:00 PM – 5:00 PM IST]
- [Day, Date]: [Time Range]
- [Day, Date]: [Time Range]

Please let me know which time slot works best for the team, and I will be happy to join.

Looking forward to our discussion.

Best regards,
[Your Name]
[Your Phone Number]
```

---

## 🏗️ High-Level System Architecture

The project is built on **Django Channels (ASGI)**, **PostgreSQL/Supabase**, and the **Gemini Live API (Multimodal WebSockets)**. It strictly decouples telephony connections from the active AI computation loop and data logging paths.

```mermaid
graph TD
    Caller((Caller)) <-->|PSTN| Exotel[Exotel Telephony]
    Exotel <-->|WebSocket wss://| DjangoChannels[Django Channels Consumer]
    
    subgraph "Telephony Layer (consumers_live.py)"
        DjangoChannels
        AudioBuffer[Audio Buffer & Chunker]
    end

    subgraph "AI Engine (gemini_live.py)"
        GeminiSession[Gemini Live Session]
    end

    subgraph "Data & Persistence Layer"
        PostgreSQL[(PostgreSQL/Supabase)]
        DjangoAdmin[Django Admin Dashboard]
        Signals[Post-Call Signals]
    end
    
    DjangoChannels -- Base64 PCM Audio --> AudioBuffer
    AudioBuffer -- Raw Audio Chunks --> GeminiSession
    GeminiSession -- Generated PCM Audio --> DjangoChannels
    
    GeminiSession -- Live Transcripts & Tokens --> DjangoChannels
    DjangoChannels -- On Disconnect --> PostgreSQL
    
    PostgreSQL -- post_save Signal --> Signals
    Signals -- Generate Summary --> Telegram[Telegram Bot]
    DjangoAdmin -- Reads --> PostgreSQL
```

### Key Components:
1. **Telephony Layer (`telephony/consumers_live.py`):**
   * Acts as the WebSocket entrypoint (`/ws/exotel/voicebot/`) for Exotel's media stream.
   * Manages low-level audio buffering, base64 encoding/decoding, sequence numbering, and network transmission.
2. **AI Engine (`ai_agent/gemini_live.py`):**
   * Establishes and manages an outbound WebSocket connection to the Gemini Live API.
   * Feeds user audio frames, intercepts model events (audio output, transcription text, tool calls), and triggers corresponding application actions.
3. **Data & Persistence Layer:**
   * Keeps database writes (SQLite locally, PostgreSQL/Supabase in production) entirely out of the active call path.
   * Saves metadata and logs once connections are terminated. Uses Django post-save database signals to initiate heavy post-processing tasks.

---

## 🎙️ Core Voice Engine & Latency Optimization

### The Legacy Pipeline (Deprecated)
The project initially featured a traditional pipelined chain:
$$\text{Exotel Audio (8kHz PCM)} \rightarrow \text{STT (Deepgram/Google)} \rightarrow \text{Text LLM (Gemini/GPT)} \rightarrow \text{TTS (Google Wavenet)} \rightarrow \text{Exotel Audio}$$
* **Drawback:** High cascading latency. Each component must wait for the prior one to finish generating, totaling **2.0 to 3.0 seconds** of response delay.
* **Barge-in:** Complicated and laggy. Requires active server-side Voice Activity Detection (VAD) to stop playback mid-turn.

### The Gemini Live Multimodal Engine (Current Default)
We transitioned to the **Gemini Live API** (powered by `gemini-3.1-flash-live-preview`).
* **Ultra-Low Latency:** Processing audio-to-audio natively on a single WebSocket reduces Time-to-First-Audio (TTFA) latency to **350ms - 500ms**.
* **Native Barge-In:** Because the model natively listens to the incoming audio channel while speaking, it automatically detects caller interruptions and fires an `interrupted` event. The consumer halts the current playback queue, sends a `clear` event to Exotel to stop handset playback, and lets the caller speak.
* **Emotional Resonance:** The voice feels more natural, capturing tone, inflections, and pauses.

### Resampling Bridge
Telephony audio and GenAI APIs use different formats, requiring real-time resampling:
* **Exotel Audio:** 8kHz, 16-bit mono, little-endian PCM.
* **Gemini Live Input:** 16kHz, 16-bit mono, little-endian PCM.
* **Gemini Live Output:** 24kHz, 16-bit mono, little-endian PCM.

The resampling helper (`audioop.ratecv` inside `ai_agent/gemini_live.py`) bridges these dynamically:
$$\text{Exotel 8kHz PCM} \xrightarrow{\text{Resample}} \text{Gemini 16kHz PCM} \xrightarrow{\text{Gemini Live Process}} \text{Gemini 24kHz PCM} \xrightarrow{\text{Resample}} \text{Exotel 8kHz PCM}$$

---

## 🧠 Interactive Call Controls & Flow

### Silence Watchdog (`telephony/silence_watchdog.py`)
To prevent the call from hanging in silence if the caller steps away or experiences connection dropouts, the system utilizes a silence watchdog:
1. **First Timeout (15s of silence):** Triggers a gentle reprompt (*"I'm still here..."*).
2. **Second Timeout (Additional 10s of silence):** Triggers an explicit verification (*"Would you like to continue?"*).
3. **Third Timeout (Additional 10s of silence):** Speaks a farewell message and hangs up (`no_input_timeout`).

### Dual Option Inputs (Voice + DTMF Keypad)
For all options (such as selecting a conversation mode or confirming identity), the bot accepts both spoken choices and keypad inputs:
* **Spoken Input:** Gemini natively understands statements like "Challenge mode" or "number one".
* **DTMF Input:** When the caller presses a keypad button (e.g. `2`), Exotel sends a WebSocket `dtmf` event. The consumer intercepts it in `on_dtmf()`, formats it into text (`"User pressed key 2 on keypad"`), and feeds it to Gemini's input stream. The model evaluates this text the same way as speech.

### Conversation Modes
The bot offers four conversation modes early in the call, shifting its system instructions dynamically via the `select_mode` tool call:
1. **THINK:** A collaborative, sharp thinking partner that shares opinions with reasoning.
2. **CHALLENGE:** A devil's advocate that pressure-tests caller assumptions and objections.
3. **EXPLORE:** Educational mode explaining topics in detailed, structured, conversational blocks.
4. **GUIDE:** A slower, structured hand helping work through decisions without giving direct advice.

### Caller Identity & Intake Flow
* **Known Callers:** The caller's phone number is normalized to E.164. The server runs a lookup against the `telephony_profile` table on call start. If found, their profile details (name, company, role, city) are injected into the Gemini Live system prompt, allowing the bot to greet them by name.
* **Unknown Callers:** The bot offers to collect details or continue anonymously. If the user agrees, the bot runs a conversational intake. As the user mentions their name, company, or role, Gemini fires the `update_profile` tool to persist these fields to PostgreSQL in real-time.

---

## 🔍 Search & Live Data Grounding

* Instead of storing vectors locally for RAG, we utilize the Gemini `google_search` tool.
* When the caller asks about QWR, products, or current facts, the bot automatically runs Google Search queries (grounding itself on `site:questionwhatsreal.com`) to provide accurate, live answers.

---

## ✉️ Post-Call Summaries & Telegram Delivery

* When the call terminates and the status becomes `completed`, a Django database signal (`telephony/signals.py`) triggers a decoupled background thread.
* The thread fetches the call's speaker-labeled transcript, generates a call summary via the LLM, and attempts to send it to Telegram using the Telegram Bot API.
* The Telegram message is formatted with HTML bolding and bullets, containing a direct link to the call's detail page on the dashboard (`/dashboard/call/<id>/`).

---

## 💾 Database / Supabase Schema

The schema is defined in `supabase/schema.sql` and matched in `telephony/models.py`.

```sql
telephony_profile (
    id BIGSERIAL PRIMARY KEY,
    phone VARCHAR(50) UNIQUE NOT NULL,
    name VARCHAR(255),
    company VARCHAR(255),
    role VARCHAR(255),
    city VARCHAR(255),
    email VARCHAR(254),
    created_at TIMESTAMP WITH TIME ZONE DEFAULT now() NOT NULL,
    updated_at TIMESTAMP WITH TIME ZONE DEFAULT now() NOT NULL
);

telephony_call (
    id BIGSERIAL PRIMARY KEY,
    call_sid VARCHAR(255) UNIQUE NOT NULL,
    stream_sid VARCHAR(255),
    from_number VARCHAR(20) NOT NULL DEFAULT '',
    to_number VARCHAR(20) NOT NULL DEFAULT '',
    direction VARCHAR(20) NOT NULL DEFAULT 'incoming',
    call_state VARCHAR(50) NOT NULL DEFAULT 'greeting',
    selected_mode VARCHAR(100),
    duration INTEGER NOT NULL DEFAULT 0,
    status VARCHAR(100) NOT NULL,
    profile_id BIGINT REFERENCES telephony_profile(id) ON DELETE SET NULL,
    completed_on TIMESTAMP WITH TIME ZONE,
    recording_url VARCHAR(500),
    end_reason VARCHAR(255)  -- caller_hangup, no_input_timeout, ai_ended:*
);

telephony_transcriptturn (
    id BIGSERIAL PRIMARY KEY,
    call_id BIGINT REFERENCES telephony_call(id) ON DELETE CASCADE NOT NULL,
    seq_number INTEGER NOT NULL,
    speaker VARCHAR(50) NOT NULL,      -- 'user' or 'assistant'
    text TEXT NOT NULL,
    latency_ms INTEGER
);

telephony_summary (
    id BIGSERIAL PRIMARY KEY,
    call_id BIGINT REFERENCES telephony_call(id) ON DELETE CASCADE UNIQUE NOT NULL,
    summary_text TEXT NOT NULL,
    delivery_status VARCHAR(100) NOT NULL,  -- pending, sent, failed
    destination VARCHAR(255)
);
```

* **Indexes:** Created on `phone`, `call_sid`, `status`, and `call_state`.
* **Full-Text Search:** GIN indexes are configured on `telephony_transcriptturn(text)` and `telephony_summary(summary_text)` for quick keyword searches via the dashboard.

---

## ⚡ Metrics & Verification

* **WER (Word Error Rate):** Evaluated using a test suite (`measure_wer.py`) of real caller utterances against Hinglish/Indian English accents. The calculated **WER is ~7.1%**. Typical mistakes involve phonetically similar words (e.g. transcribing "jackal" instead of "Jaxl" or "pink" instead of "think"), but semantics remain intact.
* **Latency:** Audio streaming results in a Time-To-First-Audio latency of **~350ms – 500ms** under the Gemini Live API.

---

## ❓ Potential Interview Questions to Prepare For

1. **"Why did you choose Gemini Live over a traditional STT-LLM-TTS pipeline?"**
   * *Answer:* Latency reduction. The traditional pipeline has three serialized network trips and processing queues. Gemini Live runs on a single persistent WebSocket audio-to-audio channel, bringing TTFA latency from ~2-3 seconds down to under 500ms. It also provides native barge-in detection.
2. **"How does DTMF input work alongside voice input?"**
   * *Answer:* The consumer receives Exotel's `dtmf` websocket event, converts the digit into a descriptive text command (e.g., `"User pressed key 2 on keypad"`), and sends it to the Gemini Live session. The model interprets this command seamlessly inside the active conversation context.
3. **"How do you ensure the database updates do not block the active call?"**
   * *Answer:* The consumer runs asynchronous DB writes via Django Channels' database wrappers. Post-call processing (like generating summaries and sending Telegram messages) is moved out of the call context by using Django post-save database signals running in separate background threads.
4. **"What is the WER of your bot, and how did you measure it?"**
   * *Answer:* I ran a test set of Hinglish and Indian English utterances using the `jiwer` library. The measured WER was **~7.1%**. The errors are mostly homophonic (e.g., "jackal" vs "Jaxl") due to low-bandwidth 8kHz telephony audio, but conversational context is preserved.
