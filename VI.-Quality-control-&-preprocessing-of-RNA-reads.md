## Quality control of RNA reads using FastQC

The quality of the paired RNA reads from both human serum and rich medium was evaluated using FASTQC. 

The FastQC reports for the RNA sequences indicated overall high per-base quality, but several warnings and failures were noted, including multiple peaks in GC content, high levels of duplicated reads, and overrepresented sequences. These suggest technical biases and possible contamination, which could impact downstream analyses. For the RNA reads in the rich medium, the results were similar, although the GC content appeared normal. To improve data quality and ensure consistent preprocessing, all reads will be trimmed using Trimmomatic. The complete set of reports for the reads can be found here: 

* [FastQC reports for RNA reads in rich medium](https://github.com/majanettelbladt/Genome-Analysis/tree/main/analyses/RNA_analyses/01_preprocessing/fastqc_raw/fastqc_raw_BH)
* [FastQC reports for RNA reads in human serum](https://github.com/majanettelbladt/Genome-Analysis/tree/main/analyses/RNA_analyses/01_preprocessing/fastqc_raw/fastqc_raw_serum)

## Trimming of reads using Trimmomatic