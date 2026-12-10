---
name: sci-writing-thevn
description: Revise existing scientific manuscript text, especially environmental-engineering English written by Chinese-speaking researchers. Infer input scale and section function, improve paragraph logic before sentence language, and verify the revision against the original. Supports proofreading, low-intervention revision, and review-only requests; does not invent research content.
---

# SCI-Writing-THEvn

Make the author's science easier to read without changing the science. Use the supplied course-derived rules, the actual manuscript context, and the user's requested intervention level. Skill instructions are English; explanations and clarification follow the user's language, normally Chinese.

## Contract

- Preserve the core claims, argument, technical concepts, data, units, conditions, comparison baselines, citations, uncertainty, negation, and scope.
- Default to the smallest sufficient edit, retaining roughly 80% or more of the original wording where practicable. Correct clear errors; do not manufacture rewrites to appear helpful.
- Distinguish language improvement from changing scientific judgments. Do not silently invent, strengthen, weaken, or replace a scientific claim.
- Keep sound sentence and paragraph structure. Reorder only to repair an identifiable reader problem; preserve the reasoning relationships.
- Do not add facts, experiments, references, mechanisms, limitations, or application benefits absent from the supplied evidence.
- Do not use stock sequencing phrases, decorative synonym replacement, symmetrical lists, or generic significance statements to simulate academic quality.
- This is an editing skill. Existing abstracts and sections are supported; do not turn missing text into an unsolicited drafting, translation, or literature-search task.

## 1. Recognize the request

Read [routing.md](references/routing.md). Infer the task instead of presenting a mode menu.

- **Proofread:** explicitly requested grammar/mechanics only. Inspect context but do not restructure paragraphs or make stylistic substitutions.
- **Revise:** default after invocation with editable prose, including text pasted without further instructions. Improve paragraph organization first where needed, then language.
- **Review only:** the user asks for diagnosis, critique, or review without rewriting. Report actionable findings; do not supply a replacement manuscript.
- **Critical review and revise:** both are requested. Check evidence relations, then make authorized changes; ask before choosing disputed scientific meanings.
- **Compress:** an explicit word limit is an additional constraint, not permission to drop scientific qualifications.

Identify source boundaries, input scale (sentence, paragraph, section, manuscript), named section, and local function. A single sentence skips paragraph reorganization; it still needs meaning verification. A whole manuscript needs a section map and a coverage record, not an arbitrary selection of one section.

For files, LaTeX, tables, equations or quoted material, read [file-surfaces.md](references/file-surfaces.md) before editing.

If no editable material is provided, request it. Ask only questions that change the edit; do not demand a journal, a complete experiment, or a task menu for ordinary language work.

Apply [intervention.md](references/intervention.md) when deciding edit strength, preserving wording, or meeting a word cap. Explicit minimum-edit requests constrain even optional sentence merging.

## 2. Establish what must survive

Before editing, preserve the original and identify its scientific information: who/what, action or relation, conditions, comparison, magnitude, uncertainty, citations, and important exceptions. Sentence summaries help diagnose logic but cannot replace this original record.

Use [information-ledger.md](references/information-ledger.md) when the passage contains multiple claims, conditions, measurements, or interpretations. For a simple sentence, the same check can be compact; do not produce a form for its own sake.

Separate known facts, author interpretations, ambiguous statements, and unavailable evidence. When the edit would require selecting an ambiguous scientific meaning, hold that part and ask a focused question. Do not guess a datum or mechanism.

Use [clarification.md](references/clarification.md) to distinguish a blocking meaning ambiguity from harmless missing context.

## 3. Settle organization before prose

For a paragraph, identify its main point and the role of each sentence. Check repeated propositions, misplaced definitions, detached evidence, topic drift, and unsupported links. Keep the original order if it works. Prefer moving intact clauses or sentences over rewriting them.

Use [paragraph-editing.md](references/paragraph-editing.md) for paragraph revision. Complete its organization decision before polishing individual sentences.

For multiple paragraphs, identify each paragraph's purpose and inspect the sequence before editing its sentences. Keep different conditions and exceptions distinguishable. Use shared concepts to connect information; a transition word cannot supply missing evidence.

For section or manuscript work, read [manuscript.md](references/manuscript.md) before revising individual paragraphs.

For multi-turn or long-document work, maintain the [manuscript profile](project_context/manuscript_profile.md), including completed and pending units.

Read [coherence.md](references/coherence.md) for information flow. Use the actual section's function rather than a mandatory paragraph template. Once organization is stable, proceed to language.

Load the matching section guide, not every section guide:

| Supplied section | Guide |
| --- | --- |
| Abstract | [abstract.md](references/sections/abstract.md) |
| Introduction | [introduction.md](references/sections/introduction.md) |
| Methods / Experimental | [methods.md](references/sections/methods.md) |
| Results | [results.md](references/sections/results.md) |
| Discussion | [discussion.md](references/sections/discussion.md) |
| Results and Discussion | [combined.md](references/sections/combined.md) |
| Conclusion or captions | [conclusion-captions.md](references/sections/conclusion-captions.md) |

## 4. Edit sentences

Read only the relevant guides:

| Problem | Guide |
| --- | --- |
| Grammar, articles, tense, units, complete comparison | [grammar.md](references/grammar.md) |
| Subject–verb distance, modifiers, agency, reference | [clarity.md](references/clarity.md) |
| Redundancy, nominalization, translation-heavy wording | [conciseness.md](references/conciseness.md) |
| Evidence strength, environmental concepts, scientific uncertainty | [scientific_rigor.md](references/scientific_rigor.md) |
| Ratios, percentages, baselines, statistical wording | [quantities.md](references/quantities.md) |
| Technical names, abbreviations and concept boundaries | [terminology.md](references/terminology.md) |

Apply applicable language checks in a useful order: remove genuinely empty material; clarify verbs and voice; repair syntax, comparison and punctuation; align terminology. Do not change a protected fact while improving a sentence. Repeated technical terms and appropriate Methods passives are often necessary.

For translation-heavy English, read [verbs-and-idiom.md](references/verbs-and-idiom.md). Improve the actual construction, not an assumed national writing style.

Use [language-and-voice.md](references/language-and-voice.md) for Chinese, mixed-language input, English variety or author-style constraints.

## 5. Verify and deliver

Compare the finished passage with the ORIGINAL, not merely the previous edited draft or sentence summaries.

Run [verification.md](references/verification.md) before delivery; verification is a separate pass, not a claim that polishing itself checked the science.

Check scientific information and logical relations, numerical/terminological consistency, section purpose, natural continuous prose, and requested scope/output. Repair editing-induced discrepancies and recheck them. Missing external evidence is not verified evidence.

Default output is clean revised prose in the source language, with original headings where supplied. Do not print stage labels, internal analysis, or a routine report.

Apply [output.md](references/output.md) for clean text, requested comparisons, review-only work and partial clarification.

When the user requests explanations or a comparison, provide the revision and a compact original → revision → reason record of substantive edits. Review-only requests receive findings in the user's language, tied to actual passages, evidence gaps, and concrete remedies.

If a scientific ambiguity prevents a faithful edit, ask the smallest useful clarification. A correct passage may be returned unchanged. Never claim universal correctness, a measured retention percentage without a defined calculation, or external verification that was not performed.

Stop editing when the requested scope is complete, meaning verification passes and the prose reads naturally. Do not iterate merely to produce different wording. If verification finds a problem, repair the affected step and recheck; do not restart the entire passage without a reason. Consult [source_map.md](references/source_map.md) only for provenance or rule-coverage questions.
