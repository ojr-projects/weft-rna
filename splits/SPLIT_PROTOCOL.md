# 3-Way Locked Split Protocol (`DEV` / `VAL_DEV` / `VAULT_FINAL`) — `WEFT-RNA`

> **Mandatory Rule (`docs/META_PLAN.md` §3.3):** All three splits MUST be defined, generated deterministically, and SHA256-hashed during **`CP0`** *before* inspecting any positive discovery data. **`VAULT_FINAL` MUST remain untouched until `CP3` is explicitly signed off.**

> **Post-Chimera Hierarchy & Power Lock (2026-12-01):** High-$N$ pillars (`GLORI vs eTAM-seq`, `Dorado vs IVT`, `Ishigami/Kinney MPSA`, `Ribonanza`) lead `CP1`. Small-$N$ TRUB1/NSUN6/Drosha oracles (`N_dev ~ 150–600`) must use 1-df signed `WC+GU` + `GU-vs-AC` + on-vs-off anti-diagonal pooling (never 9-df whole-matrix scans) with `CP0` `MDE_80%` reported upfront.

## Planned Split Architecture (Populate Exact Counts & Hashes at `CP0`)
- **`DEV`:** Even chromosomes (`mmseqs2` 80%-identity clustered!) + dev MPSA variants + dev Ribonanza subset.
- **`VAL_DEV`:** Secondary dev clusters / chromosomes for CP1–CP3 audit follow-ups.
- **`VAULT_FINAL` (SEALED UNTIL CP3 CLEARS):** Untouched odd chromosomes, held-out MPSA variants, and untouched enzymes (Regnase-1/Roquin, PUS7).

## Split Registry & SHA256 Checksums
*(Populate at `CP0` before flipping `AUDIT_DEBT = RED` for `HANDOFF_CP0.md`.)*

| Split | Role | Exact File / Manifest Path | $N$ Units | Seed / Rule | SHA256 | Seal Status |
|---|---|---|---:|---|---|---|
| `DEV` | Day 1–2 smoke & rapid iteration | *(TBD at CP0)* | — | — | `TBD` | `OPEN (CP0)` |
| `VAL_DEV` | Internal replication & CP1–CP3 audit follow-ups | *(TBD at CP0)* | — | — | `TBD` | `OPEN (CP1+)` |
| `VAULT_FINAL` | Single-shot untouched final confirmation | *(TBD at CP0)* | — | — | `TBD` | **`SEALED (UNLOCK ONLY POST-CP3)`** |

## Unseal Log (`VAULT_FINAL`)
- **Authorized Unseal Date:** *(Not yet unsealed)*
- **CP3 Cleared Commit:** *(Pending)*
- **Single-Shot Command & Output Artifact:** *(Pending)*
