# Purpose

[Version française (`PURPOSE-fr.md`)](../doc-fr/PURPOSE-fr.md)

The **`atome-project`** exists to modernize nuclear reactor simulation software from the ground up.

---

## The Problem with Legacy Tools

Most nuclear reactor physics and data-processing software still relies on Fortran codebases written decades ago. Those tools face four common problems:

1. **Hard to read and update:** Legacy code mixed with decades of patches makes changes slow and error-prone.
2. **CPU-only performance:** Many established codes were designed before modern GPUs existed and struggle to run large 3D cores or thousands of uncertainty cases quickly.
3. **Weak safety checks:** Memory bugs, hidden global state, and unit mismatches are easy to introduce when tools lack strict type systems and automated verification.
4. **Closed or fragmented workflows:** Researchers and engineers often have to glue old binaries together with fragile scripts.

---

## Our Goals

1. **Replace legacy Fortran with modern, safe languages:**
   - Write the physics engine in **Rust** (memory-safe systems code) and the nuclear data compiler in **OxCaml** (strong static types with compile-time unit checks).
   - Keep the entire production stack free of Fortran and Python.
2. **Unlock GPU speed:**
   - Run full-core 3D simulations, pin-level thermal-hydraulics, and statistical uncertainty studies on modern **NVIDIA GPUs (CUDA)** in seconds instead of hours or days.
3. **Prove critical logic mathematically:**
   - Test everything continuously and use formal verification tools (**Creusot** and **Kani**) to prove core indexing, bounds, and mathematical invariants.
4. **Become self-contained:**
   - Build an autonomous deterministic workflow from raw nuclear data (`atome-ndgen`) to full-core simulation (`atome-nuclear`, built on `atome-core`), while keeping **OpenMC** strictly as an independent external reference to double-check our numbers.
