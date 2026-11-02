
# Testing

Welcome to the testing guide!

AI Character Chat is designed so that individual modules can be tested independently of the main application. This makes it much easier to identify problems, experiment with different settings, and make sure everything is working as expected.

Both the AI core and the dataset builder have testing modes that allow you to run individual components manually.

**Important:** Testing individual modules is different from running the entire application. These tests are intended to help you isolate problems and verify that specific components work correctly.

---

## 1. AI Core Testing

The AI core consists of several independent modules that can be tested manually.

The following modules have testing modes:

- `tts.py` - Tests text-to-speech synthesis.
- `llm.py` - Tests language model responses.
- `recorder.py` - Tests microphone recording.
- `player.py` - Tests audio playback.
- `stt.py` - Tests speech-to-text transcription.

### Running a Test

To test an individual module, navigate to its location in the project and execute the Python file directly.

For example:

```bash
python path/to/module.py
```

Make sure you're running the command from the project directory with your virtual environment activated.

### Testing the Recorder

The recorder test allows you to check whether your microphone is working correctly.

Run:

```bash
python path/to/recorder.py
```

The recorder loads its settings from `app.json` and starts listening.

It saves the resulting recording to:

```text
data/input/recorded.wav
```

This is useful for checking:

- Whether your microphone is detected.
- Whether audio is being recorded correctly.
- Whether your recording threshold is configured properly.
- Whether the recording is being saved successfully.

### Testing the Player

The player test allows you to play audio files from the input audio directory.

Run:

```bash
python path/to/player.py
```

You'll be prompted to enter the name of an audio file.

For example:

```text
Enter name of audio file for playback (or 'exit' to quit):
```

Enter the filename of an audio file inside:

```text
data/input/
```

The player will play the selected file.

You can continue entering filenames until you type `exit`.

This is useful for checking whether audio playback is working correctly.

### Testing the LLM

The LLM test allows you to interact directly with your configured language model without running the entire character chat.

Run:

```bash
python path/to/llm.py
```

The module loads the model using the testing configuration.

Once the model has loaded, you can enter messages directly into the terminal.

For example:

```text
You (type 'exit' to quit):
```

The LLM will generate and print a response.

You can continue chatting with it until you type `exit`.

This is useful for checking:

- Whether your GGUF model loads correctly.
- Whether GPU acceleration is working.
- Whether the model generates responses.
- How different generation settings affect its output.

### Testing TTS

The TTS test allows you to generate speech directly from text using a trained voice model.

Run:

```bash
python path/to/tts.py
```

The script accepts several optional command-line arguments:

| Argument | Description |
|---|---|
| `--model_path` | Path to the trained model checkpoint. |
| `--dataset` | Name or path of the dataset used to train the model. |
| `--output_path` | Location where the generated audio will be saved. |

If you don't provide these arguments, the script uses its default values.

Once the model has loaded, you'll be prompted to enter text:

```text
Enter text to synthesize (or 'exit' to quit):
```

Enter something you want the character to say.

The TTS module will synthesize the speech, save it to the specified output path, and automatically play the generated audio.

You can continue entering text until you type `exit`.

This is useful for checking:

- Whether your trained model loads correctly.
- Whether the dataset path is correct.
- Whether speech synthesis works.
- How the TTS generation settings affect the output.

### Testing STT

The STT test allows you to transcribe existing audio files using your configured speech-to-text model.

Run:

```bash
python path/to/stt.py
```

The module loads the model specified by the `stt.model` setting in `app.json`.

You'll be prompted to enter the name of an audio file:

```text
Enter name of audio file for transcription (or 'exit' to quit):
```

Enter the filename of an audio file inside:

```text
data/input/
```

The module will transcribe the audio and print the resulting text.

You can continue entering filenames until you type `exit`.

**Tip:** Smaller STT models generally take less time to process audio, although transcription quality may vary.

---

## 2. Training

Unlike the other AI core modules, `train.py` does not have a separate testing mode.

Instead, you run it when you actually want to train a TTS model.

For information about configuring and starting a training session, see [[Running a Training Session]].

For information about the available training settings, see [[XTTS Training Configuration]].

---

## 3. Dataset Builder Testing

The dataset builder also allows you to test its individual modules independently.

However, there is one important difference compared to the AI core.

**The dataset builder modules depend on the output of previous modules.**

This means you cannot simply run them in any order.

The correct execution order is:

<escape>1.</escape> `speaker_separator.py`

<escape>2.</escape> `audio_chunker.py`

<escape>3.</escape> `dataset_builder.py`

Each module processes the output of the previous one.

**Important:** You must run the previous module successfully before attempting to test the next one. Otherwise, the required input files may not exist.

### Testing the Speaker Separator

The speaker separator is the first stage of the dataset builder pipeline.

It handles speaker diarization and audio cleaning.

Run:

```bash
python path/to/speaker_separator.py
```

You'll be prompted to enter the name of an audio file:

```text
Enter the name of the input audio file:
```

Enter the filename of an audio recording inside:

```text
data/input/
```

The module loads its settings from `dataset_builder.json` and processes the recording.

It uses the configured diarization device, batch size, compute type, and audio normalization settings.

If `clean_audio` is enabled, the audio is also processed using DeepFilterNet3 to remove background noise.

Once the process finishes, the resulting files are available for the next pipeline stage.

**Important:** Make sure this stage completes successfully before running the audio chunker.

### Testing the Audio Chunker

The audio chunker is the second stage of the dataset builder.

It takes the output from the speaker separator and splits the audio into smaller chunks suitable for TTS training.

Run:

```bash
python path/to/audio_chunker.py
```

The module loads its settings from `dataset_builder.json`.

It uses the configured:

- Minimum chunk duration.
- Maximum chunk duration.
- Ideal chunk duration.
- Minimum silence duration.
- Chunking weights.

These settings determine how the audio is divided into individual clips.

The chunker relies on the output generated by the speaker separator, so make sure you've successfully completed the previous stage first.

Once it finishes, the generated audio chunks are ready for the final stage.

### Testing the Dataset Builder

The dataset builder is the final stage of the pipeline.

It takes the processed audio chunks and packages them into an LJSpeech-compatible dataset.

Run:

```bash
python path/to/dataset_builder.py
```

The module loads the dataset name and cache settings from `dataset_builder.json`.

It then generates the dataset using the output of the previous stages.

The resulting dataset can be used for XTTS training.

For more information about the dataset generation process, see [[Creating a Dataset]] and [[Dataset Builder Breakdown]].

---

## 4. Testing the Entire Dataset Pipeline

If you want to test the entire dataset builder rather than individual modules, simply run the application and select:

**Prepare the dataset for TTS training**

This executes the pipeline automatically in the correct order:

1. Speaker separation and audio cleaning.
2. Audio chunking.
3. Dataset generation.

This is the recommended way to prepare a dataset normally.

Manual testing is mainly useful when you're developing the project, investigating errors, or trying to identify which stage of the pipeline is causing a problem.

---

## 5. Troubleshooting Testing Issues

If a module fails during testing, here are a few things worth checking.

### Configuration Problems

Make sure the relevant configuration file exists and contains valid settings.

- `app.json` - Used by the AI core modules.
- `dataset_builder.json` - Used by the dataset builder modules.
- `tts_training.json` - Used for TTS training.

See [[Runtime Configuration]], [[Dataset Builder Configuration]], and [[XTTS Training Configuration]] for more information.

### Missing Files

Some modules require files generated by previous stages.

For example, the audio chunker requires the speaker separator to have run successfully.

Similarly, the dataset builder requires the audio chunker to have generated its output.

### Model Problems

If a model fails to load, check that:

- The model files exist.
- The configured paths are correct.
- Your dependencies are installed.
- Your GPU is available and CUDA is configured correctly.

### Audio Problems

If you're having trouble with recording or playback, check your Windows audio devices and make sure the correct microphone and speakers are selected.

Also make sure FFmpeg is installed and accessible through your system's `PATH` if you're working with audio processing modules that require it.

---

## What's Next?

Now that you know how to test individual components, you can start investigating problems and experimenting with different parts of the project.

Here are some other useful guides:

### Troubleshooting

- [[Debugging]]
- [[Getting Started]]

### Configuration

- [[Runtime Configuration]]
- [[Dataset Builder Configuration]]
- [[XTTS Training Configuration]]

### Understanding the Project

- [[Project Structure]]
- [[Interactive Chat Breakdown]]
- [[Dataset Builder Breakdown]]
- [[Training Pipeline Breakdown]]

Happy testing!
