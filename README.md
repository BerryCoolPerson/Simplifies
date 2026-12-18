# Simplifies

An AI teaching skill for anyone who has ever read an explanation twice and still wondered, **“How did we get from that step to this one?”**

Simplifies asks your AI agent to explain the missing step, keep the example you already understand and use the same words for the same ideas.

## Try it

> Why does the counter sometimes go up by only one when two people click Like?

Here are two example answers to the same question. To try the second style, start your question with `$simplifies`.

### Without Simplifies

This is a **race condition** called a lost update. If the counter uses a non-atomic read-modify-write operation, two concurrent requests can read 0, increment it independently, and both write back 1.

### With Simplifies

**Both clicks can save the same number.** The counter starts at 0.

1. The first click reads 0 and works out the new total, 1.
2. Before the first click saves 1, the second click also reads 0.
3. Both clicks save 1. The second save replaces the first.

The order of those steps changes the answer. Programmers call this a **race condition**.

### Follow-up

> Why doesn’t the second click add one to the new total?

**Without Simplifies**

The second request writes a value it calculated from an earlier read. It doesn’t re-read the counter before committing the update.

**With Simplifies**

The second click already worked out its answer using **0**. It saves **1** without reading the counter again.

If the second click waited to read until after the first save, it would read **1** and save **2**.

## Install in Codex

1. Download the repository ZIP from the **Code** menu and extract it.
2. Copy the entire [simplifies folder](skills/simplifies) from inside `skills` into your project's `.agents/skills/` folder. Create the folders if needed.
3. Check that the file path ends in `.agents/skills/simplifies/SKILL.md`.
4. Start a conversation in that project. Type `$simplifies` followed by your question.

For personal use across projects, use `~/.agents/skills/` instead. If you cannot find the skill, restart Codex. See the [Codex skills guide](https://developers.openai.com/codex/skills/).

For another agent that accepts Agent Skills, follow its installation instructions using the same folder. You can also paste the instructions below the front matter in [SKILL.md](skills/simplifies/SKILL.md) into a chat.

## Choose how you learn

- “Explain voltage in plain English. Use one flashlight example.”
- “I understand the example. Now show the math.”
- “Keep the same example. Explain only the word I highlighted.”
- “I read slowly. Give me the short answer first.”

The skill contains plain text instructions and optional Codex display settings. It needs no extra software, accounts or API keys of its own. It asks the agent to adapt to feedback during the conversation. It does not automatically rewrite itself or save a learner profile.

## Help improve the skill

Try the [short review exercises](checks.md) with a topic you know. If you share feedback, quote the confusing sentence and describe the step that felt missing. Leave private details out of public feedback.
