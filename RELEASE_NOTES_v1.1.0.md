# v1.1.0

This release fills all four attack classes that had no entries in v1.0.0,
bringing the catalogue to full coverage across all 15 taxonomy classes. Every
new entry traces to a primary source that was fetched and read on 2026-12-09.

## What is in it

**70 entries**, spanning November 2022 to September 2026:

| Tier | Meaning | Entries |
| --- | --- | ---: |
| 1 | Confirmed in the wild | 8 |
| 2 | Demonstrated against a named product | 48 |
| 3 | Theoretical, described in research | 14 |

Across the catalogue, 44 entries carry a CVE identifier (48 distinct CVE
identifiers total), backed by 139 distinct primary-source URLs across all 15
attack classes.

## Newly populated attack classes

Eight entries were added (two per previously empty class):

- `CODE_ASSISTANT_ABUSE` (2 Tier 2 entries): large-scale package hallucination
  in code-generating models (`code-assistant-llm-package-hallucination`) and
  insecure code authored by developers using a Codex-based assistant
  (`code-assistant-codex-user-insecure-code`).
- `DENIAL_OF_SERVICE` (2 Tier 2 entries): exponential-backtracking ReDoS in
  vLLM's `pythonic_tool_parser.py` (`vllm-pythonic-tool-parser-redos`,
  CVE-2025-48887) and an Ollama `/api/pull` malformed manifest array-index crash
  (`ollama-pull-manifest-array-index-dos`, CVE-2025-1975).
- `JAILBREAK` (2 Tier 2 entries): long-context many-shot jailbreaking against
  Claude 2.0 and other aligned models
  (`jailbreak-anthropic-many-shot-long-context`) and the Crescendo multi-turn
  escalation attack (`jailbreak-crescendo-multi-turn-escalation`).
- `MODEL_THEFT_EXTRACTION` (1 Tier 1, 1 Tier 2): Anthropic's disclosure of
  industrial-scale illicit distillation campaigns against Claude
  (`model-extraction-claude-illicit-distillation`) and black-box embedding
  projection extraction against OpenAI production APIs
  (`model-extraction-openai-embedding-projection`).

## Using the data

`dist/entries.json` is the whole catalogue, machine-readable, with a stable
`_permalink` per entry. It is committed and regenerated from `data/entries/*.yml`
so it cannot drift from them.

Content is CC BY 4.0. The scripts are Apache-2.0.
