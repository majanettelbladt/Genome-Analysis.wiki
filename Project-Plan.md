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



# Data
The data used in this project is sourced from the Zhang et. al (2017) reference study, which is available on the UPPMAX HPC servers. The data have been downloaded, trimmed, and subsampled to some extent before the project began. 

## Data Management
The data will be managed using the following file structure as a template: 

```bash
Genome_Analysis/
├── analyses
│   ├── 01_preprocessing
│   │   ├── trimming_software
│   │   │   ├── conditionA.trim.fastq.gz -> ../../../data/trimmed_data/SRR00001.trimmed.fastq.gz
│   │   │   └── conditionB.trim.fastq.gz -> ../../../data/trimmed_data/SRR00002.trimmed.fastq.gz
│   │   ├── fastqc_raw
│   │   │   └── fastqc_report.txt
│   │   └── fastqc_trim
│   │       └── fastqc_report.txt
│   ├── 02_genome_assembly
│   │   ├── assembly_softwareA_settingsX
│   │   └── assembly_softwareB_settingsX
│   └── 03_structural_annotation
│       └── annotation_software_settingsX
├── code
│   ├── 0_gather_data.sh
│   ├── 1_preprocessing.sh
│   ├── 2_genome_assembly.sh
│   └── 3_structural_annotation.sh
└── data
    ├── metadata
    │   └── sample_information.csv
    ├── raw_data
    └── trimmed_data
        ├── SRR00001.trimmed.fastq.gz
        └── SRR00002.trimmed.fastq.gz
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

