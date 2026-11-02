
# Getting Started

Welcome to AI Character Chat!

This guide will walk you through setting up the project, creating your first character, preparing a voice dataset, training a TTS model, and finally running the interactive chat.

There are quite a few steps involved, so don't worry if things seem a little complicated at first. Just follow the guide in order, and you should have everything up and running!

## What You'll Need

Before getting started, make sure you have:

- **Windows 10/11**
- **An NVIDIA GPU** (CPU support is planned for the future.)
- **[uv](https://docs.astral.sh/uv/)** (version `0.13.x` or newer)
- **[FFmpeg](https://ffmpeg.org/)** (Required for audio processing through PyDub.)
- **A [Hugging Face account](https://huggingface.co/join)**
- **An LLM GGUF model** (we'll download this later.)
- **An audio recording** of the voice you want to use for your character.

You'll also need enough disk space for your LLM, audio datasets, and trained TTS models.

---

## 1. Installing the Project

First, let's get the project onto your computer.

### Installing uv

This project uses `uv` to manage its Python environment and dependencies.

If you haven't installed it already, open PowerShell and run:

```powershell
powershell -ExecutionPolicy ByPass -c "irm https://astral.sh/uv/install.ps1 | iex"
```

### Installing FFmpeg

AI Character Chat uses [PyDub](https://github.com/jiaaro/pydub) for audio processing. PyDub requires FFmpeg to handle audio files, so you'll need to install it before using the dataset builder.

1. Download FFmpeg from the [official FFmpeg website](https://ffmpeg.org/download.html).
2. Follow the Windows installation instructions.
3. Make sure FFmpeg's `bin` directory is added to your Windows `PATH` environment variable.
4. Open a **new terminal** and run:

   ```powershell
   ffmpeg -version
   ```

If FFmpeg is installed correctly, you should see its version information.

**Important:** Make sure FFmpeg is accessible from your terminal before continuing. Without it, the dataset builder may not be able to process your audio recordings.

### Cloning the Repository

Open a terminal and run:

```bash
git clone https://github.com/roboticsequalsfun/ai-character-chat
```

Navigate into the project directory:

```bash
cd ai-character-chat
```

### Installing Dependencies

Install the project dependencies:

```bash
uv sync
```

Once that's finished, install PyTorch with CUDA support:

```bash
uv pip install torch torchvision torchaudio --index-url https://download.pytorch.org/whl/cu121
```

That's it for the initial installation!

---

## 2. Setting Up Hugging Face

The project uses Hugging Face for authentication and speaker diarization.

First, log in to your Hugging Face account:

```bash
hf auth login
```

Follow the instructions to authenticate.

Next, create an access token:

[Create a Hugging Face Access Token](https://huggingface.co/settings/tokens)

You'll need to add this token as a Windows environment variable.

1. Open Windows Environment Variables.
2. Create a new user environment variable.
3. Set the following:

   - **Variable name:** `PYANNOTE_KEY`
   - **Variable value:** Your Hugging Face access token.

The `PYANNOTE_KEY` variable is used by the dataset builder for speaker diarization.

Speaker diarization is what allows the dataset builder to distinguish between different speakers in an audio recording.

**Note:** You must also accept the model's access conditions and complete any required information on the [Pyannote Speaker Diarization model page](https://huggingface.co/pyannote/speaker-diarization-3.0) before using the dataset builder.

---

## 3. Downloading an LLM

AI Character Chat uses GGUF models for its language model (LLM).

Unlike the TTS training files, you'll need to download your GGUF model manually.

You can find GGUF models on:

[Hugging Face](https://huggingface.co/)

If you're unsure which model to choose, check out [[Choosing an LLM]].

Once you've downloaded a model, place it inside:

```text
models/llm/
```

Remember or copy the exact filename. You'll need it later!

---

## 4. Understanding the Configuration Files

Before creating your character, it's useful to understand how the project is configured.

There are three main configuration files you'll be working with:

### app.json

Located in:

```text
configs/app.json
```

This file contains everything needed to configure the interactive character chat.

It controls things such as:

- Which character is currently active.
- Which LLM model to use.
- Speech-to-text (STT) settings.
- Text-to-speech (TTS) settings.
- Audio input and processing settings.

For now, the two most important settings are:

- **`active_character`:** The character you want to load.
- **`llm.model`:** The filename of your downloaded GGUF model.

You can learn more about the available settings in [[Runtime Configuration]].

### dataset_builder.json

This file controls the dataset builder.

It contains settings for audio processing, speaker diarization, and dataset generation.

You can learn more about the available settings in [[Dataset Builder Configuration]].

The dataset builder takes an audio recording, identifies the different speakers, processes the audio, and generates a dataset in LJSpeech format.

You can provide a recording containing multiple speakers. The pipeline will handle speaker diarization and generate the dataset for the selected speaker.

**One important thing:** The `name` parameter determines the name of the dataset being created. The pipeline allows you to create a separate dataset for each character.

You can find more information in:

- [[Dataset Builder Configuration]]
- [[Creating a Dataset]]
- [[Dataset Builder Breakdown]]

### tts_training.json

This file contains the configuration required for TTS model training.

It tells the training script which dataset to use, which speaker to train on, and how to identify the training run.

The most important settings are:

```json
{
    "run_name": "character_voice",
    "project_name": "character_training",
    "run_description": "GPT XTTS training",
    "dataset": {
        "formatter": "ljspeech",
        "dataset_name": "character",
        "speaker": 1,
        "meta_file_train": "speaker_1.csv",
        "language": "en"
    }
}
```

Here's what each setting does:

- **`run_name`:** The name assigned to this particular training run.
- **`project_name`:** The name of the training project.
- **`run_description`:** A short description of the training run.
- **`formatter`:** The dataset format. Leave this as `"ljspeech"`.
- **`dataset_name`:** The name of the dataset you want to train on. This should match the dataset generated by the dataset builder.
- **`speaker`:** The speaker ID you want to train on.
- **`meta_file_train`:** The metadata CSV file associated with your selected speaker.
- **`language`:** The language of the training dataset. Currently, only English is supported, so leave this set to `"en"`.

**Important:** Make sure `dataset_name`, `speaker`, and `meta_file_train` correspond to the dataset you generated. If you created a dataset for a different character, update these values accordingly.

The training script also downloads the necessary files for you, so you don't need to manually download all the training dependencies and model files.

For more information, see:

- [[XTTS Training Configuration]]
- [[Training a Voice Model]]
- [[Training Pipeline Breakdown]]

---

## 5. Creating Your First Character

Now that the project is installed and configured, it's time to create your first character!

A character consists of four main components:

1. **Character JSON:** Connects all the different parts of your character.
2. **Character Prompt:** Defines who your character is, their personality, and their background.
3. **Voice Model:** The trained TTS model that gives your character a voice.
4. **Training Dataset:** The dataset used to train the voice model, which XTTS also needs during runtime.

### Creating the Character JSON

1. Navigate to `configs/characters/`.
2. Find `template.json` and make a copy.
3. Rename the copied file to your character's name. For example, `trump.json`.
4. Open the new JSON file in your favorite text editor.

You'll need to configure the following parameters:

- **`name`:** Your character's name.
- **`character_prompt`:** The filename of your character's prompt `.txt` file.
- **`voice_model`:** The path to your trained TTS model checkpoint.
- **`training_dataset`:** The name of the dataset used to train your voice model.

We'll configure the voice model and dataset after training. For now, you can set up the character name and prompt.

### Writing Your Character Prompt

Navigate to:

```text
configs/prompts/characters/
```

Create a new `.txt` file named after your character.

For example:

```text
trump.txt
```

Write a description of who your character is, their personality, interests, and background.

For more detailed advice, check out [[Writing Character Prompts]].

Once you've created the prompt, make sure the `"character_prompt"` parameter in your character JSON points to the correct filename.

For a complete guide, see [[Creating Characters]].

---

## 6. Preparing Your Voice Dataset

Now we need to give your character a voice!

Before training a TTS model, you'll need an audio recording of the voice you want to use.

The dataset builder can process a single audio file containing either one speaker or multiple speakers.

We recommend using at least **5 minutes of audio** for the best results. Recordings can contain multiple speakers, but try to choose audio with as few speakers as possible and minimal background noise. This will help produce a cleaner dataset and a higher-quality voice model.

### Configuring the Dataset Builder

Open:

```text
dataset_builder.json
```

Configure the following settings:

- **`name`:** The name of the dataset you want to create. Usually, this should match your character.
- **`diarization.audio_file`:** The audio recording you want to process.
- **`diarization.device`:** The device used for speaker diarization. The default configuration uses CUDA.

You can leave the other settings at their defaults initially.

### Running the Dataset Builder

Once you've configured everything:

1. Open a terminal in the project directory.
2. Activate your virtual environment.
3. Run the application:

   ```bash
   python -m character_chat
   ```

4. Select **Prepare the dataset for TTS training** from the menu.
5. Wait for the pipeline to finish processing your recording.

The dataset builder will handle the audio processing, speaker diarization, and dataset generation automatically.

It will also create the necessary LJSpeech dataset structure for you.

You don't need to manually organize the generated audio files!

For more information, see [[Creating a Dataset]] and [[Dataset Builder Breakdown]].

---

## 7. Training Your TTS Model

Now that you have a dataset, it's time to train your voice model!

### Configuring Your Training

Open:

```text
tts_training.json
```

Find the `dataset` section and make sure it points to the dataset you just created.

For example, if your dataset is called `trump` and you're training speaker 1, your configuration might look like:

```json
"dataset": {
    "formatter": "ljspeech",
    "dataset_name": "trump",
    "speaker": 1,
    "meta_file_train": "speaker_1.csv",
    "language": "en"
}
```

Make sure the dataset name, speaker ID, and metadata filename match the files generated by the dataset builder.

You can also adjust the other training settings if necessary, but the defaults are a good starting point.

**Note:** AI Character Chat currently only supports English for TTS training. Support for additional languages may be added in the future.

### Starting Training

1. Run the application:

   ```bash
   python -m character_chat
   ```

2. Select **Train the TTS model** from the menu.
3. Wait for the training process to initialize.
4. Allow the training process to finish.

The training script will automatically download the necessary files and begin training using your configured dataset.

**Important:** At the end of training, pay attention to which checkpoint the training process identifies as the best model.

Don't automatically assume that the file is called `best_model.pth`. Use the checkpoint indicated by the training process.

You'll need this checkpoint later when configuring your character JSON.

For a more detailed guide, see [[Training a Voice Model]].

---

## 8. Connecting Everything Together

You're almost there!

Now that you've trained your voice model, we need to connect it to your character.

Open your character JSON file inside:

```text
configs/characters/
```

Find the following parameters:

- **`voice_model`:** Set this to the path of your best trained model checkpoint.
- **`training_dataset`:** Set this to the name of the dataset you used during training.

Make sure both values point to the correct locations.

### Selecting Your Character

Finally, open:

```text
configs/app.json
```

Find the `"active_character"` parameter.

Change its value to the character you want to load.

For example:

```json
"active_character": "trump"
```

Make sure this matches the character identifier expected by your character configuration.

You can have multiple characters in your project and switch between them by changing this setting.

---

## 9. Running the Interactive Chat!

Congratulations! You've made it through the setup.

Before launching the chat, make sure:

- [ ] Your GGUF model is inside `models/llm/`.
- [ ] Your `app.json` points to the correct GGUF model.
- [ ] Your character JSON is configured correctly.
- [ ] Your character prompt exists and is linked correctly.
- [ ] Your trained TTS model exists and is linked correctly.
- [ ] Your training dataset is configured correctly.
- [ ] Your Hugging Face authentication and `PYANNOTE_KEY` are set up.

Now, open a terminal in the project directory, activate your virtual environment, and run:

```bash
python -m character_chat
```

You'll be presented with a menu:

1. Run the interactive character chat
2. Prepare the dataset for TTS training
3. Train the TTS model
4. Exit

Select **Run the interactive character chat**.

Wait for the models to load. Once everything is ready, press Enter when prompted.

And that's it!

**You just need to talk, wait, listen, and repeat.**

When the application displays `Listening`, that's your cue to speak.

Enjoy chatting with your character!

---

## What's Next?

Now that you've got everything running, here are some pages worth checking out:

### Creating Better Characters

- [[Creating Characters]]
- [[Writing Character Prompts]]
- [[Choosing an LLM]]

### Training Better Voices

- [[Creating a Dataset]]
- [[Training a Voice Model]]

### Understanding the Project

- [[Interactive Chat Breakdown]]
- [[Training Pipeline Breakdown]]
- [[Project Structure]]

### Configuration

- [[Dataset Builder Configuration]]
- [[XTTS Training Configuration]]
- [[Runtime Configuration]]

Happy chatting!
