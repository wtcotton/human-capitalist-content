---
name: "remove-ai-words"
description: "Find and remove AI-sounding words and patterns from text, based on Wikipedia's Signs of AI writing guide. Use to audit a draft, rewrite it to sound human, or check copy before publishing."
---

# Remove AI Words

Based on the full text of Wikipedia's "Signs of AI writing" (WikiProject AI Cleanup), as captured December 10, 2026. Two modes: **audit** a piece of text, or **write/rewrite** so the signs never show up. The guide targets Wikipedia, so the business-writing translations near the end adapt it to marketing copy, posts, emails, reports and change notes.

## Core principles

1. **Density and specificity decide the verdict.** Every sign appears in some human writing. Several signs clustered in a short passage with nothing specific to the writer is the signal. Newer AI output also gives a rough test: the subject gets simultaneously less specific and more exaggerated ("inventor of the first train-coupling device" turns into "a revolutionary titan of industry"). Models drift toward the statistically average, broadly pleasant phrasing, so unusual, concrete, nuanced facts drop out.
2. **Fix the underlying problem.** The signs point to deeper issues: empty significance claims, missing facts, unsupported attributions, invented sources. Swapping a flagged word for a synonym leaves the problem in place and makes review harder. Add the missing specifics or cut the sentence.
3. **Describe patterns in the text and leave authorship accusations out.** Humans are bad at telling human and LLM text apart (2025 studies found accuracy near chance, 57% for AI texts and 64% for human texts among German-thesis experts). Experienced heavy users of LLMs did far better in one preprint (about 90% of AI text caught, 3.3% of human text misflagged). Detector tools beat chance but carry real error rates and fail on paraphrased text. Human speech and writing is also drifting toward LLM habits, so overlap grows over time.
4. **Signs drift by model and by year.** Each model and version has its own idiolect. Mark time-sensitive signs with an era when reporting them.
5. **Words overused by AI are the literal words listed.** Their synonyms are not implied. Check context too ("underscore" can be a literal underline mark).

## Most common signs in newly generated text (as of late 2026)
Markdown left in plain text, AI-style change summaries, hedging disclaimers about source availability and usage, vague expressions of connection or association, and undue emphasis on identification by primary sources. Check these first on recent text.

## Catalog of signs

### Content
- **Undue emphasis on significance, legacy and broader trends.** Words to watch: stands/serves as, is a testament/reminder, a crucial/pivotal/vital/key role/moment, underscores/highlights its importance, reflects broader, symbolizing its enduring, contributing to the, setting the stage for, marks a shift, key turning point, evolving landscape, focal point, indelible mark, deeply rooted, forms part of the wider. Appears even on mundane subjects such as etymology or population data, sometimes after a preamble admitting the topic is minor. For species or places, watch for tenuous links to the ecosystem, culture or conservation.
- **Claims that a topic shaped wider discussions.** "Has shaped conversations/debate about X, Y, and Z," often as a triplet.
- **Undue emphasis on notability and media coverage.** Independent coverage, regional or trade media, "featured in," long lists of outlets, with the focus on the sources and their classification. Strongest in tools released mid-2025 to mid-2026. Awards and recognition sections are near-ubiquitous in AI drafts.
- **Undue emphasis on identification by primary or tertiary sources (2026).** Records, databases, filings or CVs "identify," "list" or "describe" the subject as something. Stilted, formulaic phrasing about what a source says about the subject.
- **Undue emphasis on online presence.** "Maintains an active/strong digital or social media presence."
- **Superficial analysis.** A present-participle tail that gestures at meaning: highlighting..., underscoring..., ensuring..., reflecting..., contributing to..., fostering..., encompassing..., enhancing..., valuable insights, aligns/resonates with. Newer tools with web search may attach these claims to named sources whether or not the source says anything close.
- **Vague expression of connection or association (2026).** "Associated with," "connected to," "in connection with" instead of the plain relationship. "Was associated with leadership of ExampleCorp" replaces "was CEO of ExampleCorp." Often paired with buzzspeak such as "widely associated."
- **Vague attributions and overgeneralized opinion.** "Industry reports," "observers have cited," "experts argue," "some critics argue," "several sources" when one or two are cited, example lists implied to be non-exhaustive. The guide flags its own examples here as dated, so treat as an older-model sign.
- **Outline-like challenges and future prospects.** "Despite its [positive words], X faces several challenges... Despite these challenges...," then a vaguely positive or speculative close, often in a rigid outline with a Future Prospects section. The rigid formula is the sign. Mentioning a challenge is fine.
- **Formulaic headings.** "X and Y" section titles and "Awards and recognition."
- **Regression to generic.** No named person, number, product, date or consequence. Neat statistics with no traceable origin.

### Language and grammar
- **AI vocabulary in high density** (one or two words prove nothing, dense co-occurrence is among the strongest tells). Words to watch: Additionally (opening a sentence), align with, boasts (for "has"), bolstered, crucial, deep dive, delve, emphasizing, enduring, enhance, fostering, garner, highlight (verb), interplay, intricate/intricacies, landscape (abstract), meticulous, pivotal, robust, showcase, tapestry (abstract), testament, underscore (verb), valuable, vibrant.
  - 2023 to mid-2024 (GPT-4 era): Additionally, boasts, bolstered, crucial, delve, emphasizing, enduring, garner, intricate, interplay, key, landscape, meticulously, pivotal, underscore, tapestry, testament, valuable, vibrant.
  - Mid-2024 to mid-2025 (GPT-4o era): align with, bolstered, crucial, emphasizing, enhance, enduring, fostering, highlighting, pivotal, showcasing, underscore, vibrant.
  - Mid-2025 to mid-2026 (GPT-5 era): emphasizing, enhance, highlighting, showcasing, plus the coverage and notability vocabulary above.
  - Mid-2026 onward (single, flagged-unreliable source): challenge, clearer, dependable, echoed, foster, leverage, matters, multifaceted, practical, prioritize, quietly, steady, universally, with shorter sentences (roughly 8 to 20 words) and heavy comma and period use.
  - Grok leans on pseudo-scientific words such as causal, empirical, correlate, and keeps overusing underscore.
- **Avoidance of basic copulatives.** "Serves as," "stands as," "marks," "functions as," "represents a" instead of "is"; "boasts," "features," "offers," "maintains" instead of "has"; "refers to" in lead sentences. Elaborate versions link to vague association ("ventured into politics as a candidate" for "was a candidate"; "began his career as" for "was"). Also seen in AI copyedits that "improve" plain "is" sentences. The guide marks this as partly dated.
- **Syntax that human writers use more.** Simple is/has phrases ("there is a," "it has a"), plain words (wrote, moved, used, tried, died over authored, relocated, utilized, attempted, passed away), superlative or definitive statements (one of the best, was the first), qualifiers and intensifiers (very, perhaps, tends to), short wordy constructions (as a result of, in order to, the fact that). AI text avoids these in pursuit of a formal, neutral tone.
- **Negative parallelisms.** Three shapes: "not only X but also Y" and "it is not just X, it's Y"; "it's not X, it's Y" and "no X, no Y, just Z"; and the reversed "Y rather than X," which is especially common in recent output. Also spreads across two sentences. Human writers use these too, most often in myth-busting listicles.
- **Leads treating titles as proper nouns.** For list or broad topic titles, an opening line that defines the title as an entity: "Historic churches of X refers to..."
- **Rule of three.** Adjective triplets and short-phrase triplets that make shallow analysis look thorough. Stronger evidence in places where nobody bothers with flourishes, such as change summaries.
- **Connectors and signposts.** Furthermore, Moreover, Additionally, "It's important to note that." A single transition word is a weak sign.
- **Elegant variation.** Rotating synonyms to avoid repeating a word (older models with repetition penalties). Non-native English writers may do this as well. Separate AI-generated pieces inserted in separate edits may not show it.
- **Reduced punctuation variety (newest models).** Models hard-coded to avoid em dashes lean on commas and periods more than human text does.

### Style and formatting
- **Em dashes** (the guide dates this indicator 2022 to September 2026). Used where commas, colons or parentheses fit, often spaced, often in punched-up parallel clauses, more common in discussion text than in articles. A July 2026 study found Claude was the only contemporary model using more than professional writers. Newer models often suppress them. Use only with other signs.
- **Title Case headings** where sentence case is the norm.
- **Overused boldface**, including stray asterisks that attempt bold.
- **Inline-header vertical lists.** Each item opens with a bold label and colon.
- **Wrong heading levels**, such as a level 1 heading with the document title or several level 1 headings.
- **Emoji** at the start of headings or list items.
- **Curly quotes and apostrophes** in contexts that use straight ones. Weak alone.

### Communication aimed at the user (strongest tells)
- **Collaborative phrases left in text:** "I hope this helps," "Of course!", "Certainly!", "You're absolutely right!", "Would you like...", "let me know," "here is a...," "more detailed breakdown," advice to check or verify before publishing. Also hidden comments with drafting instructions and notes to the person who prompted the text.
- **Hedging disclaimers about source availability and use.** Mid-2026 to present: "should be treated as X rather than Y," "does not by itself establish," "based on available information," "specific details are limited," "in the provided sources," and "should not be confused with" (less reliable). Before mid-2026 these were rare. 2024 to 2025 versions claim details are not publicly available or that the person "maintains a low profile," with speculative guesses at what is missing. 2023 to 2024 versions add didactic "important to note" warnings.
- **Placeholders left unfilled:** [Entertainer's Name], "(Add your channel URL here)," "Evidence to be supplied," access-date=2025-XX-XX, example.com/source1 links, [Year] and [Founder Names].
- **Older refusals and cutoffs:** "As an AI language model," "I cannot offer medical advice, but I can...," "As of my last knowledge update."
- **Abrupt cut-offs** where text stops mid-thought. A bad paste can cause this too.

### Markup and citations
- Markdown in plain text: asterisks for bold, # headings, --- dividers, [url](text) links, triple-backtick code blocks.
- Tool artifacts: contentReference[oaicite:1], turn0search0, [cite: 1], the return arrow character after footnotes, and UTM parameters on URLs (utm_source=openai, utm_source=chatgpt.com, utm_source=copilot.com, referrer=grok.com). A UTM tag proves a tool found the link and does not prove the tool wrote the text.
- Broken or never-real links (404s absent from web archives), invalid ISBN checksums, DOIs that fail or resolve to unrelated papers, plausible journal citations that do not exist or whose cited pages do not support the claim, book citations without page numbers or with pages that fail verification.
- Incorrect reference mechanics, such as reuse syntax after every sentence. Outdated or implausible access dates in older output.

### Comments and replies written with AI
Misquoted policies or invented shortcuts, long comments divided into titled sections, a clerk or customer-service tone ("carefully reviewed," "apologize for any inconvenience," "please point out specific issues and I will resolve them"), downplaying AI use, urging critics to fix content and drop the origin question.

### Change summaries, commit messages and status notes
AI summaries follow templates:
- Canned assurance of policy or style compliance: ensured that, adheres to, refined, enhanced, streamlined, improved, complies with guidelines, neutrality, verifiability, clarity, flow. More stacked assurances mean a stronger sign.
- Procedural mentions of what was left alone or avoided: preserved, retained, avoided, ensured, aiming to. Humans seldom mention what they did not change.
- Gratuitous notes that sources were added and how they are classified: sourced information, verified details, independent, secondary, peer-reviewed.
- Itemized parameter, template or field names with their markup.
- Mentions that the edit addressed reviewer feedback.
Human summaries are short and terse ("Added a source for X," "ce"). Chatbot preambles can leak in. The more a summary deviates from the formula, the less likely it is AI.

### Other signals
- **Pronounced shift in style** against the same person's earlier writing, particularly writing from before November 2022. Style that stayed consistent from before chatbots points to a human.
- **Reviewer-facing statements inside the document** claiming neutrality, reliable sourcing or notability, and disclosures that read like compliance notes.
- **Pre-placed or implausible maintenance templates** and content-free "declined" or review banners.
- **Canned profile pages:** "About Me / My Interests / Let's Connect!" with emoji and fake bold.
- **Model differences.** In 2024 to early 2025 samples, ChatGPT and Grok focused more on broader context and wrote longer than Gemini and Claude. Treat as a historical snapshot.

### Signs of human writing
Text dated before November 30, 2022 cannot be chatbot output. A person can explain their choices and supply the real source behind a citation. Consistent style across years before and after chatbots points to a human.

### Ineffective indicators (do not flag on these alone)
Perfect grammar. Mixed casual and formal registers. "Bland" or "robotic" prose. Formal, academic or fancy vocabulary in general. Transition words in isolation. Unsourced content. Bizarre or perfectly correct markup.

### Historical indicators (older models, still useful for old text)
- **Promotional language, 2023 to 2025:** boasts a, vibrant, rich, profound, enhancing, showcasing, exemplifies, commitment to, natural beauty, nestled, in the heart of, groundbreaking, renowned, featuring, diverse array. Travel-guide or press-release tone, though AI avoided plain superlatives like "the best."
- **Knowledge-cutoff statements, 2022 to 2023.**
- **Section summaries:** "In summary," "In conclusion," "Overall," Conclusion sections, paragraphs ending with a restatement.
- **Prompt refusals** with apologies.
- **Unused named references** and similar reference-list errors.

## Mode 1: Audit

1. Read the whole text once, then scan by category. Start with the late-2026 common signs.
2. Report:
   - **Verdict:** low, moderate or high density, with a one-sentence reason.
   - **Findings:** each sign with a short quoted example (under 15 words) and the underlying problem it points to (unsupported claim, missing fact, empty significance, unverifiable source).
   - **Strongest evidence first:** chat artifacts, placeholders, tool markup and broken citations outrank vocabulary and punctuation.
   - **Era note** when a sign dates the text to a model generation.
3. List sources, statistics and quotes to verify before publishing. Check DOIs, ISBNs and links.
4. State the limits: this is pattern detection and cannot prove authorship.

## Mode 2: Rewrite

1. Run the audit silently.
2. Fix problems at the root:
   - Replace significance and legacy claims with the concrete fact, number, name, date or consequence. If none exists, cut the sentence.
   - Name the source for every attribution, or drop the attribution.
   - State relationships plainly ("was CEO of X" over "associated with leadership of X").
   - Use "is" and "has" and plain verbs. Allow superlatives, qualifiers and short wordy phrases when they carry the meaning.
   - Rewrite every contrast construction as a direct statement of the point.
   - Match list length to the content. Two items or five when the facts give that.
   - Cut section-ending summaries, signposting, chat filler and hedging disclaimers about sources. Say what is known and what is unknown in one plain sentence.
   - Use sentence-case headings, light bold, one heading level scheme, and varied punctuation chosen sentence by sentence.
   - Vary paragraph and sentence length. Let a word repeat when it is the right word.
   - Keep change notes and commit messages short and factual, with no compliance language or mentions of what was left unchanged.
3. Keep the author's meaning, facts and voice. If a voice or style skill applies to the user, apply it after this pass.
4. Return the rewrite plus a short list of what changed and the gaps the author must fill with real specifics (numbers, names, sources).

## Applying the guide outside Wikipedia
The guide says some signs may not carry over. These translate well to business writing:
- Significance and legacy claims become "a testament to our commitment," "underscores the importance of," "reshaping the landscape."
- Notability and coverage emphasis becomes "recognized by industry analysts," "featured in leading publications," "award-winning," with no named source.
- Online presence boilerplate becomes "maintains a strong digital presence."
- Vague association becomes "aligned with," "in partnership with," "connected to" where a concrete relationship exists.
- Participle tails, negative parallelisms, rule-of-three taglines, inline-bold bullet lists, emoji bullets and chat leftovers apply as written.
- Citation checks apply to any report or post with statistics or links.
Treat typographic and markup signs (curly quotes, bold, em dashes) as weak evidence in email, Word and social platforms, where autoformatting is common.

## Source note
Built from the full text of the Wikipedia page "Signs of AI writing" (en.wikipedia.org/wiki/Wikipedia:Signs_of_AI_writing), captured December 10, 2026. The page is descriptive, edited often, and says its own signs shift between models. Recheck the live page when accuracy matters.