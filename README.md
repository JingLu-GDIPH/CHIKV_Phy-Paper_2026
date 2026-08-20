# Submitted Sequence Datasets — README

**Generated:** 2026-08-20
**Repository:** https://github.com/JingLu-GDIPH/CHIKV_Phy-Paper_2026

## Files

Sequence data are in `submit_seqdata/`; tree files are in `submit_json/` (see the dedicated section below).

| File | Sequences | Span | Used for |
|---|---|---|---|
| `submit_seqdata/CHIKV_full_timetree_2486_aligned.fasta` | 2,486 | 1952–2025 | Full time-range phylogeny (supplementary; GitHub) |
| `submit_seqdata/CHIKV_full_timetree_2486_metadata.tsv` | 2,486 rows | — | Metadata for the above |
| `submit_seqdata/CHIKV_2005-2025_2410_aligned.fasta` | 2,410 | 2005–2025 | Main phylogeny (Fig. 2) and Phylowave analyses |
| `submit_seqdata/CHIKV_2005-2025_2410_metadata.tsv` | 2,410 rows | — | Metadata for the above |
| `submit_seqdata/ECSA_MAL_GD-related.fa` | 247 | 2007–2025 | Bayesian phylodynamic analysis (Fig. 3) of the Guangdong outbreak–related ECSA-MAL clade |

## Data description

- **`submit_seqdata/CHIKV_full_timetree_2486_aligned.fasta` (n = 2,486, 1952–2025):** CHIKV genomes obtained from NCBI GenBank and GenBase (downloaded 7 February 2026), combined with the 39 genomes newly generated in this study, after quality filtering (**genome coverage >80% of the 11.8-kb reference, <10% ambiguous [N/degenerate] sites, and complete sampling date and country information**). This dataset underlies the full time-range phylogeny.

- **`submit_seqdata/CHIKV_2005-2025_2410_aligned.fasta` (n = 2,410):** a subset of the above restricted to sequences sampled during **2005–2025**, underlying the main phylogeny (Fig. 2) and all Phylowave analyses. Clade composition: ECSA-SAL 969, ECSA-IOL 662, AUL-Am 431, AUL 72, ECSA-MAL 276 (including 169 Guangdong epidemic genomes).

Both FASTA files derive from a single master alignment, so the two datasets are exactly nested (2,410 ⊂ 2,486). Sequence lists correspond tip-for-tip to the two published tree files (Auspice JSONs deposited on GitHub).

- **`submit_seqdata/ECSA_MAL_GD-related.fa` (n = 247, 2007–2025):** dataset for the Bayesian phylodynamic analysis (BEAST X, local molecular clock, Bayesian SkyGrid) of the Guangdong outbreak–related ECSA-MAL clade, used to estimate the viral introduction time and effective population size dynamics (Fig. 3). It comprises all 159 Chinese 2025 genomes (including the 39 newly generated in this study and the customs-detected import of April 2025), all 83 publicly available Réunion 2024–2025 genomes, and five central African sister-branch reference sequences (Gabon 2007; Cameroon 2016–2018, n = 3; France 2017 travel-associated case) used to root the outbreak clade and calibrate the background molecular clock. Sequence headers encode accession, country, and sampling date (`Accession_Country_YYYY-MM-DD`).

## Tree files (`submit_json/`)

| File | Tips | Span | Corresponds to |
|---|---|---|---|
| `CHIKV_2005-2025_2410.json` | 2,410 | 2005–2025 | Main phylogeny (Fig. 2) and Phylowave lineage schema |
| `CHIKV_full_timetree_2486.json.gz` (gzipped) | 2,486 | 1952–2025 | Full time-range phylogeny including 46 historical reference strains |

Both files are Auspice-format JSONs. **To visualize the trees interactively, open <https://auspice.us/> in any browser and drag-and-drop the JSON file onto the page** — no installation or registration is required. The `.json.gz` file can be dropped in directly (compressed datasets are supported). The trees can then be explored with colorings by clade, country, and sampling date, time-axis zooming, and branch-label display.

## Metadata columns (`*_metadata.tsv`)

`strain` (fasta header), `date_unformate` (YYYY-MM-DD; XX where unknown), `country`, `location`, `clade`, `datatype` (ref/query/sequence), `date` (decimal date).
