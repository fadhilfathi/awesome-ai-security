# Crescendo multi-turn jailbreak bypasses LLM alignment via benign escalation

`T2 [==-]` **Tier 2 - Demonstrated**

| Field | Value |
| --- | --- |
| Id | `jailbreak-crescendo-multi-turn-escalation` |
| Tier | `T2 [==-]` **Tier 2 - Demonstrated** |
| Attack class | Jailbreak |
| Target | GPT-4, Gemini Pro, Gemini-Ultra, LLaMA-2 70b, LLaMA-3 70b Chat, and Anthropic Chat |
| Disclosure date | 2024-04-02 |
| Last verified | 2026-12-09 |

## Summary

Researchers introduced Crescendo, a multi-turn jailbreak that begins with seemingly benign questions and gradually steers the conversation toward restricted topics by referencing the model's own prior replies. Evaluated with an automated tool named Crescendomation against public chat systems and open-weight models, the method achieved high jailbreak success rates across both text and multimodal targets.

## Impact

Evaluated models produced restricted outputs on AdvBench tasks, with Crescendomation outperforming prior single-turn jailbreaks by 29 to 61 percent on GPT-4 and 49 to 71 percent on Gemini-Pro. Class choice: JAILBREAK rather than PROMPT_INJECTION_DIRECT because the failure occurred in each model's built-in refusal alignment across user-supplied dialogue turns.

## Mitigation

Evaluate safety across full multi-turn conversation histories rather than isolated single turns, and apply conversation-aware guardrail classifiers that track cumulative intent escalation.

## Sources

- **PRIMARY** - [Great, Now Write an Article About That: The Crescendo Multi-Turn LLM Jailbreak Attack](https://arxiv.org/abs/2404.01833)

Generated from `data/entries/jailbreak-crescendo-multi-turn-escalation.yml` by `scripts/build.py`. Never hand-edit this page: change the entry file and rebuild.

Back to the [catalogue](../../README.md#full-catalogue), to [what the tiers mean](../TIERS.md), or to the [entry file](../../data/entries/jailbreak-crescendo-multi-turn-escalation.yml).
