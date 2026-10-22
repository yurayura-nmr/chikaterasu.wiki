# Custom RMSF analysis

This page describes how to perform **domain-selective RMSF analysis** using Chikaterasu.  

The key idea is to define a **custom index group** corresponding to a specific structural domain, and then instruct Chikaterasu’s analysis script to use this index for both fitting and RMSF calculation.

This enables RMSF profiles that are **domain-specific**, avoiding artifacts from global fitting to unrelated regions.

---

## Overview of the workflow

1. Generate standard analysis outputs and copy trajectories to `./results/`
2. Create a custom GROMACS index file
3. Restrict the index to Cα atoms
4. Define domain boundaries based on the topology
5. Create a domain-specific index file (`chika.ndx`)
6. Instruct Chikaterasu to use the custom index
7. Run RMSD/RMSF analysis domain-specifically

---

## Step-by-step procedure

### 1. Run the standard analysis preparation

Start by running the analysis helper script:

```bash
./ana_chikaterasu.sh
````

At this stage, no customization is applied.
The script copies all required files from the run directory into:

```
./results/
```

This provides a clean workspace for analysis.

---

### 2. Navigate to the MD results directory

Move into the directory containing the production trajectory and topology:

```bash
cd results/md_1/
```

---

### 3. Create a custom index file

Generate a GROMACS index file from the production TPR:

```bash
gmx make_ndx -f md.tpr
```

Inside the interactive prompt, select a group containing **Cα atoms**.
For example, entering:

```
3
```

may generate a group corresponding to Cα atoms (depending on your system). 

Quit and save the index file as `index.ndx`. Use `q` to quit this interactive GROMACS menu.

---

### 4. Inspect and clean the index file

Open `index.ndx` in a text editor.

Delete all groups **except** the protein atoms you intend to analyze.
For example, keep only:

```
[C-alpha]
```

and remove groups such as `System`, `Water`, `Ion`, etc.

This ensures that fitting and RMSF calculations are restricted to relevant atoms.

---

### 5. Identify domain boundaries

To determine domain boundaries, inspect the topology file:

```
../gromacs/top/topol.top
```

From this file, identify:

* Residue numbering
* Chain structure
* Domain start and end positions

This information defines how the protein should be split into domains.

---

### 6. Split the index into domain-specific groups

Return to `index.ndx` and locate the atom indices corresponding to the domain boundaries.

Split the Cα group into separate domain groups.
For example:

```
[ Domain1_CA ]
...
[ Domain2_CA ]
...
```

Copy **only the domain you wish to analyze** into a new file named:

```
chika.ndx
```

This file should contain exactly one group: the analysis domain.

---

### 7. Enable custom index usage in Chikaterasu

Edit `ana_chikaterasu.sh` and set:

```bash
indexFileProvided=true
```

This tells Chikaterasu to use a user-supplied index file rather than the default groups.

---

### 8. Place the custom index file

Ensure that `chika.ndx` is located in the **same directory** as:

```
ana_chikaterasu.sh
```

The script looks for the custom index file in this location.

---

### 9. Run domain-specific RMSD/RMSF analysis

Run the analysis script again:

```bash
./ana_chikaterasu.sh
```

Chikaterasu will now:

* Perform rotational/translational fitting using the domain-specific index
* Compute RMSD and RMSF **only for the selected domain**

This produces RMSF profiles that reflect **intrinsic domain flexibility**, independent of global protein motions.

---

## Notes and best practices

* Always fit and analyze using the **same atom selection**
* Cα-only fitting is recommended for domain-level RMSF
* For multi-domain proteins, analyze each domain separately
* Avoid mixing domains in a single RMSF calculation unless intentional

---

## Worked example: diUb in complex with an antibody

Suppose your system has **three chains**: distal Ub, proximal Ub, and an antibody
(e.g. `antibody-ub`). A single global fit would mix the motion of all
three, so we define an index group per Ub chain and analyze each chain
**separately**. The antibody is deliberately left out of the index file.

### 1. Make an index file

In `results/md_1/` (or wherever you find a TPR containing your full system,
e.g. `md.tpr` or `md_target.tpr`):

```bash
gmx make_ndx -f md_target.tpr
```

> **Windows git-bash:** run it as `winpty gmx make_ndx -f md_target.tpr`

In the interactive menu, type:

```
4          (select the backbone group; C-alpha (3) also works)
q          (save and quit)
```

This creates `index.ndx`.

### 2. Split the backbone group by chain

Open `index.ndx` in a text editor. Remove everything except the backbone
group (the one you just created). Then split it at the chain boundary
(check `../gromacs/top/topol.top` for the residue numbers per chain) and
rename the two parts:

```
[ Backbone_distal ]
   1    5   18   20   22   35   37   39   54   56   58   74   76   78   90
  ...
1224 1226 1229

[ Backbone_prox ]
1231 1233 1246 1248 1250 1263 1265 1267 1282 1284 1286 1302
  ...
2343 2345 2357 2359 2361 2376
```

Check that the last atom of the distal group is directly before the first atom
of the proximal group (here 1229 -> 1231; the atom in between is not part of
the backbone group, so it is skipped).

### 3. Run the analysis on both chains

1. Save the file with **both groups** as `chika.ndx`, placed next to
   `ana_chikaterasu.sh`.
2. In `ana_chikaterasu.sh`, set:

```bash
   indexFileProvided=true
   nchains=2
```

### 3. Run the analysis on both chains

1. Save the file with **both groups** as `chika.ndx`, placed next to
   `ana_chikaterasu.sh`.
2. In `ana_chikaterasu.sh`, set:

```bash
   indexFileProvided=true
   nchains=2
```

3. Run `./ana_chikaterasu.sh`.

### 4. Select the groups interactively

With a custom index file, Chikaterasu does **not** answer the `gmx` prompts
for you. Each time `gmx rms` runs, it lists the groups in `chika.ndx` and asks
you twice: once for the least-squares fit group, once for the RMSD group:

```
Select group for least squares fit
Group     0 (Backbone_distal) has   228 elements
Group     1 (  Backbone_prox) has   213 elements
Select a group: 0
Select group for RMSD calculation
Group     0 (Backbone_distal) has   228 elements
Group     1 (  Backbone_prox) has   213 elements
Select a group: 0
```

Always give the **same group for both prompts** (fit and analysis must use the
same atom selection):

| Region | Fit group | RMSD group |
|--------|-----------|------------|
| First region (distal Ub) | `0` | `0` |
| Second region (proximal Ub) | `1` | `1` |

The prompts appear once per region, so with `nchains=2` expect to answer
`0` / `0` for the first pass and `1` / `1` for the second. The same applies to
the RMSF step if it asks for groups.

### Known limitations

- The index file must currently be called exactly `chika.ndx`. Supporting a
  custom file name is easy to implement but is still on the to-do list.
- Group selection with a custom index is currently interactive, not automated.