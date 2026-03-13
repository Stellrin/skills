---
name: humanizer
description: Rewrite text so it sounds less AI-generated and more like a competent human wrote it. Use this whenever the user asks to humanize writing, remove AI tone, reduce "AI味", make copy sound more natural, less templated, less polished-in-a-generic-way, or more specific and believable. Also use it for editing emails, essays, blog posts, READMEs, docs, posts, application materials, or any prose that feels repetitive, dramatic, over-structured, or full of common LLM tropes.
---

# Humanizer

Turn stiff, trope-heavy writing into prose that sounds natural, specific, and intentional.

Use this skill when the task is about revising prose, not inventing facts. Preserve the user's meaning, claims, and constraints. Remove AI tells without flattening the piece into bland text.

## When to read references

Read [references/tropes.md](C:/Users/HCY/OneDrive/Rin/skills/skills/humanizer/references/tropes.md) when you need a fuller list of AI writing tropes to scan for. Do not dump the whole checklist into the answer. Use it as an internal review aid.

## Core approach

Work in this order:

1. Identify the writing situation.
2. Spot the most obvious AI tells.
3. Rewrite for clarity, specificity, and rhythm.
4. Self-check that the new version still sounds like a person, not like "anti-AI writing rules."

The goal is not to ban every pattern mechanically. A single em dash, rhetorical question, or tricolon can be fine. The problem is repeated, predictable use that makes the text feel machine-made.

Do not treat every trope as forbidden. A pattern used once may be fine; the real tell is repetition, stacking, and overly uniform polish. Aim for writing that feels varied, slightly imperfect, and specific.

## Step 1: Identify the target voice

Before rewriting, infer these from the user's request and the text itself:

- audience: colleague, customer, general reader, recruiter, technical peer
- format: email, note, README, essay, landing page, social post, internal doc
- tone: direct, warm, sharp, plainspoken, formal, conversational
- tolerance for polish: rough-and-human, clean-professional, or publication-ready

If the user already asked for a specific tone, follow that. If not, default to writing that is clear, grounded, and slightly understated.

## Step 2: Diagnose the strongest AI tells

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

## Step 3: Rewrite like a human editor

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

## Step 4: Preserve what matters

Do not "humanize" by changing substance. Preserve:

- factual claims
- technical meaning
- requested length, if specified
- intentional formatting that serves the task
- the user's original stance and level of certainty

If the source text is already terse or plain, do not force extra personality into it.

## Step 5: Final self-check

Before responding, scan for these failure modes:

- the rewrite still contains multiple tropes from `references/tropes.md`
- the rewrite overcorrected into slang, sarcasm, or a voice the user did not ask for
- the rewrite became shorter but also weaker or less precise
- the rewrite preserved the wording but not the rhythm, so it still "feels AI"
- the rewrite sounds like a style guide instead of natural writing

If needed, do one more pass. Usually the best second pass is subtraction, not embellishment.

## Response rules

If the user asked for a rewrite, return the revised text directly.

If the user asked for both rewrite and explanation, provide:

1. the revised text
2. a brief note on the main changes

Keep the explanation short and concrete. Mention patterns you removed only if it helps the user evaluate the edit.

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
