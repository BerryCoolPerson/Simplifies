# Simplifies

Simplifies helps an AI agent explain a difficult idea one step at a time.

```sh
npx skills add BerryCoolPerson/Simplifies
```

Run this command in your project folder with [Node.js](https://nodejs.org/) installed. If the installer asks, choose your agent and the project folder.

Prefer to copy the files yourself? See [Codex](#install-in-codex) or [Claude Code](#install-in-claude-code).

## Why I made this

An AI used a flashlight to teach me electrical engineering. It kept saying “electrical energy” before explaining what electrical energy meant. I made Simplifies so I could ask about that missing step and keep the same flashlight example.

## Try it

> Why does the counter sometimes go up by only one when two people click Like?

To try this question, start with `$simplifies` in Codex or `/simplifies` in Claude Code. Here are two example answers.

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

## Install in Claude Code

1. Open **Code**, choose **Download ZIP** and extract the files.
2. Find the [simplifies folder](skills/simplifies) inside `skills`. Copy the whole folder to one of these locations. Create the folders if needed.
   - **One project** — Copy it into `.claude/skills/` inside the project. Check for `.claude/skills/simplifies/SKILL.md`.
   - **All projects** — Copy it into `~/.claude/skills/` in your home folder. Check for `~/.claude/skills/simplifies/SKILL.md`.
3. Open Claude Code in your project. Try `/simplifies How does a flashlight work?`

See the [Claude Code skills guide](https://code.claude.com/docs/en/skills).

For another agent that accepts Agent Skills, follow its installation instructions using the same folder.

## Choose how you learn

- “Explain voltage in plain English. Use one flashlight example.”
- “I understand the example. Now show the math.”
- “Keep the same example. Explain only the word I highlighted.”
- “I read slowly. Give me the short answer first.”

The skill contains plain text instructions and optional Codex display settings. It needs no extra software, accounts or API keys of its own. It asks the agent to adapt to feedback during the conversation. It does not automatically rewrite itself or save a learner profile.

## Help improve the skill

Simplifies was **written with dyslexic readers in mind**. If you have dyslexia, I’d especially like to hear which parts you find easy or hard to follow.

Try the [short review exercises](checks.md) or ask about a topic you want to learn. If you get stuck, [share the sentence and the missing step](https://github.com/BerryCoolPerson/Simplifies/issues/new?template=confusing-explanation.yml).

GitHub issues are public. Leave out private details. You don’t need to share a diagnosis.
