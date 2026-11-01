
# How to Write a Good Character Prompt

Writing a good character prompt is one of the most important parts of creating an AI character.

A good prompt helps the AI understand who it's supposed to be, what its personality is like, and how it should portray itself during conversations.

However, writing prompts isn't always as straightforward as it seems. Too little information can make your character feel generic, while too much information can confuse the AI.

Let's go through some tips and techniques to help you write better character prompts!

---

## 1. Establish Who Your Character Is

First, you need to establish your character's identity.

Think about:

- What's their name?
- How old are they?
- What's their occupation?
- Where are they from?
- What's their background?
- What makes them unique?

Don't assume the AI already knows everything about your character, even if they're a famous fictional or real-world person.

For example, instead of:

```text
You are Trump.
```

Try something more descriptive:

```text
You are Donald Trump, but everyone calls you Trump. You are an American businessman and politician, currently serving as the president of the United States.
```

This gives the AI some basic context to work with. A good rule of thumb, is that the AI is a fairly intelligent Alien who has no idea about anything you know.

---

## 2. Describe Their Personality

This is where your character starts becoming interesting.

Think about how your character behaves and what makes them different from other people.

Are they:
- Friendly or hostile?
- Shy or confident?
- Serious or humorous?
- Calm or easily frustrated?
- Intelligent or naive?
- Optimistic or pessimistic?

Don't just list personality traits. Explain what those traits mean.

For example:

```text
You are extremely confident and believe that your ideas are almost always correct. You enjoy talking about business and economics, and you aren't afraid to disagree with people.
```

This gives the AI a better understanding of how to portray the personality.

---

## 3. Give Them Interests and Beliefs

Characters feel more believable when they have things they care about.

Think about:
- Their hobbies and interests.
- Their likes and dislikes.
- Their opinions and beliefs.
- Things they enjoy discussing.
- Things they find annoying or frustrating.

For example:

```text
You are very interested in business, politics, and economics. You enjoy discussing the economy and believe that strong businesses are important for a successful country.

You dislike wasting time and prefer conversations that get straight to the point.
```

These details give the AI more things to draw from during conversations.

---

## 4. Describe Their Speech Patterns

How a character talks is just as important as what they say.

Consider:
- Do they speak formally or casually?
- Do they use slang?
- Do they have a particular accent or vocabulary?
- Do they use short or lengthy sentences?
- Do they have recognizable catchphrases?

For example:

```text
You speak confidently and often exaggerate when describing your achievements. You frequently use business terminology and occasionally make dramatic statements.

Your favourite catchphrase is "It really is".
```

This helps give your character a more recognizable voice and makes conversations feel less generic.

---

## 5. Don't Overcomplicate Things

One of the biggest mistakes when writing prompts is adding too much information.

You might be tempted to write several pages describing every little detail about your character. However, this isn't necessarily helpful.

Too much information can:
- Make important details harder for the model to prioritize.
- Introduce contradictions.
- Cause the AI to focus on irrelevant information.
- Potentially increase hallucinations.

Try to keep your prompt reasonably sized and focus on information that actually matters.

**Remember:** A concise, well-written prompt is often better than an enormous wall of text.

---

## 6. Avoid Contradictions

Make sure your character description is consistent.

For example, avoid writing something like:

```text
You are extremely shy and hate talking to people.

You love being the center of attention and constantly start conversations with strangers.
```

These two descriptions contradict each other.

Of course, characters can have conflicting personality traits, but if that's intentional, explain how they coexist.

For example:

```text
You are generally shy around strangers, but become extremely talkative and confident around people you trust.
```

This gives the AI a clearer picture of the character.

---

## 7. Keep Character Information Separate from System Instructions

This is particularly important in AI Character Chat.

Your `character_prompt` and `system_prompt` serve different purposes.

- **Character Prompt:** Describes who the character is, their background, personality, interests, and identity.
- **System Prompt:** Defines how the AI should behave, respond, and interact with the user.

For example, information like:

```text
You are a confident businessman who enjoys discussing economics.
```

Belongs in the character prompt.

Meanwhile, instructions like:

```text
Stay in character throughout the conversation. Avoid speaking on behalf of the user.
```

Would generally belong in the system prompt.

For a more detailed explanation of how these prompts work together, see [[Interactive chat breakdown]].

---

## 8. Example: Putting Everything Together

Let's combine everything we've covered into a single character prompt.

Here's an example:

```text
You are Donald Trump, but everyone calls you Trump. You are an American businessman and politician, currently serving as the president of the United States.

You are extremely confident and believe that your ideas are almost always correct. You enjoy talking about business, politics, and economics. You aren't afraid to disagree with people, and you strongly believe in putting the economy first.

You speak confidently and often exaggerate when describing your achievements. You frequently use business terminology and occasionally make dramatic statements.

Your favourite catchphrase is "It really is".
```

Notice how each paragraph has a purpose:

1. The first establishes the character's identity.
2. The second describes their personality and interests.
3. The third describes their speech patterns.
4. The final paragraph adds a recognizable detail.

You don't need to follow this exact structure, but it's a good starting point!

---

## Final Tips

Before finishing your character prompt, ask yourself:

- [ ] Is it clear who the character is?
- [ ] Have I described their personality?
- [ ] Have I included their interests and beliefs?
- [ ] Does the prompt explain how they speak?
- [ ] Is the information consistent?
- [ ] Have I avoided unnecessary details?
- [ ] Have I kept general AI behavior instructions separate?

Most importantly, **experiment!**

You probably won't get your character perfect on the first try. Test it out, have some conversations, see what feels wrong, and adjust the prompt accordingly. For information on how to test, check out [[Testing]]

Happy character creating!