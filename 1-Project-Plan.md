# Overview
The analysis in the present repository is part of the MSc course Genome Analysis (1MB462) at Uppsala University.

This project is based on the reference study "_RNA-seq and Tn-seq reveal fitness determinants of vancomycin-resistant Enterococcus Faecium during growth in human serum_" by Zhang et. al. (2017).

## Background
_Enterococcus Faecium_ is a gram-positive bacterium found in the human gastrointestinal tract. However, _E. Faecium_ is resistant to multiple antibiotics, including vancomycin, and can cause bloodstream infections in hospitalised patients. The study of Zhang et. al. (2017) aimed to identify genes in _E. Faecium_ that are important for growth in human serum through transcriptome profiling (RNA-seq) and transposon mutant library sequencing (Tn-seq). The authors focused on gene expression in human serum compared to a rich medium. The researchers did a _de novo_ genome assembly using PacBio, Illumina, and Nanopore reads for high accuracy. 

The result showed that 27.8% of the genes were expressed differently in serum compared to the rich medium. They identified 37 genes necessary for growth in human serum, specifically genes involved in nucleotide biosynthesis (_pyrK_2, pyrF, purD, purH_) and carbohydrate metabolism through the PTS system (_ptsL, manY_2, manZ_3_). 

## Aim
This project aims to replicate and evaluate the key parts of the analysis performed in Zhang et al.'s (2017) study using the same raw data sets but applying different bioinformatic tools. The focus will primarily be on genome assembly of the _E. Faecium _and the RNA-seq analysis, excluding the Tn-seq analysis that is a part of the original study. Since this project will not include the transposon sequencing (Tn-seq) analysis, it will not be possible to directly identify conditionally essential genes for growth in serum. Instead, the results will be limited to differential expression analysis, which may suggest gene activity patterns associated with growth in serum but cannot confirm their functional necessity.

The project aims to examine whether other analytical approaches lead to different insights into the gene expression patterns of _E. Faecium_ in human serum versus a rich growth medium. Other goals of the project include gaining experience with bioinformatic tools and methods for genome assembly and RNA-seq, developing skills in data analysis of sequences, and learning how to structure, organize, and document a bioinformatics project. 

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
| Syntety Comparison   |    ACT    |   <https://www.sanger.ac.uk/tool/artemis-comparison-tool-act>   |
| RNA Mapping    |    BWA    | <https://bio-bwa.sourceforge.net/bwa.shtml>       |
| BAM sorting & indexing    |    SAMtools    | <https://www.htslib.org/doc/samtools.html>       |
| Read Counting   |    HTSeq    | <https://htseq.readthedocs.io/en/release_0.9.1/count.html#count>      |
| DE Analysis   |    DESeq2    | <https://rdrr.io/bioc/DESeq2/man/>       |

## Workflow diagram

<img src="https://private-user-images.githubusercontent.com/147269608/444571172-fb4facea-9cb1-486d-a4af-9ccb8d30ca60.jpg?jwt=eyJhbGciOiJIUzI1NiIsInR5cCI6IkpXVCJ9.eyJpc3MiOiJnaXRodWIuY29tIiwiYXVkIjoicmF3LmdpdGh1YnVzZXJjb250ZW50LmNvbSIsImtleSI6ImtleTUiLCJleHAiOjE3NDc0MDM2MzEsIm5iZiI6MTc0NzQwMzMzMSwicGF0aCI6Ii8xNDcyNjk2MDgvNDQ0NTcxMTcyLWZiNGZhY2VhLTljYjEtNDg2ZC1hNGFmLTljY2I4ZDMwY2E2MC5qcGc_WC1BbXotQWxnb3JpdGhtPUFXUzQtSE1BQy1TSEEyNTYmWC1BbXotQ3JlZGVudGlhbD1BS0lBVkNPRFlMU0E1M1BRSzRaQSUyRjIwMjUwNTE2JTJGdXMtZWFzdC0xJTJGczMlMkZhd3M0X3JlcXVlc3QmWC1BbXotRGF0ZT0yMDI1MDUxNlQxMzQ4NTFaJlgtQW16LUV4cGlyZXM9MzAwJlgtQW16LVNpZ25hdHVyZT1hNmMxNWVkZTYwYmNjNjc1NzFmOTQ4YTcwZWYzZWVjYTJmNjllMmNkODM5M2FhN2IzOTY3N2FmZGIxYzk5NTBiJlgtQW16LVNpZ25lZEhlYWRlcnM9aG9zdCJ9.leNgGOO1-l2Jzp8oRfAwAJnDnzYFG58LRn5xtEFNDDQ" width="900">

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

## Estimated running times for analyses
| Analysis| Software| Running time |
|----------|----------|----------|
|Reads Quality Control|FastQC|10 min|
|Short reads preprocessing|Trimmomatic|50 min / file|
|DNA Assembly (short + long reads)|Spades|2 h (1 core)|
|DNA Assembly|Canu|4.5 h (1 core)|
|Assembly Evaluation|Quast|15 min (1 core)|
|Assembly Evaluation|MUMmerplot|5 min (1 core)|
|Annotation|Prokka|5 min (1 core)|
|Aligner (paired-end reads)|BWA|30 min (1 core)|
|Differential Expression (paired-end reads)|HTSeq|2-7h (1 core)|
|Differential Expression |DESeq2 (R library)|Variable|





