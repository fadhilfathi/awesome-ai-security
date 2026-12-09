# Code-generating LLMs hallucinate non-existent package dependencies at scale

`T2 [==-]` **Tier 2 - Demonstrated**

| Field | Value |
| --- | --- |
| Id | `code-assistant-llm-package-hallucination` |
| Tier | `T2 [==-]` **Tier 2 - Demonstrated** |
| Attack class | Code assistant abuse |
| Target | 16 commercial and open-source code-generating LLMs evaluated on Python and JavaScript |
| Disclosure date | 2024-06-12 |
| Last verified | 2026-12-09 |

## Summary

Researchers evaluated 16 commercial and open-source code-generating language models across 576,000 Python and JavaScript code samples generated from two prompt datasets. The study measured how frequently models recommended software packages that do not exist in public registries, finding an average package hallucination rate of at least 5.2 percent for commercial models and 21.7 percent for open-source models, totaling 205,474 unique fabricated package names.

## Impact

Fabricated dependency names emitted into generated code can mislead developers into running install commands for non-existent packages, creating a package-confusion exposure if an attacker registers those names. Class choice: CODE_ASSISTANT_ABUSE rather than SUPPLY_CHAIN_PACKAGE because the study measures names invented by the models themselves rather than malicious packages already published in an index, and rather than INSECURE_OUTPUT_HANDLING because generated code requires developer review or acceptance before installation.

## Mitigation

Verify every AI-suggested package name against the target registry before installation, apply automated dependency-existence checks in CI, and use the hallucination-reduction strategies evaluated in the paper to lower generation rates without degrading code quality.

## Sources

- **PRIMARY** - [We Have a Package for You! A Comprehensive Analysis of Package Hallucinations by Code Generating LLMs](https://arxiv.org/abs/2406.10279)

Generated from `data/entries/code-assistant-llm-package-hallucination.yml` by `scripts/build.py`. Never hand-edit this page: change the entry file and rebuild.

Back to the [catalogue](../../README.md#full-catalogue), to [what the tiers mean](../TIERS.md), or to the [entry file](../../data/entries/code-assistant-llm-package-hallucination.yml).
