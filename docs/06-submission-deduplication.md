# Submission package deduplication

## Why names are misleading

Different agent histories often produce the same final package. In our archive, several filenames pointed to identical bytes:

| Identity | Aliases | SHA-256 prefix | Size |
| --- | --- | --- | ---: |
| `v18_exact_58568878` | `v23_bli`, downloaded Google submission | `AC676AA609FE2C93` | 3,412 B |
| `v20_exact_58022168` | baseline v20, caveman-020, final submission copy | `9DB5BC4D648621E8` | 3,311 B |
| `v24_patchsmith` | downloaded submission `58648829` | `DA0D6A28842E538C` | 8,626 B |

The `v18` / `v23` collision is especially important. They were treated as separate candidate histories, but they were the same competition ticket.

## Incorrect reconstruction

One early package named `v01_0p22_recipe` was believed to reproduce a historical high-scoring configuration. Hashing showed it was different:

- `v01` SHA-256 prefix: `E5247EDE02A730EF`
- historical v20 prefix: `9DB5BC4D648621E8`
- later draws from the reconstruction were not evidence about the original v20 package.

This is why a package must be identified by bytes, not by prompt similarity or a descriptive filename.

## Recommended manifest

For every candidate, record:

| Field | Example |
| --- | --- |
| Local name | `v23_bli` |
| SHA-256 | full 64-character hash |
| Size | exact bytes |
| Source | generation script or notebook reference |
| Public draws | all scores, including repeats |
| Local paired result | resolved / total |
| Backend errors | queue, runtime, or empty-byte failures |
| Status | active, fallback, rejected, duplicate |

## Deduplication rule

Before selecting final submissions:

1. Hash every candidate.
2. Group by full SHA-256.
3. Collapse aliases into one row.
4. Select independent hashes, not independent names.
5. Keep one canonical source note per hash.
6. Record which draws belong to which hash.

This prevents two failure modes:

- wasting a final slot on a duplicate;
- attributing a high score to the wrong prompt or agent history.

The original submission ZIPs are intentionally not distributed in this repository. The hashes remain for identification and audit.
