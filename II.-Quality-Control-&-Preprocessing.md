## Quality control using FastQC
The raw sequencing data obtained for the project have already been pre-processed and trimmed to a certain level. However,  the quality of the short-read Illumina sequences needs to be examined and eventually trimmed to reduce the risk of low-quality reads, sequencing errors, and to remove adapters. FastQC was used to examine the quality of the Illumina reads. FastQC is a quality control tool for high-throughput sequencing data and provides a report of statistics such as base sequence quality and per sequence quality scores. 

The two following files: 

* [_E745-1.L500_SZAXPI015146-56_1_clean_fastqc.html_](https://github.com/majanettelbladt/Genome-Analysis/blob/main/analyses/DNA_analyses/01_preprocessing/fastqc_raw/E745-1.L500_SZAXPI015146-56_1_clean_fastqc.html)
* _[E745-1.L500_SZAXPI015146-56_2_clean_fastqc.html](https://github.com/majanettelbladt/Genome-Analysis/blob/main/analyses/DNA_analyses/01_preprocessing/fastqc_raw/E745-1.L500_SZAXPI015146-56_2_clean_fastqc.html)_

represent the FastQC reports for the Illumina sequencing data before further preprocessing. As seen in the FastQC reports of the clean reads, the quality of the reads is acceptable, and the adapters have been removed. However, to practice and gain a better understanding of the processing steps involved in read quality control and trimming, additional trimming was performed using Trimmomatic to evaluate potential improvements.

## Preprocessing of the Illumina reads using Trimmomatic
As seen in the FastQC reports of the clean reads, the quality of the reads is acceptable, and the adapters have been removed. However, to practice and gain a better understanding of the processing steps involved in read quality control and trimming, additional trimming was performed using Trimmomatic to evaluate potential improvements.

The script used for the trimming can be found here:
* [02_trimmomatic.sh](https://github.com/majanettelbladt/Genome-Analysis/blob/main/code/01_DNA_preprocessing/02_trimmomatic.sh)


## Quality Control post-trimming
After the trimming, the trimmed data was quality controlled by using FastQC, and the reports post-trimming are:
* [_E745-1.L500_SZAXPI015146-56_1_paired_fastqc.html_](https://github.com/majanettelbladt/Genome-Analysis/blob/main/analyses/DNA_analyses/01_preprocessing/fastqc_trim/E745-1.L500_SZAXPI015146-56_1_paired_fastqc.html)
* [_E745-1.L500_SZAXPI015146-56_2_paired_fastqc.html_](https://github.com/majanettelbladt/Genome-Analysis/blob/main/analyses/DNA_analyses/01_preprocessing/fastqc_trim/E745-1.L500_SZAXPI015146-56_2_paired_fastqc.html)

The post-trimming reports showed a variation in read length compared to the clean reads, indicating that the trimming introduced inconsistency in fragment sizes. Since the overall quality was already good in the clean reads, the trimmed reads did not offer any improvement, instead, they performed slightly worse. Therefore, for the remaining analysis, the original clean, untrimmed paired reads will be used to avoid potential issues related to inconsistent or shortened read lengths.

The scripts used for quality control pre- and post-trimming can be found here:
* [01_fastqc_pre_trim.sh](https://github.com/majanettelbladt/Genome-Analysis/blob/main/code/01_DNA_preprocessing/01_fastqc_pre_trim.sh)
* [03_fastqc_post_trim.sh](https://github.com/majanettelbladt/Genome-Analysis/blob/main/code/01_DNA_preprocessing/03_fastqc_post_trim.sh)

