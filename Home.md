# Chikaterasu

**Command-line Helper for Installing Kernel-Accelerated Thermodynamic Exploration Runs And Setting Up**

Chikaterasu is a Bash-based workflow for automating the setup of **multiple identical molecular dynamics (MD) simulations** in GROMACS.  
It is designed for reproducible preparation pipelines, particularly for **Amber-type force fields** (e.g. `amber99sb-ildn`, `amber03ws`) and GPU-accelerated production runs.

The script organizes system preparation into clearly defined execution levels, allowing both **incremental testing** and **fully automated production runs**.

---

## What Chikaterasu Does

- Automates repetitive GROMACS preparation steps
- Supports GPU-accelerated builds
- Enforces consistent MD parameterization across replicas
- Provides staged execution for safe setup and debugging
- Automates metal-coordination topology handling (e.g. Zn²⁺)

---

## Requirements

- **GROMACS** (any recent version)
  - GPU and CUDA support recommended
- A working CUDA-capable GPU

Verify your GROMACS installation:

```bash
gmx --version
