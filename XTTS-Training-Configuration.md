
# XTTS Training Configuration

The XTTS training configuration is stored in `tts_training.json`.

This file controls how your custom TTS voice model is trained, including which dataset to use, how many training epochs to run, batch sizes, checkpoint saving, optimization, and various XTTS model settings.

There are quite a few settings in this file, but don't worry! Most of them can be left at their default values.

In this guide, we'll go through each section and explain what the settings do, how they affect training, and which ones you might want to change.

---

## 1. Run Information

These settings control how your training run is identified and organized.

### `run_name`

The name assigned to the individual training run.

```json
"run_name": "character_voice"
```

This helps identify a particular training run in the output files and logging dashboard.

You can change this to something more descriptive if you want to keep track of different experiments.

### `project_name`

The name assigned to the overall training project.

```json
"project_name": "character_training"
```

This is primarily used to organize training runs in the logging dashboard.

### `run_description`

A short description of the training run.

```json
"run_description": "GPT XTTS training"
```

You can use this to describe what you're training or any particular changes you've made to the configuration.

---

## 2. Dataset Configuration

The dataset section tells XTTS which dataset to use for training.

```json
"dataset": {
    "formatter": "ljspeech",
    "dataset_name": "character",
    "speaker": 1,
    "meta_file_train": "speaker_1.csv",
    "language": "en"
}
```

### `formatter`

Specifies the dataset format used by XTTS.

```json
"formatter": "ljspeech"
```

AI Character Chat generates datasets in the LJSpeech format, so this should be left as `"ljspeech"`.

### `dataset_name`

The name of the dataset you want to train on.

```json
"dataset_name": "character"
```

This should match the name of the dataset you generated using the dataset builder.

For example, if your dataset builder configuration contains:

```json
"name": "character"
```

Then your training configuration should contain:

```json
"dataset_name": "character"
```

**Important:** Make sure these names match. Otherwise, the training script won't be able to find your dataset.

### `speaker`

Specifies which speaker XTTS should use from the dataset.

```json
"speaker": 1
```

The dataset builder packages all detected speakers into a single dataset. Each speaker is assigned an ID, allowing you to select which speaker you want to train on.

For example, if your recording contains three different speakers, your generated dataset might contain:

- Speaker 1
- Speaker 2
- Speaker 3

Setting this value to `1` tells XTTS to use Speaker 1 for training.

**Important:** This is the speaker ID inside your generated dataset, not the character's name.

### `meta_file_train`

Specifies the metadata CSV file containing the training samples for the selected speaker.

```json
"meta_file_train": "speaker_1.csv"
```

The dataset builder generates separate metadata files for each speaker.

Make sure this filename corresponds to the speaker you selected with the `speaker` setting.

For example:

| Speaker | Metadata file |
|---|---|
| Speaker 1 | `speaker_1.csv` |
| Speaker 2 | `speaker_2.csv` |
| Speaker 3 | `speaker_3.csv` |

If you change the selected speaker, make sure to update this setting as well.

**Note:** I do want to combine the two so it makes it much less confusing. 

### `language`

Specifies the language of the training dataset.

```json
"language": "en"
```

Currently, AI Character Chat only supports English for XTTS training.

Leave this set to `"en"`.

Support for additional languages may be added in a future update.

---

## 3. Training Settings

These settings control the overall training process.

### `epochs`

Determines how many times the training process goes through the training dataset.

```json
"epochs": 40
```

One epoch represents one complete pass through the training dataset.

Increasing the number of epochs gives the model more opportunities to learn from your dataset, but more training isn't necessarily better.

Training for too long can cause overfitting, where the model becomes too specialized in the training data.

**Tip:** I recommend keeping the epoch count below 100. In my experience, somewhere between 20 and 60 epochs tends to produce good results.

### `batch_size`

Determines how many training samples are processed together in a single batch.

```json
"batch_size": 3
```

This means the model processes 3 training samples at a time.

Increasing the batch size can improve training efficiency, but it also increases GPU memory usage.

If you encounter CUDA out-of-memory errors, reducing this value may help.

### `batch_group_size`

Controls how training batches are grouped together during data loading.

```json
"batch_group_size": 3
```

This setting is used by the Coqui Trainer when organizing batches.

It is separate from `batch_size`, which determines how many samples are processed in each batch.

Unless you know what you're doing, it's best to leave this at its default value.

### `eval_batch_size`

Determines how many evaluation samples are processed together during evaluation.

```json
"eval_batch_size": 3
```

This works similarly to `batch_size`, but applies to the evaluation process rather than training.

Increasing this value can improve evaluation throughput, but also requires more GPU memory.

### `eval_split_max_size`

Determines the maximum number of samples that can be included in the evaluation dataset.

```json
"eval_split_max_size": 256
```

The training pipeline separates some samples from the dataset for evaluation.

These samples are used to monitor how well the model performs on data that isn't being used directly for training.

This setting limits the size of that evaluation split.

### `grad_accum_steps`

Controls the number of training steps over which gradients are accumulated before updating the model's weights.

```json
"grad_accum_steps": 84
```

Gradient accumulation allows you to simulate a larger batch size without needing to fit the entire batch into GPU memory at once.

For example, with the default configuration:

- Batch size: `3`
- Gradient accumulation steps: `84`
- Effective batch size: `252`

This is calculated by multiplying the batch size by the gradient accumulation steps.

**Tip:** If you change `batch_size`, you may want to adjust `grad_accum_steps` accordingly.

---

## 4. Data Loading Settings

These settings control how training data is loaded and processed.

### `num_loader_workers`

Determines how many worker processes are used to load training data.

```json
"num_loader_workers": 8
```

Increasing this value can help improve data loading performance by allowing multiple workers to prepare samples simultaneously.

However, more workers also consume additional system resources.

If you encounter problems with data loading or excessive CPU usage, try reducing this value.

---

## 5. Evaluation Settings

These settings control how the model is evaluated during training.

### `print_eval`

Determines whether evaluation information is printed during training.

```json
"print_eval": true
```

When enabled, evaluation information is printed to the terminal.

This can be useful for keeping track of how the model is performing.

### `start_with_eval`

Determines whether an evaluation is performed before training begins.

```json
"start_with_eval": true
```

When enabled, the model performs an initial evaluation before starting the training process.

This provides an initial reference point for comparing the model's performance as training progresses.

### `test_sentences`

Contains the sentences used to generate sample audio during evaluation.

```json
"test_sentences": [
    "It took me quite a long time to develop a voice, and now that I have it I'm not going to be silent.",
    "This cake is great. It's so delicious and moist.",
    "The quick brown fox jumped over the lazy dog",
    "I'm sorry Dave. I'm afraid I can't do that.",
    "Toto, I've got a feeling we're not in Kansas anymore.",
    "May the Force be with you.",
    "To infinity and beyond!",
    "So much time and so little to do. Wait. Scratch that, reverse it."
]
```

These sentences are used to generate audio samples so you can listen to how the voice changes throughout training.

Using the same sentences throughout training makes it easier to compare the results between checkpoints.

**Tip:** You can change these sentences if you want to test specific words, phrases, or speaking patterns.

---

## 6. Logging and Checkpoint Settings

These settings control how training information is recorded and how model checkpoints are saved.

### `dashboard_logger`

Specifies which logging system is used during training.

```json
"dashboard_logger": "tensorboard"
```

The default configuration uses TensorBoard.

TensorBoard allows you to visualize training information, such as losses and other recorded metrics.

### `logger_uri`

Specifies the URI used by the logging system.

```json
"logger_uri": null
```

A value of `null` means that no custom logger URI is provided.

You can generally leave this as `null`.

### `print_step`

Determines how frequently training information is printed to the terminal.

```json
"print_step": 50
```

This means training information is printed every 50 training steps.

### `plot_step`

Determines how frequently training plots are generated.

```json
"plot_step": 100
```

This means plots are generated every 100 training steps.

These plots can help you monitor training progress.

### `log_model_step`

Determines how frequently model information is logged.

```json
"log_model_step": 1000
```

This means model logging occurs every 1000 training steps.

### `save_step`

Determines how frequently model checkpoints are saved.

```json
"save_step": 700
```

This means a checkpoint is saved every 700 training steps.

Checkpoints allow you to return to an earlier training state or use a previously saved model.

### `save_n_checkpoints`

Determines how many recent checkpoints are kept.

```json
"save_n_checkpoints": 5
```

This tells the trainer to retain up to 5 regular checkpoints.

Keeping multiple checkpoints allows you to compare different stages of training without keeping every single checkpoint.

### `save_checkpoints`

Determines whether regular training checkpoints are saved.

```json
"save_checkpoints": true
```

When enabled, the trainer saves checkpoints according to the `save_step` and `save_n_checkpoints` settings.

**Important:** Don't disable this unless you have a specific reason. Saving checkpoints is important if you want to preserve your training progress.

---


## 7. Optimizer Settings

These settings control how the model's weights are updated during training.

### `optimizer`

Specifies which optimization algorithm is used during training.

```json
"optimizer": "AdamW"
```

The default configuration uses AdamW.

AdamW is an optimization algorithm that adjusts the model's weights based on the calculated gradients.

It also supports weight decay, which helps regularize the model during training.

### `optimizer_wd_only_on_weights`

Determines whether weight decay is applied only to the model's weight parameters.

```json
"optimizer_wd_only_on_weights": true
```

When enabled, weight decay is applied only to weight parameters rather than other parameters such as biases.

This is a common optimization practice.

### `optimizer_params`

Contains additional parameters passed to the optimizer.

```json
"optimizer_params": {
    "betas": [0.9, 0.96],
    "eps": 1e-8,
    "weight_decay": 1e-2
}
```

#### `betas`

Controls the exponential decay rates used by AdamW when calculating moving averages of gradients and squared gradients.

```json
"betas": [0.9, 0.96]
```

The first value controls the moving average of gradients, while the second controls the moving average of squared gradients.

#### `eps`

A small value added for numerical stability during optimization.

```json
"eps": 1e-8
```

This helps prevent numerical issues when performing optimizer calculations.

#### `weight_decay`

Controls the strength of weight decay applied during optimization.

```json
"weight_decay": 1e-2
```

Weight decay discourages excessively large model weights and can help reduce overfitting.

### `lr`

Specifies the learning rate used during training.

```json
"lr": 5e-06
```

The learning rate determines how large the optimizer's updates are when adjusting the model's weights.

A higher learning rate means larger updates, while a lower learning rate means smaller updates.

XTTS fine-tuning generally uses a relatively small learning rate to avoid making overly large changes to the pretrained model.

**Important:** Changing the learning rate can have a significant impact on training stability and results. Unless you know what you're doing, leave this at its default value.

---

## 8. Learning Rate Scheduler

These settings control how the learning rate changes throughout training.

### `lr_scheduler`

Specifies which learning rate scheduler is used.

```json
"lr_scheduler": "MultiStepLR"
```

The configuration uses PyTorch's `MultiStepLR` scheduler.

This scheduler reduces the learning rate at predefined milestones during training.

### `lr_scheduler_params`

Contains the parameters passed to the learning rate scheduler.

```json
"lr_scheduler_params": {
    "milestones": [900000, 2700000, 5400000],
    "gamma": 0.5,
    "last_epoch": -1
}
```

#### `milestones`

Specifies the training steps at which the learning rate should be reduced.

```json
"milestones": [900000, 2700000, 5400000]
```

When the scheduler reaches one of these milestones, it applies the reduction specified by `gamma`.

These values are scheduler milestones, not epoch counts.

#### `gamma`

Determines the multiplier used when reducing the learning rate at each milestone.

```json
"gamma": 0.5
```

This means the learning rate is multiplied by 0.5 whenever a milestone is reached.

For example:

- Initial learning rate: `0.000005`
- After the first milestone: `0.0000025`
- After the second milestone: `0.00000125`
- After the third milestone: `0.000000625`

#### `last_epoch`

Specifies the index of the last scheduler step.

```json
"last_epoch": -1
```

A value of `-1` indicates that the scheduler is starting from its initial state.

You should generally leave this at `-1`.

---

## 9. XTTS Model Arguments

The `model_args` section contains settings that control the internal behavior and architecture of the XTTS model.

```json
"model_args": {
    "max_conditioning_length": 132300,
    "min_conditioning_length": 66150,
    "debug_loading_failures": false,
    "max_wav_length": 255995,
    "max_text_length": 200,
    "gpt_num_audio_tokens": 1026,
    "gpt_start_audio_token": 1024,
    "gpt_stop_audio_token": 1025,
    "gpt_use_masking_gt_prompt_approach": true,
    "gpt_use_perceiver_resampler": true
}
```

These settings are primarily related to XTTS's internal processing.

Unless you know what you're doing, it's best to leave these at their default values.

### `max_conditioning_length`

Determines the maximum length of the audio conditioning input, measured in audio samples.

```json
"max_conditioning_length": 132300
```

At a sample rate of 22050 Hz, this corresponds to approximately 6 seconds of audio.

This controls the maximum amount of conditioning audio used by the model.

### `min_conditioning_length`

Determines the minimum length of the audio conditioning input, measured in audio samples.

```json
"min_conditioning_length": 66150
```

At a sample rate of 22050 Hz, this corresponds to approximately 3 seconds of audio.

### `debug_loading_failures`

Enables additional debugging information when loading training data.

```json
"debug_loading_failures": false
```

When enabled, additional information is provided when the model encounters problems loading samples.

You can enable this if you're troubleshooting dataset loading issues.

### `max_wav_length`

Determines the maximum permitted audio length for training samples, measured in audio samples.

```json
"max_wav_length": 255995
```

At a sample rate of 22050 Hz, this corresponds to approximately 11.6 seconds of audio.

Audio samples exceeding the configured limit may be excluded from training.

### `max_text_length`

Determines the maximum permitted text sequence length for training samples.

```json
"max_text_length": 200
```

This helps prevent excessively long text sequences from being included in training.

### `gpt_num_audio_tokens`

Specifies the number of audio tokens used by the XTTS GPT model.

```json
"gpt_num_audio_tokens": 1026
```

This is an internal model vocabulary setting.

### `gpt_start_audio_token`

Specifies the token ID used to indicate the beginning of an audio sequence.

```json
"gpt_start_audio_token": 1024
```

This is an internal XTTS token setting.

### `gpt_stop_audio_token`

Specifies the token ID used to indicate the end of an audio sequence.

```json
"gpt_stop_audio_token": 1025
```

This is another internal XTTS token setting.

### `gpt_use_masking_gt_prompt_approach`

Controls whether XTTS uses its masking-based ground-truth prompt approach during training.

```json
"gpt_use_masking_gt_prompt_approach": true
```

This is part of XTTS's internal training behavior.

It's recommended to leave this enabled.

### `gpt_use_perceiver_resampler`

Determines whether the XTTS model uses its Perceiver Resampler component.

```json
"gpt_use_perceiver_resampler": true
```

The Perceiver Resampler helps process and represent conditioning information for the model.

This is an architectural setting and should generally be left enabled.

---

## 10. Audio Settings

The audio section specifies the sample rates used throughout XTTS training and audio generation.

```json
"audio": {
    "sample_rate": 22050,
    "dvae_sample_rate": 22050,
    "output_sample_rate": 24000
}
```

### `sample_rate`

Specifies the sample rate used for audio processing during training.

```json
"sample_rate": 22050
```

This means the audio is processed at 22050 Hz.

### `dvae_sample_rate`

Specifies the sample rate expected by the DVAE component.

```json
"dvae_sample_rate": 22050
```

The DVAE is responsible for converting audio into a representation that can be used by the XTTS model.

This should generally remain at its default value.

### `output_sample_rate`

Specifies the sample rate of the generated audio.

```json
"output_sample_rate": 24000
```

This means the generated audio uses a sample rate of 24000 Hz.

**Important:** These values are part of the model's expected audio configuration. Changing them without adjusting the corresponding model components can cause problems.

---

## Recommended Configuration

If you're just getting started, the default configuration is a good starting point.

The most important settings you'll generally need to change are:

- `dataset_name`: The name of your generated dataset.
- `speaker`: The speaker you want XTTS to train on.
- `meta_file_train`: The metadata file corresponding to your selected speaker.

Most of the other settings can be left alone unless you have a specific reason to change them.

---

## What's Next?

Now that you understand the XTTS training configuration, you're ready to start training your own voice model!

Check out these guides for more information:

- [[Creating a dataset]] - Learn how to prepare an audio recording and generate a dataset.
- [[Running a training session]] - Learn how to start and monitor a training session.
- [[Training breakdown]] - Understand how the TTS training pipeline works.
- [[Creating a character]] - Learn how to connect your trained voice model to a character.

Happy training!

