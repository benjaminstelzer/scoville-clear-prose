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

- It loads on its own for prose that a person will read, from a chat answer or
  a coding report to an email, an essay or a story. It stays out of answers of
  a few words and of code alone.
- It picks the example that fits the task and reads the German or English
  section. The notes explain a choice the writer made, such as how to make
  clear who needs to reply to an email. The model keeps your facts and voice.
- For a new story, review, explanatory blog post or short public post from a
  brief, the model uses the short review after it drafts. It checks the finished
  text against the brief and any sources, corrects what it can within the
  request and reads the affected passages again before sending.
- For other writing, including magazine articles, answers, correspondence,
  source summaries and revisions, it reads the full guidance. It must check and
  correct the finished text before sending.
- An answer or a report starts with the result and with any decision the model
  needs from you. Names and abbreviations that the model made up during the
  work get explained or replaced.
- The model keeps "that", articles and linking words where a sentence could be
  misread without them, spells out the relation in a row of nouns, and splits a
  sentence that hangs detail after detail on its statement.
- Where a thing got a verb that belongs to people, or an image stood in for a
  plain statement, the model says the plain thing.
- In a revision it is told to change only the passages that cost effort, to
  keep facts, numbers, the degree of certainty, your terms and the images you
  chose on purpose, and to add nothing that your text does not state.
- Under the full guidance, Claude Opus 5.5, Claude Fable 5.2 and the GPT-6
  models each read a short list of their own habits that remained under the
  general rules.
- It is not meant to hide that a model wrote the text.

## What it costs

The Skill reads one example file per text when one of the 22 tasks fits.
For an English summary of a single source, it also opens a short note that
applies only to GPT-6.3 Astra.

For new stories, reviews, explanatory blog posts and short public posts, it
reads the entry point and the finished-draft review. For other tasks it
uses the full writing guidance and the relevant model list. When the request
includes a text to write, revise or critique under the full guidance, it also
reads the reference for that work. A final report in a long session calls for
another reading of the full guidance.

## How to use

Usually you do nothing. It loads for requests like these:

- "Why does the nightly export fail on the first of the month?"
- "Write the release note for the new search."
- "Revise this paragraph so that a new colleague understands it."

You can also call it by name with `$scoville-clear-prose` or
`/scoville-clear-prose` and the text or the writing task.

## Install

Works in Codex and Claude Code. It needs no scripts, no network and no subagents.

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

## Configuration

The model reads the Skill once per session, and only when it decides that the
Skill applies. If you want the rules for its chat answers to hold in every
session from the first reply, and after a long session has been summarized,
give your agent this request:

```text
Add the block below to my global agent instructions: in Claude Code to
~/.claude/CLAUDE.md, in Codex to ~/.codex/AGENTS.md. Create the file if it is missing, keep everything already in it, and don't add the block a second time.
Tell me which file you changed.

### Clear prose in chat

Write so that I follow every sentence on the first reading. I have not seen
your reasoning, your tool calls or the files you opened.
- Start with the answer or the result. If a condition changes it or you need
  a decision from me, say so next, in a sentence of its own.
- Call things by the names I or the source use. Say what a label, an
  abbreviation, a file or a setting is when you first mention one I don't know.
- Keep "that", articles and linking words where a sentence could be misread
  without them. Write out "+", "/" and arrows between words.
- Split a sentence that hangs several details after its statement.
- Don't give a thing a verb for people, such as "the check decides". Say what
  happens. Where a plain phrase says the same as an image, use the plain phrase.
- Where ideas connect, write a paragraph. Keep lists for separate items.
- For a text you write or revise for me, also use Scoville Clear Prose.
```

## Background

The study "Why is AI-generated language so hard to understand?" by Clark,
Martin and Mahowald ([arXiv 2610.29162](https://arxiv.org/abs/2610.29162))
counts the habits that make the text of current models hard to read. The aim,
Claudish to English, takes its name from gvzdv's plugin
[claudish-to-english](https://github.com/gvzdv/claudish-to-english), which has a
second model rewrite each answer. Clear Prose changes what the model writes in
the first place.

In a blind check of advice conversations with an earlier version of Clear
Prose, the judging models Claude Opus 4.6,
Claude Opus 5.5 and Claude Fable 5.2 counted the hard-to-read constructions per
100 words: 0.40 without the Skill and 0.13 with it for Claude Opus 5.5, 0.53
and 0.22 for Claude Fable 5.2, 0.17 and 0.09 for GPT-6.2 Sol, and 0.31 and 0.08
for GPT-6.2 Astra.

The [full instructions](https://github.com/benjaminstelzer/scoville-clear-prose/blob/main/scoville-clear-prose/SKILL.md) are what the agent reads. The
[development notes](https://github.com/benjaminstelzer/scoville-suite/blob/main/members/scoville-clear-prose/development/README.md)
have the test tables and all sources, including the guides by Anthropic and
OpenAI.

The excerpts in the writing examples retain their Creative Commons licenses.
The source and license appear with each excerpt. The MIT license below covers
the rest of the Skill.

## License

MIT. See [LICENSE](LICENSE).
