# Project Vichy

This repository contains a draft 16S metagenomics analysis pipeline for the Vichy project. The workflow combines QIIME 2 command-line processing with R-based visualization and statistical analysis.

## Contents

- `Metagenoma CLI.txt` - Draft QIIME 2 command sequence for importing, trimming, denoising, chimera filtering, taxonomic classification, feature filtering, and phylogenetic tree construction.
- `Vichy.R` - R script for importing QIIME 2 artifacts, creating phyloseq objects, performing SRS normalization, computing alpha/beta diversity metrics, and generating figures.
- `Func.R` - Supporting R functions used by `Vichy.R`.

## Pipeline overview

1. Import demultiplexed paired-end 16S sequencing data into QIIME 2.
2. Summarize demultiplexed data and remove primers using `cutadapt`.
3. Run DADA2 denoising to generate representative sequences, feature tables, and denoising statistics.
4. Download and process SILVA 138.1 reference data with `rescript`, including reverse-transcription and dereplication.
5. Build a custom reference classifier for 16S taxonomy assignment.
6. Detect and remove chimeric sequences and non-bacterial features.
7. Construct a phylogenetic tree using `mafft` and `fasttree`.
8. Apply SRS normalization to the resulting phyloseq object.
9. Generate diversity plots, PCoA visualizations, and statistical comparisons using R.

## Requirements

- QIIME 2
- R with packages:
  - `tidyverse`
  - `qiime2R`
  - `ggpubr`
  - `phyloseq`
  - `ggbeeswarm`
  - `SRS`
- QIIME 2 compatible metadata file `metadata.txt`
- Input sequence data in a QIIME 2 compatible format under `SamplesFinal`

## Notes

- The current R script references absolute paths for `Func.R` and working directories. Update these to match your local repository layout before running.
- The draft pipeline includes placeholder commands and example parameters. Adjust primer sequences, truncation lengths, SRS settings, and other QIIME 2 options based on dataset quality and project requirements.
- Generated artifacts (`qza`, `qzv`, graphics, and plots) are not intended to be committed in this draft repository.

## Suggested workflow

1. Prepare `SamplesFinal` and `metadata.txt` in the repository root.
2. Run the QIIME 2 steps from `Metagenoma CLI.txt` to generate artifacts.
3. Execute `Vichy.R` in R to load artifacts and produce visualizations.
4. Review figures under `Graficos` and exported plot files.

## License

This repository is a draft pipeline and is intended for development and reproducibility tracking only.
