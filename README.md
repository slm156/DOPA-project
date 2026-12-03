# DOPA-project: processed peptide–silica data

Processed structural and interaction-energy data for molecular dynamics simulations of five peptide sequences at hydroxylated and non-hydroxylated silica interfaces.

Authors: JinXuan Qi and Suwei Liu.

## Download and verification

Download [Allan_Processed_Data_20261028.zip](https://github.com/slm156/DOPA-project/releases/download/v1.0.0/Allan_Processed_Data_20261028.zip) from the [v1.0.0 release](https://github.com/slm156/DOPA-project/releases/tag/v1.0.0). The dataset was packaged on 28 October 2026. The ZIP is a release attachment because its size exceeds GitHub’s ordinary Git file limit.

Archive size: 517,907,000 bytes.

SHA-256:

```text
c9081541c5ee4bcd5cb2fd25a41a10f65f98e1525421270330db375b67153604
```

After extraction, enter `Allan_Processed_Data_20261028` and run:

```sh
python3 code/verify_package.py
```

The read-only verification uses Python’s standard library.

## Contents and interpretation

The archive includes 174 scientific tables, 843 representative medoid PDB files, figure-to-data mappings for nine main and 22 supplementary figures, archived analysis code, and provenance and integrity records. Thirty runs cover ten peptide/surface systems, with three named runs per system. Structural outputs cover 300,000 saved frames; energy calculations cover 6,000 distinct sampled frames.

The included README and data dictionary explain units, contact definitions, aggregation, and provenance limits. Reported run-to-run standard deviations are sample SDs across three run estimates. Independent velocity initialization is not established by the available records. Peptide–silica pair interaction energies are not adsorption free energies or mechanical adhesion strengths.

Raw PSF/DCD inputs are not included. Full regeneration requires separately retained simulation inputs; this release supports inspection of the completed processed results. No publication DOI or third-party redistribution license is asserted.

See `DATASET_README.md` for the full archive documentation.
