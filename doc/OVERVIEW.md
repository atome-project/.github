# Organization Overview

[Version française (`OVERVIEW-fr.md`)](../doc-fr/OVERVIEW-fr.md)

The **`atome-project`** organization splits the project into **seven repositories plus `.github`** (8 total) so that physics-agnostic foundations, nuclear solvers, nuclear data preparation, simulation results, research papers, formal verification tooling, and future Monte Carlo research stay clean, isolated, and easy to maintain.

---

## The Eight Repositories

| Repository | What Lives Here | Why It Is Separate |
| :--- | :--- | :--- |
| **[`.github`](https://github.com/atome-project/.github)** | Organization homepage, shared overview docs, logos, and reusable CI workflows. | Keeps project-wide documentation and automation in one place. |
| **[`atome-core`](https://github.com/atome-project/atome-core)** | Physics-agnostic verified numerical foundation (`atome-kernel`, `atome-mesh`, `atome-uq`, `atome-viz`, `216` Creusot proofs, `11` Kani harnesses). | Reusable across CFD, thermo-mechanics, plasma, and nuclear solvers with zero nuclear dependencies. |
| **[`atome-nuclear`](https://github.com/atome-project/atome-nuclear)** | 3-tier Rust and CUDA nuclear engine (`atome-nuclear-kernel`, solvers, `atome-sfr`, feature-gated `atome-sdk`, `atome-cli`, `atome-cuda`, `114` Creusot proofs, `28` Kani harnesses, `ATOME-SPEC-01/02`). | Separates nuclear-specific solvers and reactor families from reusable numerical foundations and plant layouts. |
| **[`atome-ndgen`](https://github.com/atome-project/atome-ndgen)** | The OxCaml nuclear data compiler and pipeline scripts. | Converts raw public nuclear data into checksummed HDF5 bundles on its own release cycle and opam switch (`5.4.0+ox`). |
| **[`atome-results`](https://github.com/atome-project/atome-results)** | One folder per reactor (`superphenix/`, `phenix/`, `astrid/`), hardware benchmarks, novice guide, and Typst monographs. | Keeps heavy result files, reactor layouts, and compiled reports out of the code repositories. |
| **[`atome-articles`](https://github.com/atome-project/atome-articles)** | Standalone arXiv/HAL paper sources (`atome_paper`, `atome_verification_paper`, `atome_mc_paper`) and figure SVGs. | Decouples publication freezes and submission packages from active engineering commits. |
| **[`atome-proof-layering`](https://github.com/atome-project/atome-proof-layering)** | `M11` layered verification workspace: `Rocq` Layer 1 (`Flocq`/`VCFloat2`/`LAProof`), `Faial` GPU DRF checks, and CUDA op-graph equivalence. | Uses its own `opam` switch so Rocq dependencies never conflict with `atome-ndgen`. |
| **[`atome-mc`](https://github.com/atome-project/atome-mc)** | Independent continuous-energy Monte Carlo research crate (Paper 3). | Kept strictly separate from the deterministic production chain. |

---

## How Everything Connects

Data flows in one clear direction across the production repositories:

```text
1. Raw nuclear data (public ENDF-6 files such as JEFF-3.3)
          │
          ▼
2. atome-ndgen (OxCaml)
   Prepares verified cross-section and uncertainty files (HDF5 bundle)
          │
          ▼
3. atome-core (Rust, physics-agnostic foundation)
   atome-kernel, atome-mesh, atome-uq, atome-viz
          │
          ▼
4. atome-nuclear (Rust + CUDA)
   atome-nuclear-kernel + solvers ─▶ Family crates (atome-sfr, ...) ─▶ atome-sdk
          │
          ▼
5. atome-results (One folder per reactor)
   Stores reactor inputs, compares results against OpenMC,
   and builds Typst PDF reports (papers freeze in atome-articles)
```

---

## Why This Structure?

- **Why a dedicated nuclear data compiler (`atome-ndgen`):** Raw nuclear data libraries (`JEFF-3.3`, `ENDF/B-VIII.1`, `JENDL-5`) cannot be read directly by solvers and are traditionally processed with legacy Fortran (`NJOY2016`). Isolating this step lets us replace `NJOY2016` step by step in type-safe OxCaml while sharing a single SHA-256-checked HDF5 contract with `atome-nuclear`.
- **Why split `atome-core` and `atome-nuclear`:** `atome-core` stays 100% physics-agnostic (reusable for future CFD, thermo-mechanics, and plasma solvers). Inside `atome-nuclear`, nuclear engine crates stay generic, `atome-sfr` (and future `atome-pwr`, `atome-htgr`, `atome-msr`) own family physics, and `atome-sdk` exposes them via opt-in Cargo features.
- **Why a separate results repository (`atome-results`):** One folder per reactor isolates plant geometries, CSV/SVG outputs, and Typst monographs from solver code. Large binaries (`> 10 MB` HDF5 bundles, OpenMC statepoints, and PDFs) belong on GitHub Releases so Git clones stay fast.
- **Why separate `atome-articles`, `atome-proof-layering`, and `atome-mc`:** Publication snapshots stay reproducible, Rocq/Faial tooling gets its own isolated opam switch, and Paper 3 Monte Carlo research never leaks into the deterministic solver.
- **Why keep OpenMC external in production:** `atome-results` uses OpenMC purely as an independent external reference (`C - E`) to cross-check our deterministic solvers.
