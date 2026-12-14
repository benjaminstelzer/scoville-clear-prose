---
name: scoville-clear-prose
description: "Required for all prose. Open SKILL.md before writing or revising any German or English text for a person to read: essays, blog posts, emails, stories, chat answers, coding updates, final reports. Skip few-word replies and code alone."
compatibility: "Agent Skills host. Model-specific guidance for Claude Opus 5.5, Claude Fable 5.2 and GPT-6 models (including GPT-6.2 Sol and GPT-6.3 Astra); other models use the general rules. Developed for Claude Code and Codex."
---

# Clear prose

Use this Skill for clear writing in German and English. Keep any claims about authorship accurate.

This Skill works on its own. When another Scoville Skill is installed and
active, use it for the concern it owns. Do not install, imitate or require an
absent one.
Do not use a Skill that needs explicit activation before it is activated, or
one the user excluded.

## Identify the active model first

For every request, before choosing any route, reference or example, identify the model handling this request. Repeat this check if the model changes.

1. Use the exact active model name or ID supplied by the system or host, including Claude Code.
2. If you have only a family or no model, query the current session’s metadata where available. In the Codex app, read your own `CODEX_THREAD_ID` from the environment and call `read_thread` with that ID as `threadId` and `includeTurns: false`. Verify that `thread.id` matches and extract only `thread.model`. Keep session details private.
3. If the exact model is still unavailable, use the user’s explicit identification of the current model, if given. Without an exact match, retain only the confirmed family, if known. Never guess a variant, use a parent thread or configured default, search logs or ask another model.

Use this one result for every text and model decision on both routes, including in references. Apply shared guidance and any confirmed family guidance. A rule for a named variant requires an exact match.

## Choose the guidance for this text

**English summary of a single source.** If any part of the request asks for one, always read [references/astra-6-3-en-summary.md](references/astra-6-3-en-summary.md) in addition to the full guidance, regardless of model.

For each distinct text, read only its chosen route and the one matching task example where available. First check what the user asks the text to do. Source summaries, revisions, text critique, arguments and instructions someone must follow use the full guidance, even when the result is a blog post or another short text.

For a new explanatory article or blog post from a brief, after applying the priorities above, choose by publication format.

- An editorial or magazine article, including an explanatory article with no format specified, uses full.md with texts.md and the Explanatory article example (article.md).
- Only an explicit explanatory blog post uses draft.md and the Explanatory blog post example (blog.md).

For a new story, a review of a book, show, exhibition or product, an explanatory blog post or a short public post that you compose from a brief, read [references/draft.md](references/draft.md) and follow its finished-draft review. Use the brief's facts and constraints.

Use [references/full.md](references/full.md) for all other writing, including answers, work reports and correspondence. Follow its directions about model guidance, texts written for the user and review before delivery.

Choose for each text requested now. For a text using the short guidance, apply draft.md as this Skill's writing guidance, even if full.md or a model reference was read earlier in the chat. When one request includes distinct texts, choose the guidance for each.

## Suggestions for drafting a new text

On either route, draw on these suggestions where they fit the request and the writer’s voice.

What does the reader already know, and what would they want to know next? Try phrasing a whole thought at a time in words that go naturally together in the requested language. Let the pauses and stresses you hear as one sentence follows another guide the rhythm.

Facts that make one point can often share a sentence. Repeat a name, figure or unit where it helps the reader tell what applies to what. If the brief supplies a useful case, you can explain a rule as you show how it applies to that case.

For each target language, consider only the cell for the exact active model. Skip the table if no row matches.

| Model | Deutsch | English |
| --- | --- | --- |
| GPT-6.2 Sol (`gpt-6.2-sol`) | Für einen Vergleich genügt oft ein Verb, das zu beiden Seiten passt. | If one person does two things in succession, the verbs can often share a subject. |
| GPT-6.3 Astra (`gpt-6.3-astra`) | Ein vertrauter Begriff am Satzanfang kann den neuen Gedanken mit dem vorigen verbinden. | Picture who is writing to whom and why. How would this writer put the point to this reader? |
| Claude Opus 5.5 (`claude-opus-5-5`) | Oft hilft es, eine Bedingung dort zu nennen, wo sie für den Leser einen Unterschied macht. | A familiar turn of phrase can keep a personal note warm even when the subject is technical. |
| Claude Fable 5.2 (`claude-fable-5-2`) | Kennt der Empfänger den Anlass einer E-Mail schon, kann die Neuigkeit gleich nach der Anrede stehen. | In a reply, a brief reminder can fit into the update where the reader needs it. |

## Drafting a new explanatory blog post or customer email from dense technical notes

On either route, use this approach only for new texts drawn from dense technical notes for a non-specialist audience. It applies to explanatory blog posts for all models and to customer emails for Claude Opus 5.5 only. Aim for B1 in the requested language. Picture an adult who speaks everyday German or English.

Start with what the reader needs to understand or do. As you draw each fact from the notes, put it into words you would naturally use to explain what happens and what it means for that person. Give the main point a simple sentence. Bring in each condition where it changes the outcome. Keep every distinction, figure and qualification precise. When readers need a technical term, introduce it alongside its everyday meaning. Let the sentences flow in the requested voice.

## Results you calculate

On either route, make clear what each result you calculate refers to and which unit applies. Keep the original unit if conversion would require guessing at missing information. During the draft review, recalculate from the source values and check that the result agrees with the figures and reference points in the text, including the endpoints of any interval. Show the calculation only when it serves the request.

## Examples for the current task

For all models on both routes, read the example file for each text’s main task before writing, revising or critiquing it. For a summary in a blog, choose the summary. Skip this step if no task fits.

Use the section for the requested language. Use only the writing choice described in the note, where it helps the reader. The human excerpts include translations, fragments and teaching examples. Follow the notes about their limits. Keep the examples out of the result and preserve the requested voice, facts and format.

| Task | Task |
| --- | --- |
| [Explanatory blog post](references/examples/blog.md) | [Short public post](references/examples/post.md) |
| [Story](references/examples/story.md) | [Book, show, exhibition or product review](references/examples/review.md) |
| [Source summary](references/examples/summary.md) | [Handover](references/examples/handover.md) |
| [Email](references/examples/email.md) | [Instructions](references/examples/instructions.md) |
| [Revision](references/examples/revision.md) | [Text critique](references/examples/critique.md) |
| [Argument](references/examples/argument.md) | [Direct answer](references/examples/answer.md) |
| [Progress update](references/examples/progress.md) | [Work report](references/examples/report.md) |
| [Commit message](references/examples/commit.md) | [Pull request description](references/examples/pull-request.md) |
| [Code comment](references/examples/comment.md) | [Explanatory article](references/examples/article.md) |
| [Work plan](references/examples/plan.md) | [Issue or ticket](references/examples/ticket.md) |
| [Message or notice](references/examples/message.md) | [Essay](references/examples/essay.md) |
