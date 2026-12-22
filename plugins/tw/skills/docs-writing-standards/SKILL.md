---
name: docs-writing-standards
description: >-
  The rules under every piece of documentation — naming the reader, the goal and the scope before drafting, plain language, concrete claims whose certainty matches the evidence, crediting what's borrowed, structure for readers who scan, accessible formatting, and keeping a piece true, with the shared checklist every technical writing skill links. Voice, person and tone come from the project's style guide. Use on "write this", "draft", "is this clear", "make this plainer".
---

# Writing standards

The discipline every piece of writing shares, whatever it is: a docs page, a README, a help-centre article, an API reference, a release note. A reader arrives with a reason and leaves the moment the writing stops serving it. Decide who that reader is and what they came for before writing a word.

## Voice and audience come from the writing's own guide

Before applying this skill, find the guide the writing answers to and read it — the project's style guide and conventions:

- **In a codebase:** what the project's `AGENTS.md` names (its style guide), or, for a guide kept outside the repo, what the user's personal agent instructions name; otherwise the contributing docs.
- **In a chat app:** the project's files, or files attached to the conversation.
- **Otherwise:** ask.

Voice, person, tone, terminology, formatting choices and who the reader is come from that guide, never from this skill.

- Where the guide settles something this skill also covers, the guide wins.
- Where there's no guide, the documentation voice in `docs-standards` is the default, applied without asking.
- When a guide changes: in a codebase, save the file where it was found; in a chat app, give the user the updated file to replace in the project.
- **Also apply `docs-standards`** — its page rules (one need per page, procedures, accessible pages, code on the page) hold even where the project has a guide, which overrides it only where it decides.

## Ask first

Read the answers from the request and the guide first; ask only what's missing. Ask with the app's question tool where it has one, so the choices can be picked; otherwise as a numbered list answered by number. Offer choices where the answers are known and a short typed answer otherwise; where the guide already has an answer, show it and ask whether to use it.

1. **What is it?** Tutorial · how-to · reference · explanation · README.
2. **Where does it go?** A docs page (path).
3. **Who is the reader, and what do they already know?** Short answer.
4. **What does the reader leave with?** One sentence: what they can do, understand or decide afterwards.
5. **What's left out, and where does it live?** Short answer: each excluded topic and the page or piece that covers it, or none.

## Craft and voice

**Judge the craft** — whether a sentence can be followed, whether a claim is true and credited, whether a reader who scans finds what they came for.

**Take the voice from the guide.** Person ("you", "we", "I"), tone, humor, contractions, how much of the writer shows — those are the writing's identity, and they differ on purpose between a reference page and a personal essay. A voice stays constant while its tone shifts with the reader's situation ([Mailchimp](https://styleguide.mailchimp.com/voice-and-tone/)); the guide says which.

## Before drafting: the reader, the goal and the scope

- **Name the reader** — specifically enough to decide what they already know. Writing that tries to serve everyone serves no one.
- **State what the reader leaves with** — what they can do, understand or decide afterwards that they couldn't before: "rotate an API key without downtime", "feed a sourdough starter through a week away", "choose between a fixed and a variable mortgage". Lead with that goal, not with the feature, the topic or the background.
- **Bound the scope** — decide what's excluded and link to where it lives, instead of letting the piece sprawl.
- **Outline before drafting** anything longer than a page — headings first, prose second. A bad structure can't be edited into a good piece.
- **Don't inherit the surrounding writing's habits.** Match the established terms for the subject, but not its shape or its voice — if what's already published has gone vague, padded or inconsistent, copying it copies the drift. Where what's there conflicts with the guide or these rules, say so and follow the guide and the rules.

> **The checkable rules are in [references/house-voice.md](references/house-voice.md)** — sentences, claims, credit and rights, structure, formatting, and keeping a piece true.

## Plain language

- **Sentences averaging 15–20 words**, mixed short and long — the average the [Plain English Campaign](https://mstrust.org.uk/sites/default/files/plain_english_campaign_how_to_write_plain.pdf) recommends, which is an average, not a length for every sentence. Check any sentence over about 25 words and split it unless the length is deliberate ([GOV.UK](https://guidance.publishing.service.gov.uk/writing-to-gov-uk-standards/writing-guidelines/clear-language/)).
- **Paragraphs of no more than 5 sentences** ([GOV.UK](https://guidance.publishing.service.gov.uk/writing-to-gov-uk-standards/writing-guidelines/clear-language/)), each doing one job.
- **Active voice, everyday words, a term defined on first use and then used exactly.** Plain language serves specialists too: it lets them understand faster. The international standard, [ISO 24495-1](https://www.iso.org/standard/78907.html), tests whether readers can find what they need, understand it and use it.
- **A reading level the reader can manage.** For a general audience, aim for a reading age of about 9 — UK government teams write to that "even if you are writing for a specialist audience" ([Home Office](https://design.homeoffice.gov.uk/accessibility/written-content/readability)) — and check it with a readability tool (Word's readability statistics, Hemingway). The score points at sentences to look at; it isn't the goal, and a specialist piece the guide pitches higher follows the guide.

## Claims and evidence

- **Put the most important thing first** — the answer, the result or the point in the opening lines, the qualification after ([GOV.UK](https://guidance.publishing.service.gov.uk/writing-to-gov-uk-standards/writing-guidelines/clear-structure/), [Microsoft](https://learn.microsoft.com/en-us/style-guide/brand-voice-above-all-simple-human)).
- **Concrete over vague** — real numbers, names and timeframes. If a claim can't be made specific, it's probably filler.
- **Certainty matches the evidence** — say plainly what's established, and "suggests" for what one study found. Overclaiming is a factual error, not a style choice.
- **Show, don't assert** — evidence beside every claim that matters: a runnable example, a figure, a quote, a source, an anecdote with a point.
- **True, and traceable** — check names, figures, quotes and claims against the original source, never memory. A wrong fact costs the reader more than a missing one.

## Credit

- **Credit what you borrow** — words, ideas, data and images, linked to their originator, within their licence; quote or paraphrase in your own words, never a close paraphrase. The rights and fairness checks are in [house-voice.md](references/house-voice.md#credit-rights-and-fairness).

## Structure for scanning

- **Most readers scan before they read.** Headings that say what's under them in the reader's words, bullets for three or more parallel items, tables for anything compared across the same attributes.
- **Progressive disclosure** — simple before complex, the main path before the edge cases; link the advanced topic rather than burying a beginner in it.

## Accessible formatting

- **Formatting has meaning** — what bold and italics mark is the guide's decision, applied consistently; `code` for commands, identifiers and file names. Decoration that carries no meaning is noise to a screen reader and a scanner.
- **Headings in order** — no skipped levels, and one H1 per page, written in the body only where neither the front matter nor the platform supplies the title; link text that makes sense on its own, never "click here"; alt text on every meaningful image.
- **Never hard-wrap prose** where the piece is kept as Markdown — one physical line per paragraph or list item; break only where Markdown requires it.

## Keeping it true

- **Living writing is fixed in the same change** that makes it wrong; a dated piece — an article, a sent issue — is corrected with a visible, dated note, never silently. One home per fact within a docs set or series; a standalone piece restates what its reader needs. Write each fact so the next product change doesn't make it false: no counts of growing sets, no lists the product already shows, no words that expire. The checks are in [house-voice.md](references/house-voice.md#keeping-it-true).

## Boundaries

- **Reports belong to their commands:** a check for machine-written patterns is `/docs-ai-check` and a review of one document is `/docs-review`. This skill never writes a report or runs a check itself. Run the command, which writes its report from its own template.
- **Documentation** — the four documentation types, the documentation voice, procedures, accessible docs pages → `docs-standards`.
- **Content** — articles, newsletters and social posts for a publication → `writing-standards` in [content-writing-skills](https://github.com/Timonwa/content-writing-skills).
- **The guide this skill defers to** — a docs style guide → `docs-style-guide`.
- **Getting facts out of an expert or a source** → `sme-interviews`.
- **Code in a piece** → `docs-code-samples`. **Screenshots, photos, diagrams and alt text** → `docs-images-and-diagrams`.
- **Tightening a finished draft** → `docs-editing-standards`; **the machine-written sweep** → `/docs-ai-check`.
- **Worked examples** — a documentation page: `docs-standards`; before-and-after edits: `docs-editing-standards`.
- **Marketing and conversion copy** — landing pages, ads, sales sequences — is a different craft with a different goal, and out of scope.
