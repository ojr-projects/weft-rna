# Master Roadmap & Kill-Gate Registry — `WEFT-RNA`

> **STATUS (2026-12-02): `PARKED — FOLDED INTO weft-audit`.** See [`PARKED.md`](PARKED.md) for why this standalone track was parked and where its highest-value auditing benchmarks now live.

> **State at 2026-12-01 (Read This First After Restart or Compaction):**
> - **Phase:** Initial repository scaffold complete (`CP0` not yet started).
> - **AUDIT_DEBT:** `GREEN` (see `AUDIT_STATE.md`).
> - **Frozen Foundation Binary:** `/home/oliver/code/WEFT/rust/target/release/weft` (`v1.0.0`, read-only).
> - **Shared Reference Cache:** `/home/oliver/data/weft_shared/` & `/home/oliver/code/WEFT/data/` (check before downloading anything!).
> - **Standing Rule:** Zero CRISPR real-data analyses. Local ceiling `<= 12T / 1h` (escalate larger jobs to AWS EC2 spot).

---

### Post-Chimera `CP0` / `CP1` Restructure (2026-12-01 — MAJOR HIERARCHY INVERSION)
- **Promote High-$N$ Powerhouses to Primary `CP1` Pillars:** To eliminate Chimera's small-$N$ (`N ~ 300–1,000`) 9-df power trap, invert the `CP1` priority order:
  1. **Primary `CP1` Powerhouses (High-$N$, Zero-Repeat / Matched Controls):** `GLORI vs eTAM-seq v1` (`N = 50k–170k` `DRACH`), `Dorado RNA004 native vs IVT/GLORI` (`N = 50k–500k`), **Ishigami/Kinney 2024 risdiplam vs branaplam MPSA** (`N = 32,768` synthetic variants), and `Ribonanza DMS/2A3` (`RNAfold` residual check).
  2. **Small-$N$ Fixed-Register Hairpin Oracles (TRUB1 `Ψ`, NSUN6 `m5C`, Drosha pri-miRNA; `N_dev ~ 150–600`):** Do **NOT** run an unpooled 9-df 2,016-pair scan! Test these strictly in Stage 1 via **1-df signed `WC+GU` + `GU-vs-AC` strandedness + on-vs-off anti-diagonal pooling** inside the Python prototype, with exact `CP0` `MDE_80%` verified upfront!
- **Anti-Saturation & Baseline Rules:** Enforce strict region × CDS-frame × GC × EJC matching + `mmseqs2` 80%-identity deduplication + 1-line distinct-3-mer & `RNAfold p_unpaired` baselines in `CP0`/`CP1`, and never rescue a null assay/drug `dd` with vs-transcriptome hits.

---

## Stage 1 — Zero-Rust Fast-Kill Funnel (`CP0` → `CP1`)

### Checkpoint `CP0` — Design, 3-Way Locked Splits & Real-Genome Null-Oracle Lock
- [ ] Populate & SHA256-hash `splits/SPLIT_PROTOCOL.md` (`DEV` / `VAL_DEV` / `VAULT_FINAL`) **before inspecting any positive discovery data**.
- [ ] Verify shared local references (`/home/oliver/data/weft_shared/`) and stage minimal Stage-1 datasets (`<= 15 GB` local scratch; escalate larger downloads to AWS).
- [ ] Build & run the **real-genome exchangeable null panel + oracle-fail tests**:
  - Real-transcriptome homology-deduplicated exchangeable nulls across `{5'UTR, CDS_f0/1/2, 3'UTR, intron} × GC × EJC_dist` for `DRACH`, `U`, `C`, `A`, `GT` at `N ∈ {100, 300, 1000, 5000}` (`FWER <= 0.05`; unstratified CDS MUST fail!) + trivial `RNAfold p_unpaired + 5-mer PWM` comparator baseline.
- [ ] Benchmark trivial baseline + comparator positive control (`docs/DEV_INSIGHTS.md` §3.5).
- [ ] **HALT (`AUDIT_DEBT = RED`):** Commit named `CP0` snapshot, write `docs/audit/HANDOFF_CP0.md`, and wait for Claude Fable audit + O.J.R. triage before touching real positive data.

### Checkpoint `CP1` — 48-Hour Real-Data Kill-Gate Smoke Panel (`DEV` Split Only)
- [ ] Execute Stage-1 smoke tests using **Frozen `WEFT v1.0.0` binary (`L <= 64`) + tiny Python `L=128` signed `WC+GU` / `GU-vs-AC` prototype (ZERO Rust forks in Stage 1)**:
1. **K2 Positive Oracles:** Recover `WC+GU` stems (`FWER < 0.01`) + `GU-vs-AC` RNA-strandedness on TRUB1 `Ψ`, NSUN6 `m5C`, and Kim 2021 Drosha pri-miRNA (`L=128`).
2. **K3 Anti-Triviality Gate (Value Beyond `RNAfold` + 5-mer):** Must deliver real hits on eTAM-seq v1 vs GLORI `dd`, Dorado RNA004 vs IVT/GLORI `dd`, OR Ishigami/Kinney 2024 risdiplam vs branaplam MPSA `dd`.
3. **K4 Variable-Register Guard:** Report `NONREP` ADAR and GLORI `m6A` exclusion honestly—never pool *Alu* repeats!
- [ ] Evaluate every pre-registered Hard Kill Criterion in `docs/BLUEPRINT.md` honestly (zero moving goalposts!).
- [ ] **HALT (`AUDIT_DEBT = RED`):** Commit named `CP1` snapshot, write `docs/audit/HANDOFF_CP1.md`, and obtain Go / Pivot / Kill sign-off from O.J.R. + Claude Fable.
  - *If KILLED:* Write 1-page `KILL_REPORT.md` and archive cleanly.
  - *If GO:* Unlock Stage 2 below.

---

## Stage 2 — Specialized Engine & Full Discovery (`CP2` → `CP3`, Survivors Only)

### Checkpoint `CP2` — Core Engine Build & Sibling-Mode Parity
- [ ] Implement/pin Stage-2 engine: **Shared `~/code/weft-core` crate (`L <= 256`) + signed `WC / WC+GU / GU-vs-AC / Non-WC` 9-df projections, permutation-calibrated anti-diagonal `--stem-scan`, mandatory `mmseqs2` 80%-identity paralogy clustering**.
- [ ] Verify `< 1e-8` numerical parity against Python reference, sibling-mode consistency across all test modes, and E6 multi-screen real-genome BH calibration.
- [ ] **HALT (`AUDIT_DEBT = RED`):** Write `docs/audit/HANDOFF_CP2.md` before launching full discovery sweeps.

### Checkpoint `CP3` — Full `DEV` + `VAL_DEV` Discovery, Comparators & Power Certificates
- [ ] Run full discovery & comparator benchmarks on `DEV` + `VAL_DEV` (escalating `> 12T × 1h` / `> 10 GB` VRAM / `> 15 GB` data jobs to AWS spot).
- [ ] Generate Fisher power / `MDE_80%` certificates and confounder ablations; verify zero hard-coded branches and purge all stale claims from `ROADMAP.md`.
- [ ] **HALT (`AUDIT_DEBT = RED`):** Write `docs/audit/HANDOFF_CP3.md`. **DO NOT unseal `VAULT_FINAL` until `CP3` clears!**

---

## Stage 3 — `VAULT_FINAL` Confirmation & Release Trio (`CP4` → Master Hub)

### Checkpoint `CP4` — Single-Shot `VAULT_FINAL` Confirmation + Sense & Equation Audit
- [ ] Freeze binary/parameters, tag pre-release, and run **once** on untouched `VAULT_FINAL`.
- [ ] Draft the **3-Artifact Release Trio**:
  - [ ] Technical Report (`paper/weft_rna_technical_report.pdf` + `manuscript.tex` / `manuscript.md` / `tables.md`)
  - [ ] Development & Process Report (`paper/weft_rna_process_report.pdf` + `process_report.tex`)
  - [ ] Interactive GitHub Pages Showcase Site (`explainer/index.html` + `.github/workflows/pages.yml`, verifying every Methods equation against code)
- [ ] **HALT (`AUDIT_DEBT = RED`):** Final Sense Audit, figure-to-artifact numerical check, and equation-to-code audit via `docs/audit/HANDOFF_CP4.md`.
- [ ] Tag `v1.0.0`, deploy GitHub Pages, and register link in the master `WEFT` Hub!

---

## Changelog
- **2026-12-01:** Initialized repository from `WEFT/adventures/META_PLAN.md` & `docs/BLUEPRINT.md` (`CP0` ready).
- **2026-12-01 (Post-Chimera Update):** Added 6 universal `META_PLAN.md` §3.7 safeguards (`CP0` `N`/`MDE_80%`, mappability/repeat/3-mer baselines, anti-saturation geometric gate, live download check, first-line vault guard) + track-specific `CP0`/`CP1` restructures.
