
# Creating a Dataset

Welcome to the dataset creation guide!

Before you can train a TTS voice model, you'll need to prepare an audio dataset. Thankfully, AI Character Chat makes this process relatively straightforward.

The built-in dataset builder automatically handles audio conversion, speaker diarization, audio cleaning, chunking, and dataset organization.

You don't need to manually split recordings, create metadata files, or organize audio clips. The pipeline takes care of all of that for you!

Let's get started.

---

## 1. Preparing Your Audio

First, you'll need an audio recording containing the voice you want to use for your character.

### Choosing Your Recording

You can use practically any audio format. The dataset builder automatically converts your recording into the required format.

Some examples include:

- WAV
- MP3
- FLAC
- M4A
- Other supported audio formats.

We recommend having at least **5 minutes of audio** for the best results.

A few things to keep in mind when choosing your recording:

- Try to find recordings with minimal background noise.
- Avoid recordings with excessive music or other distracting sounds.
- Recordings can contain multiple speakers, but fewer speakers generally make it easier to obtain a clean dataset.
- Try to find recordings where your desired speaker talks clearly and consistently.

**Don't worry if your recording contains multiple speakers!** The dataset builder uses speaker diarization to distinguish between them automatically.

### Placing Your Audio File

Navigate to:

```text
data/raw/audio/
```

Place your audio recording inside this directory.

For example:

```text
data/
└── raw/
    └── audio/
        └── trump.wav
```

Remember the filename. You'll need it when configuring the dataset builder.

---

## 2. Configuring the Dataset Builder

Now that you've prepared your recording, it's time to configure the dataset builder.

Open:

```text
dataset_builder.json
```

This file contains all the settings required to process your recording and generate an LJSpeech-compatible dataset.

### Important Settings

There are a few settings you should know about.

**`name`**

```json
"name": "trump"
```

This determines the name of your generated dataset.

For example, setting this to `"trump"` will create a dataset inside:

```text
data/dataset/trump/
```

You can create multiple datasets for different characters by changing this value.

**`clean_audio`**

```json
"clean_audio": true
```

Determines whether the pipeline performs its audio-cleaning step.

- `true`: Cleans the audio.
- `false`: Skips audio cleaning.

We recommend leaving this enabled.

**`diarization.audio_file`**

```json
"audio_file": "trump.wav"
```

This specifies the audio recording you want to process.

Simply enter the filename of your recording. You don't need to provide the entire path because the pipeline automatically looks inside `data/raw/audio/`.

**`diarization.device`**

```json
"device": "cuda"
```

Determines which device is used for speaker diarization.

The default configuration uses CUDA, which requires a compatible NVIDIA GPU.

### Other Settings

The configuration also includes audio chunking and diarization settings.

These control things such as:

- Maximum and minimum audio chunk duration.
- Ideal chunk duration.
- Silence detection.
- Audio padding.
- Diarization batch size.
- Audio processing precision.

You can find more information about these settings in [[Dataset config]].

**Recommendation:** If you're just getting started, leave these settings at their defaults. The pipeline is designed to handle the processing automatically.

---

## 3. Running the Dataset Builder

Once you've configured everything, you're ready to generate your dataset!

1. Open a terminal in your project directory.
2. Activate your virtual environment.
3. Run the application:

   ```bash
   python -m character_chat
   ```

4. Select **Prepare the dataset for TTS training** from the menu.
5. The dataset builder will automatically begin processing your recording.

The pipeline will handle everything, including:

- Audio conversion.
- Audio cleaning (if enabled).
- Speaker diarization.
- Audio chunking.
- Volume normalization.
- Dataset generation.

You'll see progress information in your terminal while the pipeline runs.

Once processing has finished, the application will display a `[Done]` message.

That's it! Your dataset has been generated.

---

## 4. Understanding Your Generated Dataset

Your dataset will automatically be saved inside:

```text
data/dataset/
```

The name of the folder corresponds to the `name` parameter in `dataset_builder.json`.

For example, if your dataset is named `trump`, you'll get something similar to:

```text
data/
└── dataset/
    └── trump/
        ├── speaker_0.csv
        ├── speaker_1.csv
        ├── wavs/
        │   ├── speaker_0/
        │   │   ├── chunk_0000.wav
        │   │   ├── chunk_0001.wav
        │   │   └── ...
        │   └── speaker_1/
        │       ├── chunk_0000.wav
        │       ├── chunk_0001.wav
        │       └── ...
```

The exact number of speakers and audio chunks will depend on your original recording.

### Speaker Folders

The dataset builder automatically identifies speakers in your recording.

Each detected speaker gets their own folder inside `wavs/`.

For example:

- `speaker_0/`
- `speaker_1/`
- `speaker_2/`

Each folder contains the audio chunks belonging to that speaker.

### Metadata Files

The pipeline also generates a separate CSV metadata file for each speaker.

For example:

- `speaker_0.csv`
- `speaker_1.csv`
- `speaker_2.csv`

These files contain the information required by the LJSpeech formatter during TTS training.

You don't need to create or edit these files manually.

**Important:** Even if your original recording contains multiple speakers, the pipeline generates one dataset containing all detected speakers. You choose which speaker to train on later.

---

## 5. Choosing a Speaker for Training

Now that your dataset is ready, you'll need to decide which speaker you want your TTS model to learn from.

Open:

```text
tts_training.json
```

Find the `dataset` section:

```json
"dataset": {
    "formatter": "ljspeech",
    "dataset_name": "trump",
    "speaker": 1,
    "meta_file_train": "speaker_1.csv",
    "language": "en"
}
```

There are three important settings here:

- **`dataset_name`:** The name of the dataset you generated. This should match the folder name inside `data/dataset/`.
- **`speaker`:** The speaker ID you want to train on.
- **`meta_file_train`:** The metadata CSV file associated with that speaker.

For example, if you want to train using `speaker_1`, configure the corresponding speaker ID and metadata file.

You can change these settings whenever you want to train a different speaker from the same dataset.

**Note:** Currently, AI Character Chat only supports English for TTS training.

For more information, see [[Training config]] and [[Running a training session]].

---

## You're Done!

Congratulations! You've successfully created your first TTS dataset.

You can now move on to training your voice model.

For the next step, check out:

- [[Running a training session]] - Learn how to train your TTS model.
- [[Training config]] - Learn about the available training settings.
- [[Training breakdown]] - Understand how the training pipeline works.

Happy training!