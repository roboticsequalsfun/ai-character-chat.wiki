
# Dataset Configuration

The dataset builder uses `dataset_builder.json` to control how audio recordings are processed and converted into an LJSpeech-compatible dataset.

This configuration file contains settings for general dataset generation, audio chunking, and speaker diarization.

In this guide, we'll go through each setting and explain what it does, how it affects the dataset builder, and which values you might want to change.

---

## 1. General Settings

These settings control the overall dataset generation process.

```json
{
    "name": "character",
    "cache_run": true,
    "clean_audio": true
}
```

### `name`

Determines the name of the dataset being generated.

For example:

```json
"name": "character"
```

This will create a dataset named `character`.

You can use this to create separate datasets for different characters or speakers.

**Tip:** It's generally a good idea to name your dataset after the character whose voice you're training.

### `cache_run`

Determines whether intermediate processing data is organized into a dedicated run folder.

When enabled, the dataset builder saves the intermediate files generated during processing and moves them into:

```text
data/temp/runs/
```

This keeps the intermediate data from different runs organized and makes it easier to inspect individual processing runs.

### `clean_audio`

Determines whether background noise reduction is applied to the source audio.

When enabled, the dataset builder uses **DeepFilterNet3** to remove background noise from the recording.

This can help improve dataset quality by reducing unwanted background sounds before the audio is processed further.

**Note:** Noise reduction cannot fix every recording. Starting with relatively clean audio will generally produce better results.

---

## 2. Audio Chunking

The audio chunking section controls how the source recording is divided into smaller audio clips.

These clips are subsequently processed and used to generate the final dataset.

```json
"audio_chunking": {
    "max_chunk_duration": 10,
    "min_chunk_duration": 5.0,
    "ideal_chunk_duration": 7.0,
    "min_silence_duration": 0.01,
    "padding": 0,
    "weights": {
        "max": 0.5,
        "min": 0.5,
        "ideal": 1,
        "silence": 2
    }
}
```

### `max_chunk_duration`

The maximum allowed duration of an individual audio chunk, measured in seconds.

For example:

```json
"max_chunk_duration": 10
```

This means the chunking algorithm will try to keep individual clips at or below 10 seconds.

### `min_chunk_duration`

The minimum desired duration of an individual audio chunk, measured in seconds.

For example:

```json
"min_chunk_duration": 5.0
```

This tells the chunking algorithm to avoid creating clips shorter than 5 seconds whenever possible.

### `ideal_chunk_duration`

The preferred duration of an individual audio chunk, measured in seconds.

For example:

```json
"ideal_chunk_duration": 7.0
```

The chunking algorithm attempts to find split points that produce clips as close to 7 seconds as possible.

This value works alongside the minimum and maximum durations to determine suitable chunk sizes.

### `min_silence_duration`

The minimum duration of silence required for a potential audio split, measured in seconds.

For example:

```json
"min_silence_duration": 0.01
```

The chunking algorithm uses silence when evaluating potential places to split the recording.

Longer periods of silence can provide better opportunities to separate speech naturally, helping avoid cutting words or sentences in half.

### `weights`

Controls how important each individual scoring factor is when the chunking algorithm evaluates potential split points.

```json
"weights": {
    "max": 0.5,
    "min": 0.5,
    "ideal": 1,
    "silence": 2
}
```

Each weight determines how much influence its corresponding scoring factor has on the final score.

The available weights are:

- **`max`:** Controls the importance of how far the resulting chunk duration is from the maximum duration.
- **`min`:** Controls the importance of how far the resulting chunk duration is from the minimum duration.
- **`ideal`:** Controls the importance of how close the resulting chunk duration is to the ideal duration.
- **`silence`:** Controls the importance of the amount of silence available at a potential split point.

The scoring factors are multiplied by their respective weights when evaluating potential split points.

For example, the default configuration gives silence a weight of `2`, while the minimum and maximum factors both have weights of `0.5`.

This makes silence a more influential factor when selecting split points.

**Tip:** You generally shouldn't need to change these values unless you want to experiment with how the chunking algorithm selects its split points.

### `padding`

This setting is currently unused and can be ignored.

---

## 3. Speaker Diarization

The diarization section contains settings related to identifying and processing different speakers within an audio recording.

```json
"diarization": {
    "device": "cuda",
    "batch_size": 8,
    "compute_type": "float16",
    "audio_file": "Trump_WEF_2018.wav",
    "target_level": -20.0
}
```

### `device`

Determines which processing device is used for speaker diarization.

For example:

```json
"device": "cuda"
```

The current implementation requires CUDA, meaning an NVIDIA GPU is needed.

**Note:** CPU support is planned for a future update, but for now, you should leave this set to `"cuda"`.

### `batch_size`

Controls how many audio segments are processed simultaneously during transcription.

For example:

```json
"batch_size": 8
```

This means the transcription process will process batches of up to 8 audio segments.

Increasing the batch size may improve processing throughput, but it also increases memory usage.

If you encounter GPU memory issues, you may need to reduce this value.

### `compute_type`

Determines the numerical precision used during processing.

For example:

```json
"compute_type": "float16"
```

The default value uses 16-bit floating-point precision.

This can help reduce GPU memory usage compared to full 32-bit floating-point precision.

**Tip:** Unless you have a specific reason to change it, leaving this at `"float16"` is recommended.

### `audio_file`

Specifies the source audio recording that the dataset builder should process.

For example:

```json
"audio_file": "Trump_WEF_2018.wav"
```

This tells the dataset builder which recording to use.

Make sure the file exists in the expected location and that the filename matches exactly.

### `target_level`

Determines the target audio level used when normalizing the recording.

For example:

```json
"target_level": -20.0
```

The dataset builder normalizes the audio to the specified target level.

This helps maintain consistent audio volume throughout the processing pipeline.

**Note:** This setting isn't exclusive to speaker diarization. It applies to audio processing more generally, so it may be moved outside the `diarization` section in a future update.

---

## Recommended Configuration

If you're just getting started, the default configuration is a good starting point.

```json
{
    "name": "character",
    "cache_run": true,
    "clean_audio": true,

    "audio_chunking": {
        "max_chunk_duration": 10,
        "min_chunk_duration": 5.0,
        "ideal_chunk_duration": 7.0,
        "min_silence_duration": 0.01,
        "padding": 0,
        "weights": {
            "max": 0.5,
            "min": 0.5,
            "ideal": 1,
            "silence": 2
        }
    },

    "diarization": {
        "device": "cuda",
        "batch_size": 8,
        "compute_type": "float16",
        "audio_file": "Trump_WEF_2018.wav",
        "target_level": -20.0
    }
}
```

You can generally leave most settings at their defaults and only change the dataset name and source audio file.

---

## What's Next?

Now that you understand the dataset builder configuration, you're ready to prepare your first voice dataset!

Check out these guides for more information:

- [[Creating a dataset]] – Learn how to prepare an audio recording and generate a dataset.
- [[Dataset builder breakdown]] – Understand how the dataset builder works behind the scenes.
- [[Training config]] – Learn how to configure TTS model training.
- [[Running a training session]] – Learn how to train your custom voice model.

Happy dataset building!
