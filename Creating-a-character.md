
# Creating a Character

Creating a character is pretty straightforward! There are four main things you'll need to set up:

1. **Character JSON:** Stores your character's configuration and tells the application where to find everything.
2. **Character Prompt:** Defines who your character is, their personality, and their background.
3. **Voice Model:** Gives your character a voice using a trained TTS model.
4. **Training Dataset:** The dataset used to train your TTS model. XTTS also needs access to the dataset during runtime, not just the trained model. See [Interactive Chat Breakdown](https://github.com/roboticsequalsfun/ai-character-chat/wiki/Interactive-chat-breakdown) for more details.

Let's go through each of these!

---

## 1. Creating Your `character.json`

First, we need to create a configuration file for your character.

1. Navigate to `configs/characters/`.
2. Find `template.json` and make a copy of it.
3. Rename the copied file to your character's name. For example, `trump.json`.
4. Open the newly created JSON file in your favorite text editor.

You'll see a number of parameters. For now, find the `"name"` parameter.

Change it to your character's name, making sure to surround the name with double quotes.

For example:

```json
{
    "name": "Trump"
}
```

**A quick note about JSON:** Text values must be surrounded by double quotes (`"`). Make sure you don't accidentally remove any commas, brackets, or other existing configuration values when editing the file.

We'll come back to this file later to configure your character prompt, voice model, and training dataset.

---

## 2. Writing Your Character Prompt

Now for the fun part: giving your character a personality!

The character prompt tells the AI who your character is, what their background is, and what makes them who they are.

**Important:** The character prompt is not responsible for defining all of your character's behavior. That is handled by the `system_prompt`. See [Interactive Chat Breakdown](https://github.com/roboticsequalsfun/ai-character-chat/wiki/Interactive-chat-breakdown) for a more detailed explanation of how these prompts work together.

### Creating the Prompt File

1. Navigate to `configs/prompts/characters/`.
2. Create a new `.txt` file.
3. Name the file after your character. For example, `trump.txt`.
4. Open the new file in your favorite text editor.


### Writing Your Prompt

Your prompt is essentially a description of your character. Think of it as introducing your character to someone who has never met them before.

Try to cover the following:

- **Who your character is:** Their name, background, occupation, and identity.
- **Personality:** Their traits, interests, beliefs, and general attitude.
- **Background:** Important details about their history and circumstances.
- **Speech patterns:** How they talk, their vocabulary, and any recognizable expressions.

Try writing your prompt as if you were directly explaining to someone who your character is.

For example:

```text
You are Donald Trump, but everyone calls you Trump. You are the president of the USA.

You talk very importantly and are all about business. You don't care much about feelings or what other people want. You care about what is rational and what is best for the economy.

Your favourite catchphrase is "It really is".
```

This is just a simple example! You can make your prompts as detailed as you want.

**Need help writing a good prompt?**

Check out the [[How to write a good prompt]] wiki page for detailed tips, techniques, and examples to help you create better character prompts.


### Linking Your Prompt to Your Character

Once you've finished writing your prompt, go back to your character's JSON file.

Find the `"character_prompt"` parameter and change its value to the name of your prompt file.

For example:

```json
"character_prompt": "trump.txt"
```

Make sure the filename matches exactly, including the `.txt` extension!

---

## 3. Creating Your Voice Model

Now it's time to give your character a voice!

Each character needs a trained TTS model to generate speech. This model determines how your character sounds when talking.

You'll need to prepare a dataset and train a voice model before you can use it.

For a detailed guide on preparing your dataset and training your TTS model, see the [[Training]] wiki page.

Once you've finished training, locate the best model checkpoint.

**Note:** Don't automatically assume that `best_model.pth` is the correct file to use. At the end of training, PyTorch will indicate which checkpoint is the best one. Make sure you use the correct file!

### Linking Your Voice Model

Go back to your character's JSON file and find the `"voice_model"` parameter.

Change its value to the path of your trained model checkpoint.

Make sure the path points to the correct `.pth` file.

---

## 4. Setting Up Your Training Dataset

There's one more important thing to configure!

XTTS requires access to the training dataset during runtime, in addition to the trained voice model. This allows it to use reference audio when generating speech.

Go back to your character's JSON file and find the `"training_dataset"` parameter.

Change its value to the name of the dataset you used to train your voice model.

Make sure it points to the correct dataset.

For more information about how XTTS uses reference audio during runtime, see [Interactive Chat Breakdown](https://github.com/roboticsequalsfun/ai-character-chat/wiki/Interactive-chat-breakdown).

---

## You're Done!

That's it! You've created your first character.

Before launching the application, double-check that:

- [ ] Your character JSON is inside `configs/characters/`.
- [ ] The `"name"` parameter contains your character's name.
- [ ] Your character prompt exists inside `configs/prompts/characters/`.
- [ ] The `"character_prompt"` parameter matches your prompt's filename.
- [ ] Your trained voice model exists and the `"voice_model"` parameter points to the correct checkpoint.
- [ ] The `"training_dataset"` parameter references the correct dataset.

Once everything is configured, launch the application and give your new character a try!

Have fun!
