# Modeling Missing Loops

This page describes how to model **missing loop regions** in protein structures
before running molecular dynamics simulations with Chikaterasu.

Missing residues should be modeled **prior to system preparation**, as they
affect topology generation, atom numbering, and downstream analysis.

---

## Recommended approach

### UCSF ModLoop

A convenient option for loop modeling is **UCSF ModLoop**.

Workflow:
1. Upload your modified PDB file
2. Define loop segments using residue ranges  
   Example:
```

70:A:71:A

```
3. Download the completed structure
4. Inspect the model for geometry and clashes

This approach works well for short and moderately flexible loops.

---

## Alternative tools

Depending on the system and missing region, other tools may be appropriate:

- **SwissModel** — homology-based reconstruction
- **AlphaFold** — full-structure prediction (use with care for MD)
- **PyMOL** — manual loop building and refinement

The choice depends on loop length, structural context, and intended simulation timescale.

---

## Notes

- Always visually inspect modeled loops before MD
- Check for steric clashes or unrealistic bond geometry
- Ensure residue numbering and chain IDs remain consistent
- Loop modeling should be completed *before* adding special bonds or metal coordination

---

## Related pages

- [[Special Bonds: Metal Coordination]]
- [[Execution Levels]]
- [[Troubleshooting]]
```
