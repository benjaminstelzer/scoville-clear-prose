# Scoville Clear Prose

Current models write text that is correct and still makes you read a sentence
twice. They drop "that" and other small words, stack three nouns where a short
phrase would do, and write that a parser "chokes" or a check "forgets"
something. Each of these saves a word or two, and the reader has to go back
for it. Clear Prose tells Claude Opus 5.5, Claude Fable 5.2 and GPT-6 models to
write German and English text that you follow on the first reading, and to
leave alone what the text says and how it sounds.

Scoville measures chili heat. Clear Prose keeps the heat in what you say and
out of the effort of reading it.

## How it works

- It is set up to load on its own whenever the answer is prose that a person
  will read: an answer to a question, an explanation, the messages and reports
  during coding, documentation, a blog post, an essay or a page of a novel. It
  stays out of answers of a few words and of code alone.
- It keeps "that", articles and linking words where a sentence could be misread
  without them. Where three or more nouns in a row leave their relation open,
  it spells the relation out.
- In its own explanations and arguments, where a thing got a verb that belongs
  to people, or a metaphor stood in for a plain statement, it says the plain
  thing. It checks headings for this as well.
- In a revision it is told to change only the passages that cost effort, to
  keep facts, numbers, the degree of certainty, your terms and the images you
  chose on purpose, and to add nothing that your text does not state.
- Each of the three models first reads a short list of the habits it kept.
- It does not try to hide that a model wrote the text.

## What it costs

Once per session in which the model writes prose: about 1,700 words of
instructions and, for the three models, their list of 150 to 350 words in a
second file. The texts themselves can get a few words longer.

## How to use

Usually you do nothing. It loads for requests like these:

- "Why does the nightly export fail on the first of the month?"
- "Write the release note for the new search."
- "Revise this paragraph so that a new colleague understands it."

You can also call it by name with `$scoville-clear-prose` or
`/scoville-clear-prose` and the text or the writing task.

## Install

Works in Codex and Claude Code. It needs no scripts, no network and no subagents.
The model lists are written for Claude Opus 5.5, Claude Fable 5.2 and GPT-6
models.

Ask your agent host:

```text
Install this Skill for all my projects from this exact package directory:
https://github.com/benjaminstelzer/scoville-clear-prose/tree/main/scoville-clear-prose
Preserve personal settings and unrelated Skills. Report the installed location
and whether the host discovers the Skill.
```

The host needs write access to its Skills directory. The
[Codex](https://learn.chatgpt.com/docs/build-skills) and
[Claude Code](https://code.claude.com/docs/en/skills) Skills guides say where
that is. This Skill works on its own. The other Scoville Skills are in the
[Scoville Suite](https://github.com/benjaminstelzer/scoville-suite).

## Limitations

- Other GPT-6 models get the list that was written for GPT-6.2 Sol. All
  remaining models get the rules without a list.

## Background

The Skill follows the study "Why is AI-generated language so hard to
understand?" by Clark, Martin and Mahowald
([arXiv 2610.29162](https://arxiv.org/abs/2610.29162v1)) and Anthropic's note
on writing density in its prompting guide for Claude Fable 5.1.

In a blind check of seven writing tasks, from a team update to a page of a
novel, three judging models counted these constructions per text: 2.3 without
the Skill and 1.0 with it for Claude Opus 5.5, 2.6 and 0.6 for Claude Fable 5.2,
and 0.9 and 0.6 for GPT-6.2 Sol.

The [full instructions](https://github.com/benjaminstelzer/scoville-clear-prose/blob/main/scoville-clear-prose/SKILL.md) are what the agent reads.
The [development notes](https://github.com/benjaminstelzer/scoville-suite/blob/main/members/scoville-clear-prose/development/README.md)
have the test tables and the sources.

## License

MIT. See [LICENSE](LICENSE).
