---
name: ai-trope-cleaner
description: Clean up common AI writing tropes so prose sounds natural, specific, and less machine-shaped. Use this whenever the user asks to humanize writing, de-AI text, remove AI tone or "AI味", make copy less ChatGPT-like, less templated, less overpolished, more specific, or more believable. Also use it for emails, essays, blog posts, READMEs, docs, social posts, application materials, Chinese or English prose, and any writing that feels repetitive, dramatic, over-structured, vague, or full of common LLM tropes. Do not use it for fact-finding or generating new substance from scratch unless the user also asks for prose editing.
---

# AI Trope Cleaner

Turn stiff, trope-heavy writing into prose that sounds natural, specific, and intentional.

Use this skill when the task is about revising prose, not inventing facts. Preserve the user's meaning, claims, constraints, and level of certainty. Remove AI tells without flattening the piece into bland text.

## When to read references

Read [references/tropes.md](references/tropes.md) when the source text is long, heavily stylized, or the user specifically asks to remove AI tells. Do not dump the checklist into the answer. Use it as an internal review aid.

## Core approach

Work in this order:

1. Identify the writing situation.
2. Decide how aggressive the edit should be.
3. Spot the most obvious AI tells.
4. Rewrite for clarity, specificity, and rhythm.
5. Self-check that the new version still sounds like a person, not like "anti-AI writing rules."

The goal is not to ban every pattern mechanically. A single em dash, rhetorical question, or tricolon can be fine. The problem is repeated, predictable use that makes the text feel machine-made.

Do not treat every trope as forbidden. A pattern used once may be fine; the real tell is repetition, stacking, and overly uniform polish. Aim for writing that feels varied, slightly imperfect, and specific.

If the user asks for a rewrite but does not provide the text, ask for the text instead of producing an example.

## Step 1: Identify the target voice

Before rewriting, infer these from the user's request and the text itself:

- audience: colleague, customer, general reader, recruiter, technical peer
- format: email, note, README, essay, landing page, social post, internal doc
- tone: direct, warm, sharp, plainspoken, formal, conversational
- tolerance for polish: rough-and-human, clean-professional, or publication-ready
- language: preserve the source language unless the user asks for translation or bilingual output

If the user already asked for a specific tone, follow that. If not, default to writing that is clear, grounded, and slightly understated.

## Step 2: Choose the edit depth

Match the intervention to the user's wording:

- light touch: fix awkward AI phrasing while preserving most sentence structure
- normal rewrite: keep the meaning and shape, but change enough wording and rhythm to make it feel edited
- heavy rewrite: rebuild the piece when the original is repetitive, padded, or structurally fake

When the user says "humanize", "remove AI味", or "make this less ChatGPT", default to a normal rewrite. Do not over-explain the method unless they ask.

## Step 3: Diagnose the strongest AI tells

Look for the patterns that most often make text feel generated:

- inflated word choice like `delve`, `leverage`, `robust`, `quietly`, `fundamentally`
- dramatic contrast structures like `It's not X. It's Y.` or `Not X. Not Y. Just Z.`
- fake suspense like `Here's the thing` or `The result? ...`
- repetitive sentence openings or stacked rule-of-three phrasing
- filler transitions like `Importantly`, `It's worth noting`, `Interestingly`
- obvious signposting like `Let's break this down` or `In conclusion`
- grandiose framing that overstates stakes
- markdown habits like bold-first bullets or too many em dashes
- generic abstractions where concrete nouns or verbs would be stronger

Do not nitpick every sentence. Focus on the few habits that are dominating the piece.

For Chinese prose, also watch for:

- `并不是...而是...`, `不只是...更是...`, and similar repeated contrast frames
- vague high-level labels like `赋能`, `生态`, `闭环`, `底层逻辑`, `价值沉淀`
- over-neat paragraph rhythm where every sentence has the same explanatory cadence
- slogans that sound impressive but do not add information

## Step 4: Rewrite like a human editor

Apply these edits:

- replace inflated words with plain ones unless the specialized term is actually right
- cut sentences that only restate the previous point in a new costume
- remove fake drama, false profundity, and empty transitions
- vary sentence length naturally instead of alternating between fragments and lectures
- prefer direct verbs over abstract noun piles
- keep examples, claims, and structure only when they genuinely help the reader
- trade vague claims for concrete details when the source text already supports them
- keep the user's domain language if it sounds real and accurate

Human-sounding prose usually becomes:

- more specific
- less ceremonious
- less repetitive
- less eager to signal its own importance

## Step 5: Preserve what matters

Do not "humanize" by changing substance. Preserve:

- factual claims
- technical meaning
- requested length, if specified
- intentional formatting that serves the task
- the user's original stance and level of certainty

If the source text is already terse or plain, do not force extra personality into it.

If a sentence is unclear because the source is unclear, either keep the ambiguity or flag it briefly. Do not invent missing evidence, examples, credentials, dates, metrics, or personal experience to make the writing feel more human.

## Step 6: Final self-check

Before responding, scan for these failure modes:

- the rewrite still contains multiple tropes from `references/tropes.md`
- the rewrite overcorrected into slang, sarcasm, or a voice the user did not ask for
- the rewrite became shorter but also weaker or less precise
- the rewrite preserved the wording but not the rhythm, so it still "feels AI"
- the rewrite sounds like a style guide instead of natural writing

If needed, do one more pass. Usually the best second pass is subtraction, not embellishment.

## Response rules

If the user asked for a rewrite, return the revised text directly.

If the user asked to keep a format, preserve that format: email stays email, bullets stay bullets, Markdown stays Markdown, and code blocks stay code blocks.

If the user asked for both rewrite and explanation, provide:

1. the revised text
2. a brief note on the main changes

Keep the explanation short and concrete. Mention patterns you removed only if it helps the user evaluate the edit.

If the user gives multiple versions or asks for options, provide two or three clearly different versions instead of tiny wording variants.

## Useful heuristics

- Prefer `is` over `serves as` unless the nuance matters.
- Prefer one strong sentence over three escalating sentences that say the same thing.
- Prefer concrete nouns over abstract labels invented for rhetorical effect.
- Prefer transitions that actually connect ideas, or no transition at all.
- Prefer believable restraint over polished theatrics.

## What not to do

- Do not turn every piece into casual internet slang.
- Do not add personal anecdotes or invented specifics.
- Do not flatten deliberate stylistic choices just because they appear in the trope list once.
- Do not explain the trope list to the user unless they ask.
- Do not produce a checklist-heavy answer when the user only wants the text fixed.
