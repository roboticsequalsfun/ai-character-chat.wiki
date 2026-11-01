
# How to Choose the Right Llama GGUF Model

Choosing the right LLM (Large Language Model) is one of the most important parts of setting up AI Character Chat.

The model you choose determines how intelligent your character is, how well it follows its character prompt, and how quickly it responds.

However, there's one important thing to understand:

**AI Character Chat is designed for interactive voice conversations. Response speed matters!**

A massive model might produce incredibly detailed responses, but if you have to wait several seconds for every reply, the conversation quickly becomes frustrating.

This guide will help you find a good balance between response quality and speed.

---

## 1. Understanding GGUF Models

AI Character Chat uses GGUF models through `llama-cpp-python`.

GGUF is a model format designed for efficient local inference. It supports different quantization levels, allowing you to run models using less memory.

You can find GGUF models on:

[Hugging Face](https://huggingface.co/)

When browsing models, you'll encounter different model sizes, architectures, and quantization levels.

Let's break down what those mean.

---

## 2. Model Size

Model size generally refers to the number of parameters in a model.

You'll commonly encounter models such as:

- 1B (1 billion parameters)
- 3B (3 billion parameters)
- 7B (7 billion parameters)
- 8B (8 billion parameters)
- 14B (14 billion parameters)
- 32B (32 billion parameters)

Generally, larger models have the potential to produce better responses and handle more complex instructions.

However, larger models also require more memory and computational power.

For AI Character Chat, I recommend starting with a relatively small model.

Why?

Because your character needs to respond quickly enough to maintain a natural conversation.

A smaller model that responds quickly can be much more enjoyable than a massive model that takes forever to generate a response.

---

## 3. Understanding Quantization

This is probably one of the most important things to understand when choosing a GGUF model.

You'll often see model files with names such as:

- Q2_K
- Q3_K_M
- Q4_K_M
- Q5_K_M
- Q6_K
- Q8_0

These refer to different quantization levels.

Quantization reduces the memory required to run a model by representing its weights using fewer bits.

The general trade-off is:

| Quantization | Memory Usage | Quality |
|---|---|---|
| Q2 | Very low | More quality loss |
| Q3 | Low | Some quality loss |
| Q4 | Moderate | Good balance |
| Q5 | Higher | Better quality |
| Q6 | High | Very good quality |
| Q8 | Very high | Close to full precision |

These are general comparisons, not guarantees. Actual memory requirements and quality vary between models.

### Which Quantization Should You Choose?

For most users, I'd recommend starting with **Q4_K_M**.

It generally offers a good balance between memory usage and response quality.

If you have enough VRAM, you can experiment with Q5 or Q6.

If you're struggling with memory limitations, try Q3.

Remember that quantization isn't the only factor affecting speed. Model architecture, GPU performance, context length, and inference settings also matter.

---

## 4. Choosing a Model for Your Hardware

Your GPU is one of the biggest factors when choosing a model.

AI Character Chat uses `llama-cpp-python`, which supports GPU acceleration through CUDA.

### My Development Hardware

For reference, I'm currently developing on:

- **GPU:** NVIDIA GeForce RTX 4070
- **VRAM:** 12 GB
- **Architecture:** Ada Lovelace

This is the hardware I've been using to test AI Character Chat.

I've tested Llama 3.2 1B so far, as well as larger models such as Scout. Scout was extremely slow on my setup.

This is why I recommend prioritizing smaller models.

### General Recommendations

These are starting points rather than strict hardware requirements:

| Available VRAM | Suggested Model Size |
|---|---|
| 4 GB | 1B–3B |
| 6 GB | 1B–3B |
| 8 GB | 1B–7B (depending on quantization) |
| 12 GB | 1B–8B (depending on quantization) |
| 16 GB+ | 3B–14B (depending on quantization) |

Keep in mind that your GPU also needs memory for other operations.

AI Character Chat uses GPU resources for more than just the LLM, including speech processing and TTS.

You should leave some VRAM available for those components.

---

## 5. Response Speed vs. Intelligence

This is particularly important for AI Character Chat.

In a traditional chatbot, waiting a few seconds for a response might not be a big deal.

In a voice conversation, it's different.

Imagine having a conversation with someone who takes ten seconds to respond to every sentence. It quickly becomes unnatural.

That's why I'd recommend prioritizing response speed over maximum intelligence.

Here are some things to consider:

- **Smaller models:** Usually generate responses faster and require less memory.
- **Larger models:** Can produce more sophisticated responses but generally require more computational resources.
- **Quantization:** Can reduce memory requirements, potentially making larger models practical.
- **GPU acceleration:** Helps significantly with inference speed compared to running entirely on the CPU.

Don't automatically choose the biggest model your GPU can technically load.

Choose something that responds comfortably within a conversation.

---

## 6. Choosing an Instruction-Tuned Model

When browsing Hugging Face, you'll encounter different types of models.

Two common categories are:

- **Base models:** Trained primarily to predict the next token.
- **Instruction-tuned models:** Further trained to follow instructions and respond to conversational prompts.

For AI Character Chat, I'd recommend using an instruction-tuned model.

These models are generally better suited for conversational applications because they're trained to follow instructions and produce responses.

Look for model names containing terms such as:

- Instruct
- Chat
- Assistant

Also, make sure you're downloading a GGUF version of the model.

---

## 7. Configuring Your Model

Once you've found a model you like, download the GGUF file.

Place it inside:

```text
models/llm/
```

For example:

```text
models/
└── llm/
    └── my-model-Q4_K_M.gguf
```

Next, open:

```text
configs/app.json
```

Find the `llm` section:

```json
"llm": {
    "model": "my-model-Q4_K_M.gguf",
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

Change the `"model"` value to the exact filename of your downloaded model.

For example:

```json
"model": "my-model-Q4_K_M.gguf"
```

You can find more information about the other settings in [[Runtime config]].

---

## 8. Experiment!

There isn't one perfect model for everyone.

Different models have different strengths, and performance depends heavily on your hardware.

I'd recommend:

1. Start with a small instruction-tuned model.
2. Test how quickly it responds.
3. Have a few conversations and see how well it follows your character prompt.
4. Try a different quantization if memory or speed is an issue.
5. Experiment with larger models only if you have enough resources.

You can also use the [[Testing]] guide to learn how to test individual modules of the project. This can help you identify performance issues and determine whether a problem is caused by the LLM or another component.

Pay particular attention to how quickly the model generates responses.

A model that produces slightly less sophisticated answers but responds almost immediately might provide a much better experience.

---

## Final Recommendations

If there's one thing I'd like you to take away from this guide, it's this:

**Prioritize response speed.**

AI Character Chat is intended to feel like having an actual conversation with another person.

You don't necessarily need an incredibly intelligent 70B model to achieve that.

Start small, experiment, and find something that feels responsive.

Happy chatting!