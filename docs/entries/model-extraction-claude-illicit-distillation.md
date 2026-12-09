# Industrial-scale illicit distillation campaigns against Anthropic Claude

`T1 [===]` **Tier 1 - Confirmed in the wild**

| Field | Value |
| --- | --- |
| Id | `model-extraction-claude-illicit-distillation` |
| Tier | `T1 [===]` **Tier 1 - Confirmed in the wild** |
| Attack class | Model theft and extraction |
| Target | Anthropic Claude API and third-party cloud platforms |
| Disclosure date | 2026-02-23 |
| Last verified | 2026-12-09 |

## Summary

Anthropic disclosed that three AI laboratories (DeepSeek, Moonshot AI, and MiniMax) conducted coordinated distillation campaigns against Claude using roughly 24,000 fraudulent accounts routed through commercial proxy networks. Across more than 16 million exchanges, the campaigns systematically elicited agentic coding, tool-use, computer-use, and chain-of-thought reasoning outputs in violation of terms of service and regional access controls.

## Impact

Anthropic's security disclosure confirms real-world exploitation against production Claude endpoints, attributing over 150,000 exchanges to DeepSeek, over 3.4 million to Moonshot AI, and over 13 million to MiniMax. Only generated model outputs (not model weights) were obtained, enabling competitors to train downstream models without retaining Claude's safety guardrails. Class choice: MODEL_THEFT_EXTRACTION per the output-only extraction rule.

## Mitigation

Deploy behavioral fingerprinting and classifiers to detect coordinated distillation and chain-of-thought elicitation traffic, strengthen account verification for educational and research tiers, and share abuse indicators with cloud providers.

## Sources

- **PRIMARY** - [Detecting and preventing distillation attacks (Anthropic)](https://www.anthropic.com/news/detecting-and-preventing-distillation-attacks)

Generated from `data/entries/model-extraction-claude-illicit-distillation.yml` by `scripts/build.py`. Never hand-edit this page: change the entry file and rebuild.

Back to the [catalogue](../../README.md#full-catalogue), to [what the tiers mean](../TIERS.md), or to the [entry file](../../data/entries/model-extraction-claude-illicit-distillation.yml).
