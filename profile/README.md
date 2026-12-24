<p align="center">
  <img src="https://raw.githubusercontent.com/atome-project/.github/main/assets/logo_atome_readme.svg" alt="Atome project logo" width="420">
</p>

# Atome Project

**Atome** is an open-source nuclear reactor simulation suite built with Rust, CUDA, and OxCaml. Our goal is to replace slow, hard-to-maintain legacy Fortran tools with modern, verified software that runs fast on GPUs.

[Version française (`README-fr.md`)](https://github.com/atome-project/.github/blob/main/README-fr.md)

---

## Documentation

Read these short guides to understand how the organization works:

- [**Overview (`doc/OVERVIEW.md`)**](https://github.com/atome-project/.github/blob/main/doc/OVERVIEW.md) — How the repositories are organized and how data flows from one to another.
- [**Purpose (`doc/PURPOSE.md`)**](https://github.com/atome-project/.github/blob/main/doc/PURPOSE.md) — Why we are building Atome to replace legacy Fortran tools and run simulations on GPUs.
- [**Disclaimer (`doc/DISCLAIMER.md`)**](https://github.com/atome-project/.github/blob/main/doc/DISCLAIMER.md) — AI usage notice, project scope, and thanks to Google DeepMind (Gemini) and Mistral AI.
- [**Contribute (`doc/CONTRIBUTE.md`)**](https://github.com/atome-project/.github/blob/main/doc/CONTRIBUTE.md) — How to contribute and the list of contributors.

---

## Repositories

The organization is split into seven repositories plus `.github`:

| Repository | Role | README |
| :--- | :--- | :--- |
| **`atome-core`** | Physics-agnostic verified numerical foundation (`atome-kernel`, `atome-mesh`, `atome-uq`, `atome-viz`) reusable across CFD, thermo-mechanics, plasma, and nuclear solvers | [atome-core `README.md`](https://github.com/atome-project/atome-core/blob/main/README.md) |
| **`atome-nuclear`** | 3-tier Rust and CUDA nuclear engine (`atome-nuclear-kernel`, solvers, `atome-sfr`, feature-gated `atome-sdk`, `atome-cli`, `atome-cuda`) built atop `atome-core` | [atome-nuclear `README.md`](https://github.com/atome-project/atome-nuclear/blob/main/README.md) |
| **`atome-ndgen`** | Nuclear data compiler in OxCaml (prepares SHA-256-checked HDF5 cross-section bundles for `atome-nuclear`) | [atome-ndgen `README.md`](https://github.com/atome-project/atome-ndgen/blob/main/README.md) |
| **`atome-results`** | Reactor studies (`superphenix/`, `phenix/`, `astrid/`), validation benchmarks, and Typst PDF reports | [atome-results `README.md`](https://github.com/atome-project/atome-results/blob/main/README.md) |
| **`atome-articles`** | Research paper sources (`atome_paper`, `atome_verification_paper`, `atome_mc_paper`) and submission assets | [atome-articles `README.md`](https://github.com/atome-project/atome-articles/blob/main/README.md) |
| **`atome-proof-layering`** | Layered formal verification workspace (`Rocq` + `Faial` + CUDA op-graph equivalence) | [atome-proof-layering `README.md`](https://github.com/atome-project/atome-proof-layering/blob/main/README.md) |
| **`atome-mc`** | Independent continuous-energy Monte Carlo research crate (Paper 3) | [atome-mc `README.md`](https://github.com/atome-project/atome-mc/blob/main/README.md) |

---

## Roadmap

Each repository follows a synchronized milestone plan (`M10` = `0.1.0` through `M35` = `1.0.0`) with clear numeric pass/fail targets:

- **`atome-core`:** [Done Milestones](https://github.com/atome-project/atome-core/blob/main/doc/DONE-MILESTONES.md) · [Roadmap](https://github.com/atome-project/atome-core/blob/main/doc/ROADMAP.md) · [Changelog](https://github.com/atome-project/atome-core/blob/main/CHANGELOG.md)
- **`atome-nuclear`:** [Roadmap](https://github.com/atome-project/atome-nuclear/blob/main/doc/ROADMAP.md) · [Validation Thresholds](https://github.com/atome-project/atome-nuclear/blob/main/doc/ROADMAP-VALIDATION-THRESHOLDS.md) · [Changelog](https://github.com/atome-project/atome-nuclear/blob/main/CHANGELOG.md)
- **`atome-ndgen`:** [Done Milestones](https://github.com/atome-project/atome-ndgen/blob/main/doc/DONE-MILESTONES.md) · [Roadmap](https://github.com/atome-project/atome-ndgen/blob/main/doc/ROADMAP.md) · [Validation Thresholds](https://github.com/atome-project/atome-ndgen/blob/main/doc/ROADMAP-VALIDATION-THRESHOLDS.md) · [Changelog](https://github.com/atome-project/atome-ndgen/blob/main/CHANGELOG.md)
- **`atome-results`:** [Done Milestones](https://github.com/atome-project/atome-results/blob/main/doc/DONE-MILESTONES.md) · [Roadmap](https://github.com/atome-project/atome-results/blob/main/doc/ROADMAP.md) · [Validation Thresholds](https://github.com/atome-project/atome-results/blob/main/doc/ROADMAP-VALIDATION-THRESHOLDS.md) · [Changelog](https://github.com/atome-project/atome-results/blob/main/CHANGELOG.md)
- **`atome-proof-layering`:** [Roadmap (`M11`)](https://github.com/atome-project/atome-proof-layering/blob/main/doc/ROADMAP.md)
- **`atome-mc`:** [Roadmap (Paper 3)](https://github.com/atome-project/atome-mc/blob/main/doc/ROADMAP.md)

---

## Licenses

- **Source code:** MIT License (see `LICENSE` in each code repository).
- **Documentation and non-code assets:** Creative Commons Attribution 4.0 ([`LICENSE`](https://github.com/atome-project/.github/blob/main/LICENSE)).
