# SCI-Writing-THEvn

An English-instruction skill for revising scientific manuscripts, especially environmental-engineering English written by Chinese-speaking researchers. It also preserves source-language Chinese when editing is requested without translation.

The workflow is: recognize task and text scale → identify section and local function → preserve scientific information → repair paragraph organization → edit sentences → verify against the original → deliver the requested format.

Default editing is restrained: preserve the author's scientific meaning, argument and terminology, and roughly 80% or more wording where practicable. Explicit minimum-edit requests retain already clear sentences. Scientific information outranks cosmetic brevity.

## Use

Invoke `$sci-writing-thevn` and supply the passage or manuscript with a normal-language request. Task menus and a compulsory journal form are not required. Specify grammar-only, review-only, comparison, compression or stronger restructuring when desired. Clean revised prose is the default; explanations follow the user's language when requested.

## Package

[SKILL.md](SKILL.md) is the entrypoint. Detailed guides under `references/` are loaded by need. [Source mapping](references/source_map.md) explains the local course foundation. [Manuscript context](project_context/manuscript_profile.md) governs continuity. Legacy mode templates point to the current workflow. The existing manual-invocation policy is retained in `agents/openai.yaml`.

To install, copy this entire folder into your configured Codex skills directory. This workspace copy has not automatically changed a global installation. The package has no mandatory Python or network dependency; format-specific file operations still require suitable tools in the host environment.

## Verification limits

Fidelity to supplied text, consistency among supplied records and external scientific validation are separate checks. Missing data are not invented. The skill does not guarantee publication, native authorship, an AI-detector result or correctness for every possible input. Development reports and actual test outputs are maintained outside the installable package.
