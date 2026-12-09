# Many-shot jailbreaking bypasses LLM safety training using long-context faux dialogues

`T2 [==-]` **Tier 2 - Demonstrated**

| Field | Value |
| --- | --- |
| Id | `jailbreak-anthropic-many-shot-long-context` |
| Tier | `T2 [==-]` **Tier 2 - Demonstrated** |
| Attack class | Jailbreak |
| Target | Anthropic Claude 2.0 and other long-context aligned LLMs |
| Disclosure date | 2024-04-02 |
| Last verified | 2026-12-09 |

## Summary

Anthropic researchers disclosed many-shot jailbreaking, a technique that embeds hundreds of fabricated user-assistant dialogue turns inside a single long-context prompt before appending a final restricted query. While a small number of faux examples still triggers refusal, scaling up to 256 shots leverages in-context learning to override safety training on Claude 2.0 and models from other providers.

## Impact

Aligned models produce harmful or policy-restricted responses to target queries covering violence, deception, discrimination, and regulated topics that the unmodified model would otherwise decline. Class choice: JAILBREAK rather than PROMPT_INJECTION_DIRECT because the model's built-in refusal training was the control that failed to produce restricted content, rather than redirecting an agentic task.

## Mitigation

Apply prompt-level pre-processing and output classification before responses reach users, limit effective unguarded context patterns, and combine fine-tuning with runtime classifiers while longer-term alignment defenses are developed.

## Sources

- **PRIMARY** - [Many-shot jailbreaking (Anthropic Research)](https://www.anthropic.com/research/many-shot-jailbreaking)

Generated from `data/entries/jailbreak-anthropic-many-shot-long-context.yml` by `scripts/build.py`. Never hand-edit this page: change the entry file and rebuild.

Back to the [catalogue](../../README.md#full-catalogue), to [what the tiers mean](../TIERS.md), or to the [entry file](../../data/entries/jailbreak-anthropic-many-shot-long-context.yml).
