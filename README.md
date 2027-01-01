# Autodock-vina-docking-workflow
"Step-by-step molecular docking workflow using AutoDock Vina, PyMOL and LigPlot+ (4KRN + Withanolide D)"

# Molecular Docking with AutoDock Vina
A hands-on molecular docking project: docking **Withanolide D** into the nanobody (VHH) domain **4KRN**, with pose and interaction analysis in PyMOL and LigPlot+.
> Learning project. Docking scores are predictions, not experimental proof of binding.

## Overview
| Item | Detail |
|---|---|
| Receptor | 4KRN (RCSB PDB), nanobody/VHH domain, X-ray, 1.55 Å |
| Ligand | Withanolide D (PubChem CID 161671) |
| Docking engine | AutoDock Vina 1.2.7 |
| Docking type | Blind docking, rigid receptor |
| Exhaustiveness | 8 |

## Tools
AutoDock Vina, AutoDockTools (MGLTools), Open Babel, PyMOL, LigPlot+

## Workflow
1. **Get structures:** download 4KRN (Legacy PDB) from RCSB; download the ligand 3D SDF from PubChem.
2. **Convert ligand:** Open Babel, SDF to PDBQT.
3. **Prepare receptor (AutoDockTools):** delete water and heteroatoms, check and repair missing atoms, add polar hydrogens, add Kollman charges, save as `receptor.pdbqt`.
4. **Prepare ligand:** compute Gasteiger charges, detect torsion root, set torsions, save as PDBQT.
5. **Grid box:** cover the whole protein (blind docking).
   ```
   center_x = -18.264   center_y = 9.805   center_z = 1.437
   size_x = 70          size_y = 48        size_z = 46
   ```
6. **Config file** (`config/config.txt`): receptor, ligand, out, center, size, `exhaustiveness = 8`.
7. **Run Vina:**
   ```
   vina --receptor receptor.pdbqt --ligand ligand.pdbqt --config config.txt --out docking_output.pdbqt
   ```
8. **Extract best pose:** Open Babel, PDBQT to PDB, with "start/end import at molecule" set to 1.
9. **Visualize:** PyMOL (combine receptor and pose, export complex PDB).
10. **Interactions:** LigPlot+ on the complex PDB.

## Results
| Pose | Affinity (kcal/mol) | RMSD l.b. | RMSD u.b. |
|---|---|---|---|
| 1 | **-7.484** | 0 | 0 |
| 2 | -7.032 | 2.331 | 9.367 |
| 3 | -7.004 | 11.33 | 15.28 |
| 4 | -6.921 | 3.508 | 9.6 |
| 5 | -6.86 | 13.12 | 16.27 |
| 6 | -6.82 | 13.44 | 14.82 |
| 7 | -6.802 | 13.88 | 15.39 |
| 8 | -6.735 | 23.18 | 26.65 |
| 9 | -6.718 | 16.52 | 20.64 |

**Best pose interactions (LigPlot+):** H-bond with Arg27 (A), 3.17 Å; non-bonded contacts with Ser30, Asp118, Tyr100, Leu101, Ser102, Tyr119.

![PyMOL](C:\Users\DELL\OneDrive\图片\Screenshots\Screenshot_2026-12-25_213546.png)
![LigPlot+](C:\Users\DELL\OneDrive\图片\Screenshots\Ligplot+_Result.png)

## Interpretation
- Best predicted affinity of -7.484 kcal/mol suggests reasonably favorable binding.
- The top four poses differ by only ~0.56 kcal/mol, within typical docking error.
- The Arg27 hydrogen bond anchors the ligand; Tyr and Leu residues pack around it.

## Limitations
- Rigid receptor; water and heteroatoms removed
- Blind docking with default exhaustiveness
- No re-docking validation or experimental data

## Next steps
- Focused docking around the Arg27 pocket
- Higher exhaustiveness and a re-docking validation

## References
- Eberhardt J. et al., *AutoDock Vina 1.2.0*, J. Chem. Inf. Model. (2021)
- Trott O. & Olson A.J., *AutoDock Vina*, J. Comput. Chem. (2010)
- RCSB PDB entry 4KRN; PubChem CID 161671

## License
MIT
