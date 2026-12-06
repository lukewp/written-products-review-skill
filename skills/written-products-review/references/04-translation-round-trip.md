# Review 4, conditional: Translation round trip

*Derived from the checklist's "Fourth Review: Read out loud": the translation round trip item. The trigger question comes from "Before reviewing, learn."*

Load this file from Stage 4 **only** when the brief's **Translation** field names one or more reader languages. If it says "no" or "not specified", do not load it. Mark the round trip N/A in the Stage 4 output.

This is a plain-language test. Machine translation punishes the same things a hurried reader stumbles on: idioms, stacked modifiers, ambiguous pronouns, double negatives, and long nested sentences. Send the prose through three languages and back. Whatever comes back changed shows you where the original was harder than it needed to be.

## 1. Choose the chain

English → **language 1** → **language 2** → **language 3** → English.

- **Language 1 is the reader's language**, from the brief. This is the hop the real reader's engine makes.
- **Languages 2 and 3 differ from English and from each other** in script, word order, and grammar. The more distance, the more stress on the prose.
- **Default when the brief gives no language:** English → Korean → French → German → English. Korean puts the verb last and drops articles. French and German then put articles and gender back. That makes the drift compound.
- If language 1 is already in the default chain, swap in another distant language. Example: English → Spanish → Japanese → German → English.
- **Several reader languages:** run one chain per language if the author wants that. Otherwise start with the language most readers use.

State the chain in the output.

## 2. Prepare the text

Number each sentence with a tag such as `[S1]`, `[S2]`. Translation engines carry the tags through, so each returned sentence lines up with its original. Translate in paragraph-sized chunks, so each engine has the context a real reader's engine would have.

Leave these out of scoring. They are not drift:

- Proper nouns, people, organizations, and product names
- Code, URLs, file names, and citations
- **Direct quotations.** Flag a quotation that breaks, but do not rewrite it. Suggest a paraphrase around it or a short gloss instead.

## 3. Run the engines

The checklist calls for **Google Translate and Bing (Microsoft) Translator**. They fail differently. A passage that drifts on both is a stronger finding than one that drifts on one. Use tier 1 if this surface supports it. If not, ask the author to choose tier 2 or tier 3, and recommend tier 2 for a high-stakes document. Record which tier ran.

1. **Real engines.** If you have a translation tool or API access to Google Cloud Translation and Microsoft Translator, run the full chain on both. This is the test the checklist describes.
2. **Author runs it.** Give the author the chain, the numbered text, and the two engines' web addresses: translate.google.com and bing.com/translator. Ask them to run each hop by pasting the output of one hop into the next. They paste back each engine's final English. This is the original manual practice, and it tests the real engines.
3. **Model hops, as a fallback.** Start a separate sub-agent for **each hop**, using whatever isolated-agent facility the harness provides. Each one receives only the previous hop's text and this instruction: "Translate this literally into [language], the way a machine translation engine would. Do not smooth, correct, or improve it. Keep every [S#] tag." The final hop must never see the English original. If it does, it recalls the original instead of translating, and the drift disappears.

Tier 3 under-reports drift. A model translates more gracefully than Google or Bing, so treat its findings as a floor, not the full count. Tell the author so.

**No sub-agents and no translation tool:** use tier 2. Do not translate the chain yourself in this context. You cannot hide the original from yourself, so the result would look stable when it is not.

## 4. Compare and rank

Set each returned sentence beside its original. Judge **editorial intent**, not wording. Did the returned sentence say the same thing, to the same degree of certainty, about the same actor?

| Severity | Checklist label | What came back | Action |
|---|---|---|---|
| **break** | P0 | Unintelligible, or the meaning is reversed or changed: a different actor, number, or level of certainty. | Fix before release. |
| **clunk** | P1 | The meaning survives, but the return is complex or cumbersome. The original misses the plain-language target. | Rewrite. |
| **nit** | P2 | A synonym replaced the original word, and readability did not suffer. | List only. No fix needed. |
| **stable** | — | The same words, or the same intent in plain words. | Nothing. |

In the stage output, use the words **break**, **clunk**, and **nit**, not P0–P2. P1 and P2 already name the pre-review stages (Audience and First read), so the P labels would be ambiguous.

**Rank worst first.** Order by severity, then by how far the return strayed. A passage that drifted on both engines ranks above one that drifted on one.

**Find the cause** of every break and clunk in the original sentence. Name it in a few words. Common causes:

- an idiom, metaphor, or sports image ("move the needle")
- a phrasal verb ("roll out", "wind down")
- a double negative or a negated hedge ("not unlikely")
- a stack of nouns used as modifiers ("supply chain risk mitigation framework")
- a pronoun with more than one possible antecedent
- "may", "could", or "should", read as permission instead of possibility, or the reverse
- a long sentence with nested clauses
- a dropped subject or verb ("Down 4 percent, analysts say")

If an intermediate hop is readable to you, note which hop broke the passage. That helps the author see whether the reader's own language is the problem.

## 5. Propose fixes and re-run them

Give a **current/potential** pair for every break and clunk. Run each potential through the same chain, on the same tier, and report whether it comes back stable. A rewrite that drifts again is not a fix. Try once more, or tell the author the passage needs a human translator's eye.

On tier 2, give the author the potentials to run with the next resubmission. On tier 3, run them yourself through fresh hops.

Nits get no potential. List them so the author can see the engine's word choices.

## Completion criteria — assess each

- [ ] Chain stated, with language 1 matching the brief's reader language.
- [ ] Tier recorded (real engines / author ran it / model hops). If model hops, each hop ran isolated and the floor caveat was given.
- [ ] Every sentence compared for editorial intent; proper nouns, code, citations, and quotations excluded from scoring.
- [ ] Drifted passages ranked worst first: break, then clunk, then nit.
- [ ] Every break and clunk has a named cause and a current/potential pair.
- [ ] Every potential re-run through the chain and reported stable or not (or handed to the author to run, on tier 2).

## Output — paste into the Stage 4 output

```
Translation round trip
Chain: English → [L1] → [L2] → [L3] → English
Tier: [real engines: Google + Bing / author ran it / model hops — floor, under-reports drift]
Result: [n] break · [n] clunk · [n] nit · [n] stable of [total] sentences

Breaks:
1. [S#] Current:  "…"
        Returned: "…"   (Google / Bing / both; broke at [hop] if known)
        Cause:    [e.g., negated hedge]
        Potential: "…"  → re-run: [stable / drifted]
Clunks:
1. [same format]
Nits:
- [S#] "[original word]" → "[returned word]"
```
