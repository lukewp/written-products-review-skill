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

## 2. Prepare the hop pages

Readers translate the document in their browser, so the round trip runs on a web page too.

- Build a plain HTML page from the document. Declare its language on the root element: `<html lang="en">`. The browser uses this to decide what to offer.
- Keep headings as headings. Put each paragraph in a `<p>` and each sentence in a `<span id="S1">`, `<span id="S2">`, and so on.
- Also start each sentence's text with its tag, `[S1]`. If the browser merges the spans, the tags still line up each returned sentence with its original.
- For each later hop, build a new page from the previous hop's translated text, with the same ids and `lang` set to that hop's language (`lang="ko"`, `lang="fr"`).

Leave these out of scoring. They are not drift:

- Proper nouns, people, organizations, and product names
- Code, URLs, file names, and citations
- **Direct quotations.** Flag a quotation that breaks, but do not rewrite it. Suggest a paraphrase around it or a short gloss instead.

## 3. Run the browsers

The checklist calls for the translation **built into Chrome (Google) and Edge (Microsoft)**, because that is what readers use. The two engines fail differently. A passage that drifts in both browsers is a stronger finding than one that drifts in one.

Try tier 1 first. If this surface cannot drive a browser, or the author says no, ask the author to choose tier 2 or tier 3. Recommend tier 2 for a high-stakes document. Record which tier ran.

### Tier 1: drive the author's browser, with permission

If the harness can control a browser on the author's computer, ask the author first. Put it in one message, in plain words:

> May I open Chrome (and Edge, if you have it) and use its built-in Translate on this document? I'll open a page holding the text on your computer, translate it through [the chain], and read back what comes out. Page translation sends the text to Google (Chrome) or Microsoft (Edge), just as it will when your reader translates it. I may change the browser's translation language for a step, and I'll set it back afterwards.

Wait for a yes. Do not ask, and go straight to tier 3, if the document carries classification or sensitivity markings that bar sending it to an outside service. Stage 5 reviews markings, but they bind here already.

With permission:

1. **Use the author's installed Chrome and Edge.** Not a browser bundled with an automation tool: open-source Chromium builds do not include built-in translation, so they cannot mimic the reader.
2. **Turn on translation** if it is off, in the browser's language settings (the option that offers to translate pages).
3. **Open the hop page.** If the browser will not translate a local file, serve the pages from the author's own computer (localhost). Never upload the document to a public site to get it translated.
4. **Translate it** with the browser's own control: the translate icon in the address bar, the Translate item in the main menu, or right-click, then Translate. Choose the hop's target language.
   - Browsers often hide translation for a page already in a language you read. If so, set the browser's translate-into language to the hop's language for this step. Restore the original setting when the chain is done, and tell the author what you changed.
5. **Wait until the page stops changing**, then read the translated text of each sentence id. Build the next hop's page from it.
6. **Run the whole chain in Chrome, then again in Edge.** If only one browser is installed, run it there and say so.
7. **Clean up.** Close the tabs you opened, delete the hop pages, and stop any local server.

Do not swap in Chrome's on-device translation API for scripts. It may use a different model from page translation, so it may not show what the reader sees.

### Tier 2: the author runs it

Give the author the chain and the hop-1 page (or the numbered text). Offer two ways:

- **In their own Chrome and Edge**, using Translate on each hop page. Exact, but slow: they paste each hop's translated text back so you can build the next page.
- **Faster:** paste through translate.google.com and bing.com/translator, one hop at a time. These run the same engine families as the browsers, though the output can differ slightly. They paste back each engine's final English.

### Tier 3: model hops, as a fallback

Start a separate sub-agent for **each hop**, using whatever isolated-agent facility the harness provides. Each one receives only the previous hop's text and this instruction: "Translate this literally into [language], the way a browser's built-in translation would. Do not smooth, correct, or improve it. Keep every [S#] tag." The final hop must never see the English original. If it does, it recalls the original instead of translating, and the drift disappears.

Tier 3 under-reports drift. A model translates more gracefully than Chrome or Edge, so treat its findings as a floor, not the full count. Tell the author so.

**No sub-agents:** use tier 2. Do not translate the chain yourself in this context. You cannot hide the original from yourself, so the result would look stable when it is not.

## 4. Compare and rank

Set each returned sentence beside its original. Judge **editorial intent**, not wording. Did the returned sentence say the same thing, to the same degree of certainty, about the same actor?

| Severity | Checklist label | What came back | Action |
|---|---|---|---|
| **break** | P0 | Unintelligible, or the meaning is reversed or changed: a different actor, number, or level of certainty. | Fix before release. |
| **clunk** | P1 | The meaning survives, but the return is complex or cumbersome. The original misses the plain-language target. | Rewrite. |
| **nit** | P2 | A synonym replaced the original word, and readability did not suffer. | List only. No fix needed. |
| **stable** | — | The same words, or the same intent in plain words. | Nothing. |

In the stage output, use the words **break**, **clunk**, and **nit**, not P0–P2. P1 and P2 already name the pre-review stages (Audience and First read), so the P labels would be ambiguous.

**Rank worst first.** Order by severity, then by how far the return strayed. A passage that drifted in both browsers ranks above one that drifted in one.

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

On tier 1, run the potentials through the browsers again, each inside its paragraph so the engine has context. On tier 2, give the author the potentials to run with the next resubmission. On tier 3, run them yourself through fresh hops.

Nits get no potential. List them so the author can see the engine's word choices.

## Completion criteria — assess each

- [ ] Chain stated, with language 1 matching the brief's reader language.
- [ ] Tier recorded (browser driven / author ran it / model hops). If browser driven, the author gave permission first, and any changed browser setting was restored. If model hops, each hop ran isolated and the floor caveat was given.
- [ ] Every sentence compared for editorial intent; proper nouns, code, citations, and quotations excluded from scoring.
- [ ] Drifted passages ranked worst first: break, then clunk, then nit.
- [ ] Every break and clunk has a named cause and a current/potential pair.
- [ ] Every potential re-run through the chain and reported stable or not (or handed to the author to run, on tier 2).

## Output — paste into the Stage 4 output

```
Translation round trip
Chain: English → [L1] → [L2] → [L3] → English
Tier: [browser driven: Chrome + Edge / author ran it: browsers or web translators / model hops — floor, under-reports drift]
Result: [n] break · [n] clunk · [n] nit · [n] stable of [total] sentences

Breaks:
1. [S#] Current:  "…"
        Returned: "…"   (Chrome / Edge / both; broke at [hop] if known)
        Cause:    [e.g., negated hedge]
        Potential: "…"  → re-run: [stable / drifted]
Clunks:
1. [same format]
Nits:
- [S#] "[original word]" → "[returned word]"
```
