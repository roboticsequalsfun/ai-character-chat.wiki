
# Runtime Configuration

The runtime configuration is stored in `configs/app.json`.

This is arguably the most important configuration file in AI Character Chat. It controls the application itself, including which character gets loaded, speech recognition, voice generation, audio input, and the language model.

There are quite a few settings here, but don't worry! We'll go through each section and explain what everything does.

---

## 1. Active Character

```json
"active_character": "character"
```

### `active_character`

Specifies which character the application should load.

```json
"active_character": "character"
```

The value should match the name of the character's JSON configuration file, without the `.json` extension.

For example, if you have:

```text
configs/characters/
├── trump.json
├── alice.json
└── bob.json
```

You can load each character by changing the setting:

```json
"active_character": "alice"
```

This tells the application to load `alice.json`.

You can have multiple characters configured in your project and switch between them by changing this value.

---

## 2. Speech-to-Text (STT)

The STT section controls speech recognition.

Speech-to-text is what allows you to speak to your character. Your speech is converted into text, which is then passed to the LLM so it can generate a response.

```json
"stt": {
    "model": "medium"
}
```

### `model`

Specifies which Whisper model is used for speech recognition.

```json
"model": "medium"
```

Whisper comes in several model sizes, with different trade-offs between accuracy, processing speed, and resource usage.

Generally:

- Smaller models are faster and require fewer resources.
- Larger models are generally more accurate but take longer to process and require more resources.

You can change this depending on your hardware and how much processing time you're willing to tolerate.

**Tip:** I recommend using a smaller model if you want speech recognition to be faster. Larger models can take considerably longer to process your recordings.

---

## 3. Text-to-Speech (TTS)

The TTS section controls how your character's voice is generated.

These settings are passed to XTTS during inference, meaning they affect the generation of speech when your character responds.

```json
"tts": {
    "temperature": 0.65,
    "length_penalty": 1.0,
    "repetition_penalty": 10.0,
    "top_k": 50,
    "top_p": 0.8
}
```

### `temperature`

Controls the randomness of speech generation.

```json
"temperature": 0.65
```

Temperature influences how the model selects audio tokens during generation.

Higher values generally allow more variation, while lower values make generation more predictable.

### `length_penalty`

Controls the length preference of generated audio sequences.

```json
"length_penalty": 1.0
```

This influences how the model evaluates generated sequences based on their length.

### `repetition_penalty`

Controls the penalty applied to repeated tokens during generation.

```json
"repetition_penalty": 10.0
```

This helps encourage variation in the generated output and discourages repetitive generation.

### `top_k`

Controls the top-K sampling parameter used during speech generation.

```json
"top_k": 50
```

This is one of the sampling settings used by XTTS when generating audio.

### `top_p`

Controls the nucleus sampling parameter used during speech generation.

```json
"top_p": 0.8
```

This is another sampling setting used by XTTS.

**Important:** I recommend leaving these settings at their defaults unless you know what you're doing. Changing them can affect the generated voice and its behavior.

---

## 4. Audio Configuration

The audio section controls how audio is captured from your microphone.

```json
"audio": {
    "chunk_size": 960,
    "channels": 1,
    "sample_rate": 44100,
    "frames_per_buffer": 960,
    "threshold": 20,
    "timeout_length": 2.5,
    "input": true
}
```

### `chunk_size`

Determines how many audio frames are read from the microphone stream at a time.

```json
"chunk_size": 960
```

The application reads the audio stream in chunks rather than processing the entire recording at once.

This setting controls the size of those reads.

### `channels`

Specifies the number of audio channels used when recording.

```json
"channels": 1
```

For example:

- `1`: Mono audio.
- `2`: Stereo audio.

The default configuration uses mono audio.

### `sample_rate`

Specifies the microphone recording sample rate, measured in Hz.

```json
"sample_rate": 44100
```

The default configuration uses 44100 Hz (44.1 kHz).

Your selected audio device needs to support the configured sample rate.

### `frames_per_buffer`

Determines how many audio frames PyAudio uses per buffer when opening the microphone stream.

```json
"frames_per_buffer": 960
```

This is passed directly to PyAudio when the audio stream is initialized.

It is separate from `chunk_size`, which determines how many frames the application reads from the stream at a time.

### `threshold`

Determines how loud the audio needs to be before the application starts recording.

```json
"threshold": 20
```

The application uses this value to determine whether incoming audio is loud enough to be considered speech.

Increasing the threshold means the microphone needs to pick up a louder signal before recording begins.

Decreasing it makes the application more sensitive to quieter sounds.

### `timeout_length`

Determines how long the application waits when the audio is quiet.

```json
"timeout_length": 2.5
```

The default value is 2.5 seconds.

This allows the application to wait through short periods of silence without immediately ending the recording.

### `input`

Determines whether the PyAudio stream is opened for audio input.

```json
"input": true
```

When enabled, the stream can receive audio from your microphone.

This should generally remain set to `true` since microphone input is required for interactive character chat.

**Important:** Disabling this prevents the stream from being opened as an input stream. The current application configuration does not specify an output stream here, so leave this enabled.

---

## 5. LLM Configuration

The LLM section controls the language model responsible for generating your character's responses.

AI Character Chat uses GGUF models through `llama-cpp-python`.

This is the part of the application that handles the actual conversation, using your character's prompt and conversation history to generate responses.

```json
"llm": {
    "model": "Llama-3.2-1B-Instruct-NEO-SI-FI-IQ2_M-imat.gguf",
    "n_gpu_layers": -1,
    "low_vram": false,
    "n_ctx": 4096,
    "max_tokens": 20,
    "temperature": 0.8,
    "top_p": 0.9,
    "repeat_penalty": 1.15,
    "stop": null,
    "memory": -4
}
```

### `model`

Specifies which GGUF language model to load.

```json
"model": "Llama-3.2-1B-Instruct-NEO-SI-FI-IQ2_M-imat.gguf"
```

The model must be placed inside:

```text
models/llm/
```

The value should match the model's filename exactly, including the `.gguf` extension.

You can download GGUF-compatible models from [Hugging Face](https://huggingface.co/).

If you're unsure which model to choose, check out [[How to choose the right Llama GGUF model]].

### `n_gpu_layers`

Determines how many model layers are offloaded to the GPU.

```json
"n_gpu_layers": -1
```

Setting this to `-1` tells llama.cpp to offload all model layers to the GPU.

This can significantly improve performance compared to running the model entirely on the CPU.

**Tip:** The default configuration uses `-1`, which is recommended if you have enough GPU memory.

### `low_vram`

Enables the low-VRAM option provided by llama.cpp.

```json
"low_vram": false
```

This option is intended to reduce GPU memory usage.

In older llama.cpp implementations, it does this by avoiding the allocation of a GPU scratch buffer used for temporary results.

The trade-off is that it can reduce performance, particularly during prompt processing.

The exact behavior depends on the version of llama-cpp-python being used.

### `n_ctx`

Determines the context window size of the language model.

```json
"n_ctx": 4096
```

The context window determines how many tokens the model can process as context.

This includes the conversation history and the current prompt.

A larger context window allows the model to consider more conversation history, but also increases memory requirements.

### `max_tokens`

Determines the maximum number of tokens the LLM can generate in a single response.

```json
"max_tokens": 20
```

For example, setting this to `20` limits the model to generating a maximum of 20 tokens per response.

Increasing this value allows longer responses.

Decreasing it encourages shorter responses and can reduce generation time.

**Tip:** If your character consistently gives responses that are too short, this is one of the first settings worth checking.

### `temperature`

Controls the randomness of the LLM's responses.

```json
"temperature": 0.8
```

Higher values generally produce more varied and unpredictable responses.

Lower values generally produce more predictable and focused responses.

This can have a noticeable effect on your character's personality and conversational behavior.

### `top_p`

Controls nucleus sampling during text generation.

```json
"top_p": 0.9
```

This determines how the model selects tokens based on their cumulative probability.

Lower values restrict the selection to more likely tokens, while higher values allow more variety.

### `repeat_penalty`

Controls the penalty applied to repeated tokens.

```json
"repeat_penalty": 1.15
```

This helps prevent the model from repeatedly generating the same words or phrases.

Increasing this value makes the model more strongly discourage repetition.

Be careful not to increase it too much, as this can negatively affect response quality.

### `stop`

Specifies optional stop sequences for text generation.

```json
"stop": null
```

When set to `null`, no custom stop sequences are provided.

You can also provide a string or list of strings that tell the model when to stop generating.

For example:

```json
"stop": [
    "USER:",
    "SYSTEM:"
]
```

When the model encounters one of the configured stop sequences, generation stops.

### `memory`

Determines how many messages from the conversation history are retained.

```json
"memory": -4
```

This setting determines how much of the conversation the LLM remembers when generating its next response.

It counts messages from both the user and the LLM.

For example, `-4` means the application takes the last four messages from the conversation history.

The negative value is used because Python supports negative array indexing.

For example:

```python
messages[-4:]
```

This selects the last four entries in the `messages` list.

Increasing the amount of retained history allows the character to remember more of the conversation, but also uses more of the model's context window.

**Tip:** If you want your character to remember more of the conversation, you can increase the number of messages retained.

---

## Recommended Configuration

If you're just getting started, I recommend leaving most of these settings at their defaults.

The settings you're most likely to want to change are:

- `active_character`: Select which character to load.
- `stt.model`: Choose the Whisper model used for speech recognition.
- `llm.model`: Select your GGUF language model.
- `llm.max_tokens`: Control how long your character's responses can be.
- `llm.temperature`: Adjust the randomness of your character's responses.
- `llm.memory`: Adjust how much conversation history the model remembers.

The audio and TTS settings are best left alone unless you have a specific reason to change them.

---

## What's Next?

Now that you understand the runtime configuration, you're ready to explore the rest of AI Character Chat!

Here are some useful guides:

- [[Creating a character]] - Create and configure your own characters.
- [[How to write a good prompt]] - Learn how to write effective character prompts.
- [[How to choose the right Llama GGUF model]] - Find the right language model for your hardware.
- [[Interactive chat breakdown]] - Understand how the interactive chat works behind the scenes.
- [[Project structure]] - Explore the project's files and directories.

Happy chatting!