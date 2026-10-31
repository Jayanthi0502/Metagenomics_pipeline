# Comparative Microbiome Analysis in Healthy Individuals and Patients with Major Depressive Disorder (MDD)

## Overview

This project aims to investigate differences in gut microbiome
composition between healthy individuals and patients diagnosed with
Major Depressive Disorder (MDD).

The analysis uses publicly available sequencing data from the NCBI
Sequence Read Archive (SRA), accession **SRP233274**.

QIIME 2 was used for sequence processing, microbial community analysis,
and taxonomic profiling. PICRUSt2 was subsequently used to predict the
functional potential of the microbial communities.

The overall workflow includes:

1.  Dataset retrieval from NCBI using ENA BrowserTools.
2.  Quality control and preprocessing of raw sequencing reads.
3.  Sequence denoising and feature-table generation using QIIME 2.
4.  Taxonomic classification and profiling.
5.  Microbial abundance analysis and visualization.
6.  Functional prediction using PICRUSt2.

## Dataset

-   **Project accession:** SRP233274
-   **Source:** NCBI Sequence Read Archive (SRA)
-   **Dataset link:**
    https://www.ncbi.nlm.nih.gov/Traces/study/?acc=SRP233274
-   **Download method:** ENA BrowserTools
-   **Data type:** Amplicon sequencing data

The sequencing data were downloaded as paired-end FASTQ files using ENA
BrowserTools on Ubuntu.

## System Requirements

### Hardware

  -----------------------------------------------------------------------
  Component                           Requirement
  ----------------------------------- -----------------------------------
  Operating system                    Ubuntu (WSL2 on Windows)

  RAM (minimum)                       16 GB

  RAM (recommended)                   32 GB

  CPU                                 Multi-core processor

  Storage                             Sufficient space for raw FASTQ
                                      files and intermediate outputs
  -----------------------------------------------------------------------

**Memory considerations:**

-   QIIME 2 can run with 16 GB RAM, depending on dataset size and
    processing requirements.
-   PICRUSt2 performance improves with 32 GB RAM.
-   PICRUSt2 can also be run with 16 GB RAM by reducing the chunk size
    and adjusting computational settings where supported.

## Software and Dependencies

The following tools were used:

-   Ubuntu (WSL2)
-   Anaconda / Miniconda
-   QIIME 2 (2024.10 Amplicon distribution)
-   ENA BrowserTools
-   FastQC
-   fastp
-   PICRUSt2
-   BIOM

## 1. Setting up QIIME 2

QIIME 2 was installed using Conda.

The QIIME 2 Amplicon distribution (2024.10) was selected.

Installation instructions:
https://docs.qiime2.org/2024.10/install/index.html

Under **Natively installing QIIME 2**, select:

-   Install QIIME 2 within a conda environment.
-   Distribution: QIIME 2 Amplicon.
-   Operating system: Windows (via WSL).

This creates a Conda environment named:

``` bash
qiime2-amplicon-2024.10
```

Activate the environment before running QIIME 2 commands:

``` bash
conda activate qiime2-amplicon-2024.10
```

## 2. Downloading Sequencing Data

### Installing ENA BrowserTools

ENA BrowserTools was used to download the FASTQ files because
downloading directly through FTP links was unreliable during the initial
attempt.

Clone the repository:

``` bash
git clone https://github.com/enasequence/enaBrowserTools.git
```

Move into the cloned directory:

``` bash
cd enaBrowserTools
```

### Downloading and verifying FASTQ files

The download and verification script retrieves FASTQ metadata from the
ENA API, extracts download links, downloads the sequencing files, and
performs basic validation.

The script also:

-   Counts paired-end FASTQ files.
-   Compares the file sizes of forward and reverse reads.
-   Downloads MD5 checksum information.
-   Verifies downloaded files using `md5sum`.

Script: [`download_and_check.sh`](scripts/download_and_check.sh)

Before downloading, change into a dedicated directory for raw sequencing
data.

**Important:** Check the downloaded file sizes and verify the MD5
checksums. Incomplete or corrupted files should be downloaded again.

## 3. Preprocessing and Quality Control

Raw sequencing reads were processed using FastQC and fastp.

### Step 1: Quality assessment of raw reads

FastQC was used to assess the quality of the raw FASTQ files.

### Step 2: Quality filtering and trimming

fastp was used for paired-end read preprocessing.

The script:

-   Processes forward and reverse reads separately.
-   Performs quality filtering and trimming.
-   Generates trimmed FASTQ files.
-   Produces HTML and JSON quality-control reports for each sample.

### Step 3: Quality assessment after trimming

FastQC was run again on the trimmed FASTQ files to assess the quality of
the processed reads.

Script: [`preprocessing.sh`](scripts/preprocessing.sh)

Output directories:

-   `fastqc_results_before/`
-   `fastp_out/`
-   `fastqc_results_after/`

## 4. QIIME 2 Analysis

QIIME 2 was used for downstream processing and microbial community
analysis.

### Sequence import

The paired-end trimmed FASTQ files were imported into QIIME 2 to
generate a demultiplexed sequence artifact (`demux.qza`).

### Sequence denoising using DADA2

DADA2 was used to denoise paired-end reads, remove sequencing errors,
and generate:

-   A feature table (`table.qza`).
-   Representative sequences (`rep-seqs.qza`).
-   Denoising statistics (`denoising-stats.qza`).

The forward and reverse truncation lengths were set to 240 bp and 200
bp, respectively.

Script: [`dada2_denoise.sh`](scripts/dada2_denoise.sh)

### Taxonomic classification

Representative sequences were used for taxonomic classification to
assign microbial taxonomy to the identified features.

The resulting taxonomy artifact was used for subsequent taxonomic
analysis.

## 5. Taxonomic Profiling and Abundance Analysis

Taxonomic abundance was investigated at different taxonomic levels.

QIIME 2's `taxa collapse` was used to collapse the feature table
according to taxonomic ranks.

The analysis was performed across levels 1--7.

For each taxonomic level:

1.  The feature table was collapsed according to taxonomy.
2.  Absolute frequency tables were generated.
3.  Relative frequency tables were calculated.
4.  The resulting tables were exported into TSV format using BIOM.

Script: [`taxa_levels.sh`](scripts/taxa_levels.sh)

Both absolute and relative abundance tables were generated for
downstream analysis.

## 6. Visualization of Taxonomic Abundance

Heatmaps were generated using QIIME 2's `feature-table heatmap` command.

The visualizations were generated for taxonomic levels 1--7 using the
`Host_disease` sample metadata column to organize samples according to
disease status.

Script: [`heatmap.sh`](scripts/heatmap.sh)

The resulting `.qzv` files can be visualized using [QIIME 2
View](https://view.qiime2.org/).

## 7. Functional Prediction Using PICRUSt2

PICRUSt2 was used to predict the functional potential of the microbial
communities based on the representative sequences and feature abundance
table generated by QIIME 2.

### Workflow

1.  Export representative sequences from QIIME 2.
2.  Export the feature table.
3.  Convert the exported files into the formats required by PICRUSt2.
4.  Run the PICRUSt2 pipeline.
5.  Generate predicted functional profiles.

The representative sequences were exported in FASTA format, and the
feature table was exported in BIOM format.

Script: [`run_picrust2.sh`](scripts/run_picrust2.sh)

The PICRUSt2 results were saved in the `picrust2_out/` directory.

**Note:** PICRUSt2 provides predicted functional profiles based on
marker-gene data. These predictions should not be interpreted as direct
measurements of microbial gene content or activity.

## 8. Downstream Analysis

The generated taxonomic abundance tables and PICRUSt2 functional
profiles can be used for comparative analysis between healthy
individuals and patients with MDD.

Potential downstream analyses include:

-   Comparison of microbial taxonomic composition.
-   Differential abundance analysis.
-   Comparison of predicted functional pathways.
-   Visualization of microbial abundance patterns.
-   Identification of microbial taxa and predicted functions associated
    with disease status.

## Repository Structure

``` text
QIIME2_pipeline/
│
├── scripts/
│   ├── download_and_check.sh
│   ├── preprocessing.sh
│   ├── dada2_denoise.sh
│   ├── taxa_levels.sh
│   ├── heatmap.sh
│   └── run_picrust2.sh
│
├── README.md
│
└── ...
```

## References and Resources

-   **NCBI SRA:** https://www.ncbi.nlm.nih.gov/sra
-   **ENA BrowserTools:** https://github.com/enasequence/enaBrowserTools
-   **QIIME 2 Documentation:** https://docs.qiime2.org/2024.10/
-   **QIIME 2 View:** https://view.qiime2.org/
-   **PICRUSt2:** https://github.com/picrust/picrust2
-   **FastQC:**
    https://www.bioinformatics.babraham.ac.uk/projects/fastqc/
-   **fastp:** https://github.com/OpenGene/fastp

## Acknowledgements

This project uses publicly available sequencing data from NCBI SRA
(SRP233274) and open-source bioinformatics tools, including QIIME 2 and
PICRUSt2.
