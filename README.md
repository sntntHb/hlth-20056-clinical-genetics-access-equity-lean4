# HLTH-20056: Pure Lean 4 Formal Resolution of HLTH-20056: Equitable Access to Clinical Genetics and Genomic Medicine

[![Verify Lean 4](https://github.com/sntntHb/hlth-20056-clinical-genetics-access-equity-lean4/actions/workflows/verify-lean4.yml/badge.svg)](https://github.com/sntntHb/hlth-20056-clinical-genetics-access-equity-lean4/actions/workflows/verify-lean4.yml) [![DOI](https://zenodo.org/badge/DOI/10.5281/zenodo.25537153.svg)](https://doi.org/10.5281/zenodo.25537153)

Machine-checked, standalone **Lean 4** (`leanprover/lean4:v4.36.0`, zero external dependencies, `Init`-only) formalization addressing **HLTH-20056** (Alice K. Hawkins and Michael R. Hayden, *"A grand challenge: providing benefits of clinical genetics to those in need"*, *Genetics in Medicine*, 2011, 13(3):197–200, `doi:10.1097/gim.0b013e31820c056e`).

## Verification
```bash
lean -o ClinicalGeneticsAccessEquityResolution.olean ClinicalGeneticsAccessEquityResolution.lean
python3 verify_all.py
```

## Citation & Permanent Archive
- **Zenodo Version DOI (`v1.0.0`):** [`10.5281/zenodo.25537153`](https://doi.org/10.5281/zenodo.25537153)
- **Zenodo Concept DOI (all versions):** [`10.5281/zenodo.25537152`](https://doi.org/10.5281/zenodo.25537152)
