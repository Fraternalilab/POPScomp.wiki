### POPSC
A C program 'pops' that computes the solvent accessible surface area (SASA) for a given PDB or PDBML structure.
The input structure can be compressed. The output is either a ASCII table, a JSON file or an R-compatible table.
For the purpose of POPScomp, the R-compatible output is created.
A detailed description of POPSC is given in [Software Design POPSC](https://github.com/Fraternalilab/POPScomp/wiki/Software-Design-POPSC).

### POPSR
An R-package containing routines to process input PDB structures and to plot result data.
The core function *popscomp.R* splits complexes into single chains and creates all possible chain pairs.

### Shiny App

