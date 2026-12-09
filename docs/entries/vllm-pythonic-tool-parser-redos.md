# vLLM server ReDoS via catastrophic backtracking in pythonic tool parser

`T2 [==-]` **Tier 2 - Demonstrated**

| Field | Value |
| --- | --- |
| Id | `vllm-pythonic-tool-parser-redos` |
| Tier | `T2 [==-]` **Tier 2 - Demonstrated** |
| Attack class | Denial of service |
| Target | vLLM inference engine versions 0.6.4 up to 0.9.0 (fixed in 0.9.0) |
| Disclosure date | 2025-05-28 |
| Last verified | 2026-12-09 |
| CVE | CVE-2025-48887 |

## Summary

vLLM contained a regular expression denial-of-service vulnerability in vllm/entrypoints/openai/tool_parsers/pythonic_tool_parser.py across versions 0.6.4 through 0.8.x. A nested regular expression with multiple quantifiers and optional groups triggered exponential backtracking when matching crafted tool-call strings, freezing the server process. Version 0.9.0 patched the regex via pull request 18454.

## Impact

The advisory rates the flaw Moderate (CVSS 6.5) and includes a proof of concept showing matching time scaling exponentially to 319 seconds on a 102-character input, exhausting CPU and preventing GPU KV cache release. Class choice: DENIAL_OF_SERVICE because the attacker gains only service unavailability and resource exhaustion, with no data, credentials, or execution capability obtained.

## Mitigation

Upgrade vLLM to version 0.9.0 or later, which replaces the exponential-time pattern with a quadratic-complexity fix, and restrict untrusted access to tool-parsing endpoints.

## Sources

- **PRIMARY** - [Regular Expression Denial of Service (ReDoS, Exponential Complexity) Vulnerability in pythonic_tool_parser.py (GHSA-w6q7-j642-7c25)](https://github.com/vllm-project/vllm/security/advisories/GHSA-w6q7-j642-7c25)
- **PRIMARY** - [CVE-2025-48887 record: vLLM ReDoS in pythonic_tool_parser.py](https://cveawg.mitre.org/api/cve/CVE-2025-48887)

Generated from `data/entries/vllm-pythonic-tool-parser-redos.yml` by `scripts/build.py`. Never hand-edit this page: change the entry file and rebuild.

Back to the [catalogue](../../README.md#full-catalogue), to [what the tiers mean](../TIERS.md), or to the [entry file](../../data/entries/vllm-pythonic-tool-parser-redos.yml).
