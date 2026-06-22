# QWR AI Voice Bot — Detailed Callbacks & Silence Watchdog Guide

This document breaks down the implementation details of the two most critical reactive components in the QWR voice bot:
1. **Gemini Live Callbacks:** How the WebSocket consumer registers and handles asynchronous API events and tools.
2. **Silence Watchdog:** How silence is managed with graduated reprompts and safety timeouts.

---

## 1. Gemini Live Callback Mechanics

The consumer (`consumers_live.py`) communicates with the Gemini Live API session (`gemini_live.py`) using a **delegation callback pattern**. 

When initializing the `GeminiLiveSession`, the consumer passes its own async methods as arguments. Inside `GeminiLiveSession`, these references are triggered dynamically inside the background `_receive_loop()`.

### Callback Initialization Sequence

```python
# Inside telephony/consumers_live.py (on_start)
self.gemini_session = GeminiLiveSession(
    ...,
    on_audio=self._on_gemini_audio,
    on_turn_complete=self._on_gemini_turn_complete,
    on_interrupted=self._on_gemini_interrupted,
    on_end_call=self._on_gemini_end_call,
    on_mode_selected=self._on_gemini_mode_selected,
    on_profile_updated=self._on_gemini_profile_updated,
)
```

---

### Detailed Breakdown of Each Callback

#### A. `on_turn_complete` (`self._on_gemini_turn_complete`)
* **Triggered by:** A `turn_complete` message received from Google's Live API WebSocket. This indicates the AI has finished generating both its transcription and its audio stream for the current exchange.
* **Execution inside `GeminiLiveSession`:**
  ```python
  if content.turn_complete:
      await self._handle_turn_complete()
  ```
* **Execution inside `GeminiLiveConsumer`:**
  1. The consumer receives the `LiveTranscript` object (containing user speech text, bot speech text, and round-trip latency).
  2. It appends the text transcripts to local history lists.
  3. It writes the data to the database:
     * Inserts the user's transcript as a `TranscriptTurn` record with `speaker="user"`.
     * Inserts the bot's response as a `TranscriptTurn` record with `speaker="assistant"` and attaches the calculated response latency in milliseconds (`latency_ms`).

#### B. `on_interrupted` (`self._on_gemini_interrupted`)
* **Triggered by:** Google's API detecting user voice/speech while the bot is actively sending audio.
* **Execution inside `GeminiLiveSession`:**
  ```python
  if content.interrupted:
      if self._on_interrupted:
          await self._on_interrupted()
  ```
* **Execution inside `GeminiLiveConsumer`:**
  1. Instantly clears the local `_audio_queue` which contains resampled audio chunks waiting to be played.
  2. Transmits an event containing `{ "event": "clear" }` to Exotel over the telephony WebSocket.
  3. Exotel immediately terminates audio playback on the telephone handset. This silences the bot instantly when the caller begins speaking.

#### C. `on_end_call` (`self._on_gemini_end_call`)
* **Triggered by:** Gemini executing the declared function tool `end_call` (triggered by the caller saying goodbye or explicitly ending the conversation).
* **Execution inside `GeminiLiveSession`:**
  ```python
  elif fc.name == "end_call":
      reason = (fc.args or {}).get("reason", "ai_ended")
      # 1. Acknowledge tool call back to Gemini API (Required by protocol)
      await self._session.send_tool_response(...)
      # 2. Fire Callback
      if self._on_end_call:
          await self._on_end_call(reason)
  ```
* **Execution inside `GeminiLiveConsumer`:**
  1. Sets `self.state.end_reason = f"ai_ended:{reason}"` in the database call record.
  2. Runs a delayed task: `asyncio.create_task(self._delayed_close(3.0))`. This gives the bot **3 seconds** to play its final goodbye audio completely to the caller before closing the WebSocket connection and hanging up the phone line.

#### D. `on_mode_selected` (`self._on_gemini_mode_selected`)
* **Triggered by:** Gemini executing the declared function tool `select_mode(mode)`. This happens when the caller speaks a mode name (e.g. *"Switch to challenge mode"*) or presses a keypad number (which the consumer feeds to Gemini as text).
* **Execution inside `GeminiLiveSession`:**
  ```python
  if fc.name == "select_mode":
      mode = (fc.args or {}).get("mode", "think")
      # 1. Acknowledge tool call back to Gemini API (Required by protocol)
      await self._session.send_tool_response(...)
      # 2. Fire Callback
      if self._on_mode_selected:
          await self._on_mode_selected(mode)
  ```
* **Execution inside `GeminiLiveConsumer`:**
  1. Updates the `selected_mode` column on the active `Call` record in PostgreSQL.
  2. Because the Gemini Live instruction set contains descriptions for all modes, the model automatically adjusts its conversational style (Think, Challenge, Explore, or Guide) upon receiving the tool confirmation.

#### E. `on_profile_updated` (`self._on_gemini_profile_updated`)
* **Triggered by:** Gemini executing the declared function tool `update_profile` during conversational intake (e.g. caller mentions *"My name is Rajesh and I work at Kaynes"*).
* **Execution inside `GeminiLiveSession`:**
  ```python
  elif fc.name == "update_profile":
      profile_updates = {k: v for k, v in fc.args.items() if v}
      # 1. Acknowledge tool call back to Gemini API (Required by protocol)
      await self._session.send_tool_response(...)
      # 2. Fire Callback
      if self._on_profile_updated:
          await self._on_profile_updated(profile_updates)
  ```
* **Execution inside `GeminiLiveConsumer`:**
  1. Calls `storage.update_profile(phone, updates)`.
  2. This updates the corresponding columns (`name`, `company`, `role`, `city`) of the caller's `Profile` record in PostgreSQL in real-time.

---

## 2. Silence Watchdog Mechanics

The `SilenceWatchdog` (in `telephony/silence_watchdog.py`) is an asynchronous timer engine designed to prevent calls from hanging in silence.

### Watchdog Logic Flow

```text
[Watchdog Started] -> Start Initial 15s Timer Task
         │
         ├── User Speaks / Audio energy detected
         │         ▼
         │   on_speech_detected() -> Reset timeout counter to 0, cancel timer, start new 15s timer
         │
         ├── Bot starts speaking audio
         │         ▼
         │   on_bot_speaking(True) -> Flag is_bot_speaking = True (timers paused)
         │
         ├── Bot stops speaking audio
         │         ▼
         │   on_bot_speaking(False) -> Flag is_bot_speaking = False, cancel timer, start new 15s timer
         │
         └── Silence Timeout Expires (User hasn't spoken)
                   │
                   ▼ (Increment no_input_count)
            Is no_input_count >= 3?
                 ├── YES ──> Trigger on_hangup() (Plays farewell and closes socket)
                 └── NO  ──> Trigger on_reprompt() (Plays reprompt message and starts 10s timer)
```

### Detailed Component Analysis

#### 1. Configuration Parameters
* **`silence_initial_timeout_s` (Default: 15s):** The duration we wait for the user to make their *first* utterance after the bot finishes speaking.
* **`silence_reprompt_timeout_s` (Default: 10s):** The duration we wait for the user *after* we have already spoken a reprompt message.
* **`silence_max_no_input` (Default: 3):** The maximum number of consecutive silence timeouts allowed before hanging up.

#### 2. Managing State Variables
The watchdog tracks three main variables:
* `self._no_input_count`: Integer counting how many times the silence timer has expired consecutively.
* `self._last_speech_time`: Monotonic float timestamp of the last detected user speech.
* `self._is_bot_speaking`: Boolean flag indicating if the bot is currently playing audio.

#### 3. Timer Tasks (`_restart_timer` and `_timeout_handler`)
The timer utilizes asyncio tasks to monitor silence without blocking the thread:

```python
def _restart_timer(self) -> None:
    # 1. Cancel the active timer task if it is running
    if self._watchdog_task and not self._watchdog_task.done():
        self._watchdog_task.cancel()

    # 2. Compute timeout duration based on retry count
    if self._running:
        timeout = (
            self._initial_timeout
            if self._no_input_count == 0
            else self._reprompt_timeout
        )
        # 3. Schedule a new asynchronous task
        self._watchdog_task = asyncio.create_task(
            self._timeout_handler(timeout)
        )
```

#### 4. Timer Expiration Logic (`_timeout_handler`)
When `asyncio.sleep(timeout)` completes:
1. It validates if the bot is currently speaking (`self._is_bot_speaking`). If the bot is speaking, it does not count as caller silence, and the timer is ignored.
2. It increments `self._no_input_count` by `1`.
3. It checks the threshold:
   * **If `no_input_count` >= 3:** It triggers the `on_hangup` callback, passing the final disconnect message: *"It seems like you may have stepped away. I'll end the call now. Feel free to call back anytime!"*.
   * **If `no_input_count` < 3:** It triggers the `on_reprompt` callback with a graduated message (e.g. retry 1: *"I'm still here..."*, retry 2: *"I didn't hear anything. Would you like to continue?"*). It then automatically calls `_restart_timer()` to start a fresh `reprompt_timeout` (10s) timer.

#### 5. Reset Triggers
* **User Speech Trigger:** When `consumers_live.py` processes raw audio and detects amplitude above the silence threshold, it calls `watchdog.on_speech_detected()`. This sets `self._no_input_count = 0` and restarts a fresh 15-second timer.
* **Bot Playback Trigger:** When Gemini starts streaming response audio, the consumer calls `watchdog.on_bot_speaking(True)` (disabling timeout triggers). When the bot finishes speaking, the consumer calls `watchdog.on_bot_speaking(False)`, which restarts a fresh 15-second timer.

---

## 3. Outbound Audio Playback Loop (`_playback_loop`)

To send audio back to the caller's handset without blocking the server, the consumer spins up a persistent background task (`_playback_task`) executing `_playback_loop()`.

### Playback Architecture

```text
[Gemini Live API]
        │
        ▼ (Streams 24kHz audio chunks)
  on_audio() Callback
        │
        ▼ (Resample to Exotel's rate, e.g., 8kHz)
   self._audio_queue.put_nowait()
        │
        ▼
   [ _playback_loop ] (Drains queue continuously)
        │
        ▼ (Slice audio into 20ms frames, e.g., 320 bytes)
   chunk_pcm()
        │
        ├─► Base64 Encode ──► send_json( { "event": "media", ... } ) to Exotel
        │
        ▼ (Calculate chunk duration)
   asyncio.sleep(0.02) (Paces the playback in real-time)
```

### Key Playback Mechanics

#### 1. Why a Separate Async Task?
If we sent audio to Exotel synchronously inside the main WebSocket read handler, it would block the consumer from receiving other incoming events (like user speech barge-in, DTMF keystrokes, or disconnects). Splitting it into a separate task (`self._playback_loop()`) ensures the consumer remains bidirectional and responsive.

#### 2. Draining the Queue
The loop waits for audio packets generated by the Gemini Live session:
```python
pcm_data = await asyncio.wait_for(
    self._audio_queue.get(), timeout=0.5
)
```
The `timeout=0.5` ensures that if there's no audio to play, the loop yields control and verifies if the call has been stopped (`self.state.is_stopped`).

#### 3. Framing & Chunking (20ms Telephony Standard)
Telephony channels cannot process large, variable-size audio buffers in a single packet. They require a steady stream of small, fixed-duration frames (typically **20ms**).
* **Chunk Byte Calculation:**
  $$\text{chunk\_bytes} = \frac{\text{sample\_rate} \times \text{sample\_width\_bytes} \times \text{channels} \times \text{duration\_ms}}{1000}$$
  For standard Exotel telephony (8000Hz, 16-bit mono PCM):
  $$\text{chunk\_bytes} = \frac{8000 \times 2 \text{ bytes} \times 1 \text{ channel} \times 20\text{ms}}{1000} = 320 \text{ bytes}$$
* **Slicing:** The helper `chunk_pcm(pcm_data, chunk_size=320)` splits the large buffer received from Gemini into multiple 320-byte slices.

#### 4. Real-Time Pacing (`asyncio.sleep`)
If the consumer sent all 320-byte frames to Exotel immediately, they would arrive out of pace, leading to dropped frames or audio stuttering. The consumer must space the packets out to match actual real-time speech:
1. For each 320-byte chunk, it base64-encodes the content and sends it to Exotel.
2. It calculates the duration of the chunk: `chunk_dur = len(chunk) / (sample_rate * sample_width * channels)` (which is `0.02` seconds for 320 bytes).
3. It calls `await asyncio.sleep(chunk_dur)` (e.g. `0.02` seconds). This pauses the loop execution for exactly 20 milliseconds, releasing control to the event loop to receive caller voice/DTMF inputs, while maintaining perfect realtime playback pace.

