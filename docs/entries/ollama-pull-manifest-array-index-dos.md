# Ollama server DoS via malformed manifest array index in /api/pull

`T2 [==-]` **Tier 2 - Demonstrated**

| Field | Value |
| --- | --- |
| Id | `ollama-pull-manifest-array-index-dos` |
| Tier | `T2 [==-]` **Tier 2 - Demonstrated** |
| Attack class | Denial of service |
| Target | Ollama server version 0.5.11 (/api/pull endpoint) |
| Disclosure date | 2025-05-16 |
| Last verified | 2026-12-09 |
| CVE | CVE-2025-1975 |

## Summary

CVE-2025-1975 documents an improper array-index validation flaw in Ollama server version 0.5.11 when pulling models through the /api/pull endpoint. By customizing manifest contents and spoofing a model registry service during download, a remote user can trigger an out-of-bounds array index access that crashes the Ollama server process.

## Impact

A malicious user can crash the Ollama server and deny inference service to legitimate clients without obtaining code execution, credentials, or stored data. Class choice: DENIAL_OF_SERVICE because the CVE record describes server unavailability as the sole outcome with no attacker capability gained beyond crashing the process.

## Mitigation

Restrict /api/pull requests to trusted model registries, prevent untrusted users from supplying arbitrary registry URLs, and upgrade Ollama past version 0.5.11.

## Sources

- **PRIMARY** - [CVE-2025-1975 record: Improper Validation of Array Index in ollama/ollama](https://cveawg.mitre.org/api/cve/CVE-2025-1975)

Generated from `data/entries/ollama-pull-manifest-array-index-dos.yml` by `scripts/build.py`. Never hand-edit this page: change the entry file and rebuild.

Back to the [catalogue](../../README.md#full-catalogue), to [what the tiers mean](../TIERS.md), or to the [entry file](../../data/entries/ollama-pull-manifest-array-index-dos.yml).
