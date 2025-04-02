# Overview
The analysis in the present repository is part of the MSc course Genome Analysis (1MB462) at Uppsala University.

This project is based on the reference study "_RNA-seq and Tn-seq reveal fitness determinants of vancomycin-resistant Enterococcus Faecium during growth in human serum_" by Zhang et. al. (2017).

## Background
_Enterococcus Faecium_ is a gram-positive bacterium found in the human gastrointestinal tract. However, _E. Faecium_ is resistant to multiple antibiotics, including vancomycin, and can cause bloodstream infections in hospitalised patients. The study of Zhang et. al. (2017) aimed to identify genes in _E. Faecium_ that are important for growth in human serum through transcriptome profiling (RNA-seq) and transposon mutant library sequencing (Tn-seq). The authors focused on gene expression in human serum compared to a rich medium. The researchers did a _de novo_ genome assembly using PacBio, Illumina, and Nanopore reads for high accuracy. 

The result showed that 27.8% of the genes were expressed differently in serum compared to the rich medium. They identified 37 genes necessary for growth in human serum, specifically genes involved in nucleotide biosynthesis (_pyrK_2, pyrF, purD, purH_) and carbohydrate metabolism through the PTS system (_ptsL, manY_2, manZ_3_). 

## Aim
This project aims to replicate and evaluate the essential analysis performed in Zhang et al.'s (2017) study using the same raw data sets but different bioinformatic tools. The goal is to compare the results of this project with those in the original article and analyse any differences. Additionally, the project aims to examine whether other analytical approaches lead to different insights into the gene expression patterns of _E. Faecium_ in human serum.  

Other goals of the project include gaining experience with bioinformatic tools and methods for RNA-seq and Tn-seq, developing skills in data analysis of sequences, and learning how to structure, organise, and document a bioinformatics project.   

The research questions addressed in this project remain the same as in the reference study, and the expected outcome is to reach the same conclusion regarding the necessary genes for _E. Faecium_ growth in human serum.

# Methods and software

## Overview of software
| Analysis| Software| Documentation |
|----------|----------|----------|
| Preprocessing (Short-reads)| Trimmomatic |<http://www.usadellab.org/cms/uploads/supplementary/Trimmomatic/TrimmomaticManual_V0.32.pdf>  |
| Quality Control      | FastQC | <https://www.bioinformatics.babraham.ac.uk/projects/fastqc/>      |
| DNA Assembly (Short + long-reads)     |    Spades    | <https://github.com/ablab/spades>      |
| DNA Assembly (Long-reads)     |    Canu    | <https://canu.readthedocs.io/en/latest/tutorial.html>      |
| DNA Assembly Evaluation    |    QUAST    | <https://quast.sourceforge.net/docs/manual.html>       |
| DNA Assembly Evaluation    |    MUMmerplot    | <https://mummer.sourceforge.net/manual/#mummerplot>       |
| DNA Assembly Annotation    |    Prokka    | <https://github.com/tseemann/prokka#invoking-prokka>       |
| Syntety Comparison   |    BLASTn    | <https://www.ncbi.nlm.nih.gov/books/NBK279690/>       |
| RNA Mapping    |    BWA    | <https://bio-bwa.sourceforge.net/bwa.shtml>       |
| RNA Assembly Evaluation    |    BFCTools    | <https://samtools.github.io/bcftools/bcftools.html>       |
| Read Counting   |    HTSeq    | <https://htseq.readthedocs.io/en/release_0.9.1/count.html#count>      |
| DE Analysis   |    DESeq2    | <https://rdrr.io/bioc/DESeq2/man/>       |

## Workflow diagram
<img src="https://private-user-images.githubusercontent.com/147269608/428984546-ae95e737-c42c-4e09-9c2c-3ca0ed6d7775.jpg?jwt=eyJhbGciOiJIUzI1NiIsInR5cCI6IkpXVCJ9.eyJpc3MiOiJnaXRodWIuY29tIiwiYXVkIjoicmF3LmdpdGh1YnVzZXJjb250ZW50LmNvbSIsImtleSI6ImtleTUiLCJleHAiOjE3NDM1MDM3ODAsIm5iZiI6MTc0MzUwMzQ4MCwicGF0aCI6Ii8xNDcyNjk2MDgvNDI4OTg0NTQ2LWFlOTVlNzM3LWM0MmMtNGUwOS05YzJjLTNjYTBlZDZkNzc3NS5qcGc_WC1BbXotQWxnb3JpdGhtPUFXUzQtSE1BQy1TSEEyNTYmWC1BbXotQ3JlZGVudGlhbD1BS0lBVkNPRFlMU0E1M1BRSzRaQSUyRjIwMjUwNDAxJTJGdXMtZWFzdC0xJTJGczMlMkZhd3M0X3JlcXVlc3QmWC1BbXotRGF0ZT0yMDI1MDQwMVQxMDMxMjBaJlgtQW16LUV4cGlyZXM9MzAwJlgtQW16LVNpZ25hdHVyZT03YjdjMTJkYWEzNTFiNjE0MmNkNWY3ZGQ1MjM0OTVhNTNkMTgyZDJkMDI3MDczZDlhYmRiZDc0NzYzNmYxZDI5JlgtQW16LVNpZ25lZEhlYWRlcnM9aG9zdCJ9.qDDTaCso_oqE0fFcSVA2OP26a3nId33RRZPITUhdMXE" width="900">

**Figure 1.** The figure shows the workflow diagram for the analysis part of the project, created using Miro (https://miro.com)

# Data
The data used in this project is sourced from the Zhang et. al (2017) reference study, which is available on the UPPMAX HPC servers. The data have been downloaded, trimmed, and subsampled to some extent before the project began. 

## Data Management
The data will be managed using the following file structure as a template: 

```bash
Genome_Analysis/
├── analyses
│   ├── 01_preprocessing
│   │   ├── fastqc_raw
│   │   ├── fastqc_trim
│   │   └── trimming_software
│   ├── 02_genome_assembly
│   └── 03_structural_annotation
├── code
├── data
│   ├── metadata
│   ├── raw_data
│   │   ├── genomics_data -> /proj/uppmax2025-3-3/Genome_Analysis/1_Zhang_2017/genomics_data/
│   │   └── transcriptomics_data -> /proj/uppmax2025-3-3/Genome_Analysis/1_Zhang_2017/transcriptomics_data/
│   └── trimmed_data
├── folders_structure.txt
└── README.md
```
# Time Frame and checkpoints

| Day| Checkpoint| 
|----------|----------|
| 28/03| Introductory seminar |
| 01/04| Github Workshop |
| 03/04| Project Plan deadline |
| 07/04| Genome Assembly |
| 25/04| Annotation|
| 28/04|  Comparative genomics|
| 02/05|  RNA trimming|
| 09/05|  RNA mapping|
| 14/05|  Read Counting|
| 20/05|  DE Analysis|
| 23/05|  GitHub Wiki|
| 28/05|  Presentations|

## Running times for analyses
| Analysis| Software| Running time |
|----------|----------|----------|
|Reads Quality Control|FastQC|10 min|
|Short reads preprocessing|Trimmomatic|50 min / file|
|DNA Assembly (short + long reads)|Spades|2 h (1 core)|
|DNA Assembly|Canu|4.5 h (1 core)|
|Assembly Evaluation|Quast|15 min (1 core)|
|Assembly Evaluation|MUMmerplot|5 min (1 core)|
|Assembly Evaluation|BFCtools|90 min (1 core)|
|Annotation|Prokka|5 min (1 core)|
|Aligner (paired-end reads)|BWA|30 min (1 core)|
|Aligner (single reads)|BWA|15 min (1 core)|
|Differential Expression (paired-end reads)|HTSeq|2-7h (1 core)|
|Differential Expression (single reads)|HTSeq|10 min (1 core)|
|Differential Expression |DESeq2 (R library)|Variable|





