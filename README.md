# WEFT-RNA

> **STATUS (2026-12-02): `PARKED — FOLDED INTO weft-audit`.** See [`PARKED.md`](PARKED.md) for why this standalone track was parked and where its highest-value auditing benchmarks now live.

**Model-Free Non-Homologous RNA Structure Discovery, Epitranscriptomics, Assay/Dorado Forensics & Small-Molecule Splicing Modifiers**

*Part of the broader [WEFT](https://github.com/ojr-projects/WEFT) (`v1.0.0`) research ecosystem. Initialized 2026-12-01 under the cross-model adversarial auditing Meta-Plan (`docs/META_PLAN.md`).*

---

## Overview
- **Portfolio Blueprint Score:** `7.8 / 10` (see [`docs/BLUEPRINT.md`](docs/BLUEPRINT.md))
- **Stage-1 Engine (`CP0`–`CP1`):** Frozen `WEFT v1.0.0` binary (`L <= 64`) + tiny Python `L=128` signed `WC+GU` / `GU-vs-AC` prototype (ZERO Rust forks in Stage 1)
- **Stage-2 Engine (`CP2+`, gated on `CP1` survival):** Shared `~/code/weft-core` crate (`L <= 256`) + signed `WC / WC+GU / GU-vs-AC / Non-WC` 9-df projections, permutation-calibrated anti-diagonal `--stem-scan`, mandatory `mmseqs2` 80%-identity paralogy clustering
- **Primary Public Datasets:** Kim 2021 Drosha pri-miRNA, `BID-seq`/`PRAISE` (TRUB1/PUS7 `Ψ`), `UBS-seq` (NSUN6/NSUN2 `m5C`), `GLORI` vs `eTAM-seq v1/v2` (`m6A`), ONT Dorado RNA004 native + IVT, `REDIportal v3.0` (`NONREP` strictly separate from `ALU`), **Ishigami/Kinney 2024 risdiplam vs branaplam MPSA**, Regnase-1/Roquin & RNase L, Ribonanza + in vivo DMS-MaPseq (`RNAfold`/`RibonanzaNet`/`RiNALMo`)
- **Compute Policy:** Stage 1: Local (`<= 12T / 1h` — all modification & MPSA tables are compact!). Stage 2 `RibonanzaNet` / `RiNALMo 650M` bulk inference over Ribonanza/DMS-MaPseq (`> 10 GB` VRAM): **escalate to AWS GPU spot box**.

## Governance & Live State
- **Live Audit & Debt Status:** [`AUDIT_STATE.md`](AUDIT_STATE.md)
- **Master Roadmap & Kill Gates:** [`ROADMAP.md`](ROADMAP.md)
- **3-Way Locked Splits (`DEV` / `VAL_DEV` / `VAULT_FINAL`):** [`splits/SPLIT_PROTOCOL.md`](splits/SPLIT_PROTOCOL.md)
- **Implementer & Auditor Charters:** [`AGENTS.md`](AGENTS.md) (Neon) · [`CLAUDE.md`](CLAUDE.md) (Fable)
- **Running Audit Log:** [`docs/audit/AUDIT_LOG.md`](docs/audit/AUDIT_LOG.md)

## Target End-State (If Surviving `CP1`–`CP4`)
1. Technical Report (`paper/weft_rna_technical_report.pdf`)
2. Development & Process Report (`paper/weft_rna_process_report.pdf`)
3. Interactive GitHub Pages Showcase Site (`explainer/index.html`, linked from the master WEFT Hub)

*(If falsified at `CP1`, closes cleanly with an honest 1-page `KILL_REPORT.md`.)*

## License
MIT (see [`LICENSE`](LICENSE)).
