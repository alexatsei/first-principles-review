# Failure Modes Taxonomy

A comprehensive reference of the patterns that cause outputs to degrade — whether produced through iterative collaboration, solo authorship, or AI generation. These are the things to scan for during a first-principles review.

## Conversational Failure Modes

These arise from the dynamics of the exchange that produced the output. They're most relevant when reviewing something that went through multiple rounds of feedback, but echoes of them can appear in any work that evolved over time.

### 1. Convergence Drift
**What it is:** Each iteration addressed the latest feedback faithfully, but the cumulative edits pulled the output in incompatible directions. The output "converged" on satisfying every individual request while diverging from overall coherence.

This includes what might be called the "Frankenstein Effect" — where heavy revision across multiple rounds creates visible seams between different versions. Voice shifts between sections, some parts assume beginner knowledge while others assume expertise, formatting conventions change halfway through. These are symptoms of the same underlying problem: the output was edited piecewise without anyone rereading the whole.

**How to detect it:** Read the output as if seeing it for the first time, with no knowledge of the conversation that produced it. Does it feel like one unified piece? Or can you see the layers — different tones, different levels of detail, repeated concepts explained in slightly different ways?

**Signals:**
- Tone or formality shifts between sections
- Repeated information in slightly different forms (remnants of different iterations)
- A thesis or purpose statement that doesn't match what the body actually delivers
- Transitions that feel forced or jarring
- Formatting inconsistencies (headers, list styles, paragraph length) that suggest different writing sessions

**Severity:** High. This is the most common failure mode in iterative work and the hardest to self-detect because each individual change seemed reasonable.

### 2. Sycophantic Layering
**What it is:** The AI (or collaborator) agreed with every addition and never pushed back, even when new requests conflicted with existing content or undermined the core purpose.

**How to detect it:** Look for elements that seem to serve different masters. The output might simultaneously try to be "concise and punchy" and "comprehensive and detailed" because one instruction said the first and a later instruction said the second, and nobody resolved the tension.

**Signals:**
- Contradictory adjectives or descriptors applied to the same thing
- An output that tries to address every possible audience instead of its stated audience
- Sections that feel like they were inserted to satisfy a request rather than to improve the whole
- Hedging language that tries to have it both ways

**Severity:** High. Outputs with this problem often feel "fine" on the surface but fail to be genuinely useful to anyone.

### 3. Scope Creep Dilution
**What it is:** The output started focused but successive additions buried the core message under secondary material.

**How to detect it:** Identify the core purpose. Then measure what percentage of the output directly serves that purpose vs. serves tangential additions.

**Signals:**
- The most important point appears late in the document
- The executive summary or introduction promises a focused deliverable, but the body is sprawling
- More than 30% of the content could be removed without losing the core message
- The reader would struggle to answer "what's the main point?" after reading

**Severity:** Medium to High, depending on context. For a brief or pitch, it's critical. For a reference document, it may be acceptable.

## Logical Failure Modes

These are structural reasoning problems in the output itself. They appear in both collaborative and independently-created work.

### 4. Survivorship Logic
**What it is:** The argument only considers evidence or examples that support its conclusion. This operates on two levels: the *presentation* side (ignoring or dismissing counterarguments in the final output) and the *research* side (only seeking confirming evidence in the first place, or only testing the thesis against weak objections rather than the strongest available counterarguments).

**How to detect it:** For each major claim, ask: "What would the most informed skeptic say?" If the output doesn't acknowledge or engage with the strongest counterarguments — not straw-man versions, but the real ones — survivorship logic is likely present.

**Signals:**
- "All evidence shows..." or "Every study confirms..." (real evidence is rarely unanimous)
- Cherry-picked examples that happen to support the thesis
- Counterarguments acknowledged but only the weak versions, while stronger objections go unmentioned
- Absence of qualifiers or conditions under which the claims might not hold

**Severity:** High for arguments, strategies, and decision documents. Lower for marketing or persuasive content where some selectivity is expected — but even there, credibility depends on not being obviously one-sided.

### 5. False Precision
**What it is:** The output presents specific numbers, timelines, percentages, or claims with more confidence than the underlying reasoning justifies.

**How to detect it:** For any specific claim, trace it back to its source. Is the specificity grounded in actual data or analysis? Or does it just sound precise?

**Signals:**
- Percentages without sources ("increases efficiency by 40%")
- Timelines without basis ("implementation takes 6-8 weeks")
- Specificity that serves the narrative rather than reflecting reality
- Projections presented as facts

**Severity:** Medium to High. False precision erodes trust when caught and leads to bad decisions when not caught.

### 6. Structural Incoherence
**What it is:** Different parts of the output operate under different assumptions, frameworks, or definitions. The parts don't contradict each other overtly — they simply exist in parallel universes.

**How to detect it:** Extract the key assumptions from each major section. Do they align? Does Section A assume the reader is a beginner while Section C assumes expert knowledge? Does the strategy section assume aggressive growth while the risk section assumes conservative positioning?

**Signals:**
- Sections that could be rearranged in any order without the reader noticing (indicating no logical flow)
- Undefined terms used differently in different places
- Conclusions that don't follow from the analysis that preceded them
- Recommendations that aren't supported by the findings section

**Severity:** High. This is often the hardest to fix because it may require rethinking the entire structure, not just editing sentences.

### 7. Anchoring Bias
**What it is:** An early assumption or framing decision shaped everything that followed, and that anchor may have been wrong or insufficient.

In collaborative work, this often happens when the first draft sets a frame that all subsequent edits operate within — nobody steps back to question whether the frame itself was right. In solo work, it happens when the author's initial instinct or hypothesis becomes the lens through which everything else is interpreted.

**How to detect it:** Identify the first major claim or framing choice. Then ask: if that specific framing had been different, would the entire output look different? If yes, how confident are we in that original anchor?

**Signals:**
- The entire output depends on a definition established in the first paragraph
- Alternative framings are never considered
- The output solves a specific version of the problem without questioning whether that's the right version to solve

**Severity:** Variable. Sometimes the anchor is sound and this is fine. But when the anchor is questionable, everything built on top of it is suspect.

### 8. Untested Assumptions
**What it is:** The output builds on premises that feel obvious or uncontroversial but haven't been examined. Unlike Anchoring Bias (where one dominant frame shapes everything), this is about multiple small assumptions scattered throughout that each seem fine individually but collectively represent a lot of unverified load-bearing structure.

This is especially common in solo-authored work — strategies, proposals, plans — where there's no interlocutor to ask "wait, why do we think that's true?" It also appears in AI-generated output where the model takes the user's framing at face value and builds confidently on top of it.

**How to detect it:** Read through the output and flag every claim that's presented as a given rather than argued for. Then ask: which of these are genuinely established facts, and which are beliefs or assumptions that could be wrong?

**Signals:**
- "Obviously..." or "As we all know..." preceding claims that aren't actually obvious
- Business or market assumptions stated without evidence (e.g., "users want X" without research)
- Causal claims presented as background rather than as arguments requiring support
- Plans that depend on conditions the author assumes but hasn't verified
- Phrases like "of course," "naturally," or "it goes without saying" — these are often flags that something worth examining is being skipped

**Severity:** Medium to High. Individual untested assumptions may be minor. But when multiple load-bearing assumptions are unverified, the output is built on a foundation that might not be there.

## Quality Erosion Patterns

These aren't logical errors per se, but they degrade the practical value of the output. They appear across all types of work.

### 9. Abstraction Without Grounding
**What it is:** The output stays at a high level of abstraction and never provides concrete examples, specifics, or actionable detail.

**How to detect it:** After reading, ask: "Could I actually do something with this?" If the output tells you *what* to think but not *how* to act, it may be too abstract.

**Signals:**
- Heavy use of "should" and "consider" without specifying what or how
- Frameworks without examples of how to apply them
- Strategies without tactics
- Recommendations without implementation steps

**Severity:** Medium. Some outputs are intentionally strategic/high-level, which is fine. But if the reader needs actionable guidance and gets only abstractions, it fails its purpose.

### 10. Defensive Hedging
**What it is:** The output qualifies every claim so heavily that it commits to nothing. Often a response to fear of being wrong.

**How to detect it:** Count the hedges per claim. One qualifier is normal. Three or more per sentence suggest defensive hedging.

**Signals:**
- "It could potentially be somewhat beneficial in certain circumstances..."
- Every recommendation comes with so many caveats that it's unclear what's actually being recommended
- The conclusion section doesn't actually conclude anything

**Severity:** Medium. Some hedging is appropriate (especially for uncertain topics). But excessive hedging makes the output useless as a decision-making tool.

### 11. Performative Depth
**What it is:** The output has the *structure* of a thorough analysis (headers, sub-sections, numbered lists, frameworks) but the actual content within that structure is thin.

This includes a specific variant worth watching for: using complex-sounding or specialized language to mask the absence of substantive reasoning. The sentence sounds authoritative but says little when decoded. To test for this, mentally replace jargon with plain language — does the sentence still say something meaningful, or does it collapse into a tautology or vague generality?

**How to detect it:** Look at the substance-to-structure ratio. Is there more scaffolding than content? Do sections that promise depth deliver only a sentence or two?

**Signals:**
- Elaborate section headers with minimal content beneath them
- More formatting than substance
- Looks impressive at a glance but doesn't teach you anything you didn't already know
- Framework references that aren't actually applied to the specific situation
- Sentences that are hard to paraphrase in simpler terms — not because the idea is complex, but because the idea is thin
- Buzzword density above what the audience requires

**Severity:** Medium. This is especially common in AI-generated content and is one of the primary things this review skill exists to catch.

## Using This Taxonomy

You don't need to check every single failure mode for every review. Use judgment based on what you're reviewing:

- For **outputs from iterative conversations**, prioritize Convergence Drift (1), Sycophantic Layering (2), and Scope Creep Dilution (3) — these are the conversation-specific risks — then check for Structural Incoherence (6) and Performative Depth (11)
- For **arguments and strategies**, prioritize Survivorship Logic (4), Anchoring Bias (7), Untested Assumptions (8), and False Precision (5)
- For **documents and content**, prioritize Convergence Drift (1), Structural Incoherence (6), Abstraction Without Grounding (9), and Performative Depth (11)
- For **plans and processes**, prioritize Untested Assumptions (8), Anchoring Bias (7), Abstraction Without Grounding (9), and False Precision (5)
- For **independently-authored solo work**, prioritize Untested Assumptions (8), Survivorship Logic (4), Anchoring Bias (7), and Performative Depth (11) — these are the failure modes that thrive without a second pair of eyes

The goal is efficient, targeted analysis — not exhaustive checkbox completion.
