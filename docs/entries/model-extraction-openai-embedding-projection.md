# Embedding projection layer extraction from black-box production LLMs

`T2 [==-]` **Tier 2 - Demonstrated**

| Field | Value |
| --- | --- |
| Id | `model-extraction-openai-embedding-projection` |
| Tier | `T2 [==-]` **Tier 2 - Demonstrated** |
| Attack class | Model theft and extraction |
| Target | OpenAI Ada, Babbage, and gpt-3.5-turbo production APIs |
| Disclosure date | 2024-03-11 |
| Last verified | 2026-12-09 |

## Summary

Researchers demonstrated a black-box model-stealing attack against commercial LLM APIs that recovers the hidden dimension size and full embedding projection layer (up to symmetries) using standard logit and embedding queries. For under 20 USD in API fees, the method extracted the entire projection matrices of OpenAI Ada and Babbage, confirming hidden dimensions of 1024 and 2048, and recovered the hidden dimension of gpt-3.5-turbo.

## Impact

An attacker with ordinary API access can reconstruct proprietary architectural parameters and exact weight matrices of the final projection layer at low query cost, estimating full matrix recovery for gpt-3.5-turbo under 2,000 USD. Class choice: MODEL_THEFT_EXTRACTION because confidential model architecture and weight parameters were extracted out of the owner's control.

## Mitigation

Restrict, quantize, or add controlled noise to raw logit outputs returned by inference APIs, and monitor query patterns for systematic linear-algebraic probing of output distributions.

## Sources

- **PRIMARY** - [Stealing Part of a Production Language Model](https://arxiv.org/abs/2403.06634)

Generated from `data/entries/model-extraction-openai-embedding-projection.yml` by `scripts/build.py`. Never hand-edit this page: change the entry file and rebuild.

Back to the [catalogue](../../README.md#full-catalogue), to [what the tiers mean](../TIERS.md), or to the [entry file](../../data/entries/model-extraction-openai-embedding-projection.yml).
