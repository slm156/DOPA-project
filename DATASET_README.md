# Processed data for peptide adsorption at silica interfaces

This archive contains the completed numerical data underlying the nine main figures and 22 supplementary figures in the revised manuscript, together with the associated structural, energy, and provenance records. It contains existing results, not a new molecular-dynamics run. Figure fonts, ticks, frames, and gridlines were restyled separately; those presentation changes do not alter these data.

## Start here

- `FIGURE_DATA_MAP.json` maps each current figure to its data files and the archived code that selected or aggregated those data. Figure S22 is the wall-to-wall gap plot formerly shown in the main text.
- `DATA_DICTIONARY.md` explains the common identifiers, units, aggregation, and important interpretation limits. `TABLE_CATALOG.json` gives the exact columns and record count of every included table.
- `trajectory/` contains structural/contact data, all 60 per-run peptide/residue tables, and 843 medoid coordinate files. `energy/` contains the sampled energy data, summaries, joins, and completed integrity audit.
- `provenance/` records the source energy manifest, per-run frame/cell mappings and atom selections, and the system-setup figure's source-frame/render provenance.
- `code/` preserves the numerical implementations, configuration, tests, and figure-data selection logic. It does not contain the PowerPoint editing workflow, temporary images, or publication figure exports.
- `SOURCE_PROVENANCE.json` records each source filename, source SHA-256, packaged SHA-256, and any path-prefix replacement. `CHECKSUMS.sha256` covers every delivered file except itself.

The tables are plain UTF-8 CSV or TSV. Existing `.csv.gz` files use standard gzip compression. The enclosing ZIP compresses the remaining text losslessly. Blank fields are unavailable or not applicable, not zero.

## Study identifiers and sampling

| Code | Sequence in manuscript | Peptide charge |
| --- | --- | --- |
| `ctrl` | KGGGKGGGKG | +3 e |
| `end` | XKGGKGGKGX | +3 e |
| `int` | KGXGKGXGKG | +3 e |
| `end3y` | XKGGXGGKGX | +2 e |
| `int3y` | KGXGXGXGKG | +2 e |

X denotes DOPA, K lysine, and G glycine. Original atom/residue names in the data are preserved. `OH` denotes hydroxylated silica and `xOH` non-hydroxylated silica. A run identifier such as `end3y_OH_r2` identifies peptide, surface model, and run. Three named runs are available for each of ten peptide/surface systems. Independent velocity initialization is not established by the available records.

Each production trajectory contains 10,000 saved frames at a nominal 2 ps interval. There are 300,000 saved structural frames overall. Energy calculations sampled original zero-based frames 0, 50, ..., 9950: 200 samples per run, 6,000 distinct sampled frames, and 66,000 whole-peptide/residue-group energy records. Energy time coordinates distinguish simulation-step time (0.102–20.002 ns) from elapsed time since the first saved frame (0–19.9 ns). The pilot calculation is duplicate sampling and is not a fourth run.

## What was preserved

All numerical values and their stored precision are retained. No statistics, contact thresholds, group selections, medoid choices, or energy values were changed for this submission package. Local user-specific and cluster-home path prefixes were replaced by documented portable tokens in text fields only. That normalization does not change coordinates, atom indices, numerical observations, or hashes recorded for simulation inputs.

For example, `{TRAJECTORY_DATA}/representatives/...` resolves to this archive's `trajectory/representatives/...`, and `{ENERGY_DATA}` resolves to `energy/`. `{SIMULATIONS}` identifies the original simulation input directory, `{ENERGY_SOURCE}` the separately supplied cluster energy package, and `{CLUSTER_INPUT}` its original cluster input location. These external directories are not included. `{RESEARCH_PROJECT}`, `{CLUSTER_HOME}`, `{CLUSTER_SOFTWARE}`, `{LOCAL_HOME}`, and `{PLANNING_DOCUMENTS}` are provenance placeholders, not installed paths. Their filenames remain available for tracing source records without disclosing user-specific machine locations.

Some tables include both frame-level data and summaries, distinguished by `level` or similar columns. Do not concatenate these as independent observations. Exploratory outputs such as cation–pi geometry and transition counts are retained for completeness; their inclusion is not a claim that every output supports a manuscript conclusion.

## Definitions that matter

The primary contact criterion is a peptide heavy atom within **3.5 Å** of an exposed surface heavy atom, with periodic lateral distances. Whole-peptide states are mutually exclusive: free, lower-only, upper-only, and bridge. A bridge requires one connected peptide to contact both distinct wall faces at the same saved frame. It is a geometric state, not a mechanical adhesion measurement.

Strict contact episodes end at the first saved frame without contact. The archived configuration names the intermittent tolerance `20 ps`, and the original tables retain labels such as `intermittent_gap_le_20_ps`. The implemented integer conversion used a DCD interval of approximately `2.0000000059628116 ps`, so the actual tolerated absence is **nine saved frames, approximately 18 ps**. The manuscript describes that implemented value. The data and historical configuration were not silently changed to ten frames. Unknown-onset episodes are excluded from survival estimates; ongoing final episodes are right-censored. Main contact-persistence summaries use restricted mean survival through a 1 ns horizon.

System summaries give equal weight to the three run-level estimates. Error bars described as SD are the sample standard deviation of those three estimates (`ddof = 1`), not a standard error, confidence interval, or SD over individual frames. Slit-gap SDs can be smaller than the plotted markers and have not been enlarged for visibility.

Energy is the periodic peptide–silica pair interaction, with nonbonded total recomputed as electrostatic plus van der Waals terms, in kcal/mol. Solvent and counterions are excluded from the selected pair groups even though conformations were sampled in water. Residue energy includes all atoms of a residue, not only its side chain. These quantities are not adsorption free energies or measured adhesion strengths. Surface chemistry, slit geometry, slab atom counts, peptide charge, and sampled conformation all qualify comparisons.

## Audit and remaining provenance limits

The archived energy integrity audit accepted all 30 production runs. Its 6,277 checks had no hard failure. Seventeen electrostatic additivity checks in eight runs exceed a conservative printing-only bound; the largest absolute discrepancy is 0.0008 kcal/mol and remains below the separate 0.001 kcal/mol reporting-consistency threshold. The discrepancies are retained, not normalized away or attributed conclusively to printing. See `energy/AUDIT_METHOD_NOTES.md`, `input_audit.csv`, `additivity_checks.csv`, and `validation_gate.json`.

Original full trajectories were not SHA-256-hashed in that audit. Trajectory provenance uses sampled fingerprints, file sizes and headers, plus exact coordinate/cell comparison at every energy-sampled frame. The source cluster manifest lists original XST filenames and hashes, but those original XST files are not locally available. Full force-field literature provenance, original production PME meshes, independent initialization, and sampling completeness remain unresolved. The archive does not turn these limitations into claims of validation.

The setup figure uses the first saved frame of `end3y_OH_r1` and `end3y_xOH_r1`. The upper displayed slab is a periodic translation, not a geometric mirror reflection. Its provenance distinguishes hidden counterions from removed atoms and records the source PSF hashes, frame, cell, atom counts, and viewing transform. The 843 medoid PDBs are exported observed frames with local wall patches, not generated or energy-minimized model structures. Their frame identity and populations are recorded in `trajectory/representative_frames.csv` and `binding_modes_metadata.json`.

## Reuse and reproduction

No software is needed to read the CSV/TSV tables beyond a compatible text/table reader. Python 3 can read gzip tables directly. The archived numerical workflow used Python 3.12.14, MDAnalysis 2.10.0, NumPy 2.5.3, pandas 3.0.6, SciPy 1.18.1, matplotlib 3.11.2, and PyYAML 6.0.3. Exact recorded environments and configuration are preserved. The cluster energy rerun used NAMD 2.13 and VMD 1.9.3; the setup illustration used VMD 1.9.4a57/TachyonInternal.

Run `python code/verify_package.py` from this directory to verify packaged file hashes and key coverage/statistical consistency checks. This read-only check needs only Python's standard library and does not rerun MD or replace data. Results from the packaging-time check are recorded in `PACKAGE_VALIDATION.json`.

The archived analysis and plotting scripts explain the implementation and the selection/aggregation behind the figures. They retain their original project-relative default layout and require the separately retained original PSF/DCD/energy inputs for full regeneration. Some historical energy-contact code also expects extraction caches. Those caches are omitted because their completed outputs are already included. The archive is therefore a complete **processed-data package**, not a self-contained raw simulation or final figure-authoring environment. Figure-data scripts reproduce the earlier scientific plotting logic, not the latest author-edited typography and layout.

Raw multi-gigabyte trajectories, original PSFs, energy plugin duplicate trajectories/restarts, cached extraction arrays, full repetitive logs, unrelated personal files, editable PowerPoint assets, temporary figures, and manuscript/template files are deliberately excluded. They are not prerequisites for inspecting the included numerical results. No redistribution license for third-party force-field files is inferred.
