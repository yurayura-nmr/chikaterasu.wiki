# Resuming and Extending Interrupted MD Runs

This page describes how to **resume a GROMACS molecular dynamics (MD) simulation**
that was interrupted (e.g. due to a power outage, node failure, or manual stop).
The same procedure can also be used to **extend an existing simulation** beyond
its originally planned length.

All commands below are intended to be executed inside:

```

[chikaterasu]/runs/md

````

---

## When to use this

Use this workflow if:

- An MD run stopped unexpectedly
- You want to continue a finished run without restarting
- You want to extend an existing simulation (e.g. 100 ns → 1 µs)
- You want to reuse the same trajectory and output files

This approach preserves:
- velocities
- thermostat and barostat states
- RNG state
- GPU acceleration settings

---

## Step 1: Generate a continued TPR file

First, generate a new TPR file based on the original one.

### Resume without extending simulation time

```bash
gmx convert-tpr -s md.tpr -extend 0 -o md_continued.tpr
````

This keeps the total simulation length unchanged and simply allows the run
to continue from the checkpoint.

---

### Extend the simulation

To extend the simulation, specify the additional time in **picoseconds**.

#### Example: extend by 100 ns

```bash
gmx convert-tpr -s md.tpr -extend 100000 -o md_continued.tpr
```

#### Example: extend a 100 ns run to 1 µs

```bash
gmx convert-tpr -s md.tpr -extend 900000 -o md_continued.tpr
```

---

## Step 2: Resume the MD run from checkpoint

Resume the simulation using the checkpoint file:

```bash
gmx mdrun -s md_continued.tpr -cpi md.cpt -deffnm md -nb gpu
```

Key points:

* `-cpi md.cpt` restores the simulation state
* `-deffnm md` continues writing to existing output files
* `-nb gpu` enables GPU acceleration (adjust if needed)

> **On supercomputers (CPU-only, MPI):** replace the `gmx mdrun` line above with `mpirun gmx_mpi -s md_continued.tpr -deffnm md -cpi md.cpt`, wrapped inside your job scheduler script.

---

## Handling checkpoint conflicts

In rare cases (e.g. sudden power outages), the checkpoint file may be out of sync
with the trajectory (`md.xtc`). If GROMACS reports a conflict, try using the
previous checkpoint instead:

```bash
gmx mdrun -s md_continued.tpr -cpi md_prev.cpt -deffnm md -nb gpu
```

GROMACS automatically creates `md_prev.cpt` as a fallback checkpoint.

---

## Notes and best practices

* Do **not** rename trajectory or energy files before resuming
* Always resume in the same directory as the original run
* Make sure GPU availability matches the original run settings
* If in doubt, inspect the log file (`md.log`) before restarting

---

## Related pages

* [[Execution Levels]]
* [[Automated MD Analysis with ana_chikaterasu.sh]]
* [[Troubleshooting]]

