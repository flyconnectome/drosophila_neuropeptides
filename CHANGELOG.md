# Changelog

Releases are archived on Zenodo under the concept DOI
[10.5281/zenodo.20818143](https://doi.org/10.5281/zenodo.20818143). Notes for releases before v1.2.1 are on the
[GitHub releases page](https://github.com/flyconnectome/drosophila_neuropeptides/releases).

## 1.2.1 (2026-12-18)

Citation spellings normalised; no change to calls or counts.

- `neuropeptide_verified_source` takes one spelling per study. The builder (`R/organise_np_data.R`,
  `canonical_source()`) respells "Wolff et a., 2024" as "Wolff et al., 2024", "Benett et al.," as
  "Bennett et al., 2026", "Johard et al." (KCab) as "Johard et al., 2008", "Johard et al., 2019" (s-LNv_b) as
  "Johard et al., 2009", "Zandawala Lab" as "Zandawala lab", and adds the comma in "et al. YYYY" (Aso, Brown,
  Krashes, Landayan, Maggio, Martelli, McKim, Turner-Evans, Waddell, Yasuyama).
- `neuropeptide_verified_evidence` "EASI-FSH" is spelled "EASI-FISH".
- The same respellings are made in `gt_sources/extra.csv`, `gt_sources/citations.csv` and `CITATIONS.md`.
- The bioRxiv DOI of the DCV paper (10.64898/2026.11.30.770294) is added to `CITATION.cff` and the README.
- `gt_np_data.csv` against v1.2.0: the same 266 rows in the same order; 57 rows differ, 53 in
  `neuropeptide_verified_source` and 4 in `neuropeptide_verified_evidence`. Cell types, regions, hemilineages,
  confidences and every peptide call are unchanged.
