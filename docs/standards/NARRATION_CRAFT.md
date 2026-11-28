# Narration Craft Standard

`05_teaching_script.md` is the narration every learner hears. It must sound like an excellent teacher talking, not like a textbook read aloud. Stage S7 writes it; check P-05 measures it.

## Vividness & Analogies

- Open every part with a concrete scene: who, where, when, what is at stake, with real numbers from the source (or badged hypothetical ones). The listener should be able to picture it within 15 seconds.
- Use specific situational detail ("a saddle-maker's apprentice in 1790s Boston, asking the town for a loan to open his own shop") instead of abstractions ("economic agents need capital").
- **Appropriate use of analogies:** Use fresh, domain-appropriate analogies when they genuinely clarify a core concept (never reuse analogies recorded in `course_glossary.json`). Explain **where an analogy breaks down** when continuing past the analogy could mislead the learner. Do **not** force a registered analogy into narration if it is unsuitable, misleading, or irrelevant—omit it with a clear pedagogical reason.
- Use contrast and tension: what most people believe versus what actually happens.

## Informativeness, Explanations & Walkthroughs

- Every scene teaches at least one cited fact. No filler scenes (`C-01`, validator-enforced).
- **Causal explanations:** Explain cause, mechanism, effect, who is affected, and why it matters rather than stating outcomes without reasoning.
- **Logical transitions & concept relationships:** State explicitly how the current scene or concept connects to what came before and why the next step is needed.
- **Formula explanations:** Before displaying or reading a formula, state in plain language what it computes and why it exists; explain every key variable and unit (`C-14`).
- **Numerical walkthroughs:** Speak worked examples step by step, matching on-screen steps and rounding (`C-13`). Explain what each number represents and what it means for the learner.

## Clarity & Voice

- One idea per sentence. Average sentence length 8 to 22 words; no sentence over 35 words (`P-05`, validator-enforced).
- Signpost transitions: "First...", "Now here is the problem...", "Let's put real numbers on it...".
- Speak numbers, units and symbols the way a teacher would. Every beat has a `display` form for subtitles and a `spoken` form for TTS when pronunciation differs.
- Words per beat: 25 to 75 for English (`P-05`, validator-enforced). Split longer beats.
- Banned filler: "as we all know", "it goes without saying", "needless to say", "in today's world", "let's dive in", "without further ado", "at the end of the day" (`P-05`).
- **Instructor voice:** From `s00b2` onward, a single authoritative instructor speaks directly to the learner without artificial banter. Note that Scene 0 Beat 1 (`s00b1`) uses `speaker: "novice"` to pose the opening learner question (`P-01`, validator-enforced), followed by `speaker: "mentor"` in `s00b2`.

## Hindi and Bilingual Clarity

- **Word budget (`P-05`, validator-enforced):** Hindi preserves the `1.3x` budget factor (`BUDGET_FACTOR.hi = 1.3` in `src/pedagogy/narration-metrics.ts`) because Hindi grammar uses separate postpositions and auxiliaries. Do **not** tighten Hindi word limits or apply English Flesch-Kincaid readability formulas to Hindi.
- **Qualitative Hindi/Hinglish guidance (documented / L6 review):**
  - Use natural, conversational Hinglish in Devanagari script; avoid dense, overly Sanskritized vocabulary that obscures meaning.
  - Never drop in unexplained English technical terms; define and introduce them just-in-time (`P-03`) and keep technical terminology consistent between `en` and `hi`.
  - Avoid nested or unnecessarily long clause chains even within the `1.3x` word budget.
  - Handle pronunciation-sensitive acronyms, symbols, and numbers carefully in `spoken` text (e.g., phonetic Devanagari or clear English pronunciation) so TTS renders them cleanly.
  - On-screen text stays in the configured `displayLanguage` (`C-15`, validator-enforced).

## Script format

Per scene, per beat: `speaker`, `narration.<lang>.display` and `.spoken`, `subtitle.<lang>` (phrases of at most 16 words, built from word timings), `onScreenIntent`, `sourceFactIds`, `newTerms`, `pauseAfterMs`.

## Measured by P-05

Average and maximum sentence length, beat word budget, banned filler phrases, and a readability estimate against the audience level in `book.config.json`. Findings name the beat and the sentence that broke the rule.
