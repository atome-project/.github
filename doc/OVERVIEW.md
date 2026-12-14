# Organization Overview

[Version française (`OVERVIEW-fr.md`)](../doc-fr/OVERVIEW-fr.md)

The **`atome-project`** organization splits the project into four focused repositories so that physics code, nuclear data preparation, simulation results, and shared files stay clean and easy to maintain.

---

## The Four Repositories

| Repository | What Lives Here | Why It Is Separate |
| :--- | :--- | :--- |
| **[`.github`](https://github.com/atome-project/.github)** | Organization homepage, shared overview docs, logos, and reusable CI workflows. | Keeps project-wide documentation and automation in one place. |
| **[`atome-core`](https://github.com/atome-project/atome-core)** | The Rust and CUDA physics solver engine, formal proofs, and public API. | Holds general solver code only, with no specific reactor hard-coded inside it. |
| **[`atome-ndgen`](https://github.com/atome-project/atome-ndgen)** | The OxCaml nuclear data compiler and build scripts. | Converts raw public nuclear data into clean, checksummed input bundles on its own release cycle. |
| **[`atome-results`](https://github.com/atome-project/atome-results)** | Reactor models (one folder per reactor, starting with `superphenix/`), benchmarks, and PDF reports. | Keeps heavy result files, reactor layouts, and reports out of the code repositories. |

---

## How Everything Connects

Data flows in one clear direction across the three main repositories:

```text
1. Raw nuclear data (public ENDF-6 files such as JEFF-3.3)
          │
          ▼
2. atome-ndgen (OxCaml)
   Prepares verified cross-section and uncertainty files (HDF5 bundle)
          │
          ▼
3. atome-core (Rust + CUDA)
   Runs physics simulations on CPU or GPU for any reactor description
          │
          ▼
4. atome-results (One folder per reactor)
   Stores reactor inputs, compares results against reference tools (OpenMC),
   and builds Typst PDF reports
```

---

## Why This Structure?

- **Why a dedicated nuclear data compiler (`atome-ndgen`):** Raw nuclear data libraries (`JEFF-3.3`, `ENDF/B-VIII.1`, `JENDL-5`) cannot be read directly by solvers and are traditionally processed with decades-old Fortran (`NJOY2016`). Isolating this step in `atome-ndgen` lets us replace `NJOY2016` step by step in type-safe OxCaml on its own release cycle, while sharing a single SHA-256-checked HDF5 bundle contract with `atome-core`.
- **Why a reactor-agnostic engine (`atome-core`):** Keeping every specific reactor layout out of the solver guarantees the Rust and CUDA engine stays small, clean, formally proved, and reusable for any reactor type through `atome-sdk`.
- **Why a separate results repository (`atome-results`):** Keeping one folder per reactor isolates reactor geometries, heavy outputs, and Typst PDF reports from the code repositories, while large binaries (`> 10 MB` HDF5 bundles, OpenMC statepoints, and PDFs) live on GitHub Releases so Git clones stay fast.
- **Why keep OpenMC external:** We do not rewrite Monte Carlo transport; `atome-results` uses OpenMC purely as an independent external reference (`C - E`) to cross-check our deterministic solvers.
- **Why a `.github` repository:** It centralizes the organization landing page, shared docs, logos, and reusable CI workflows in one place.
