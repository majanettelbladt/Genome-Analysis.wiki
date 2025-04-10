The raw sequencing data obtained for the project has already been pre-processed and trimmed to a certain level. However,  the quality of the short-read Illumina sequences needs to be examined and eventually trimmed to reduce the risk of low-quality reads, and sequencing errors and to remove adapters. 

_FastQC_ was used to control the quality of the Illumina reads. _FastQC_ is a quality control tool for high-throughput sequencing data and provides a report of statistics such as base sequence quality and per sequence quality scores. 

The two following files: 

_E745-1.L500_SZAXPI015146-56_1_clean_fastqc.html_
_E745-1.L500_SZAXPI015146-56_2_clean_fastqc.html_

represent the FastQC reports for the Illumina sequencing data before further preprocessing. As seen in the reports, the quality of the reads is acceptable, and the adapters have been removed. However, to practice and gain a better understanding of the processing steps involved in read quality control and trimming, additional trimming was performed using _Trimmomatic_ to evaluate potential improvements.

After the trimming, the trimmed data was quality controlled by using FastQC and the reports post-trimming are _E745-1.L500_SZAXPI015146-56_1_paired_fastqc.html_ and _E745-1.L500_SZAXPI015146-56_2_paired_fastqc.html. _

The post-trimming reports showed a variation in read length compared to the clean reads, indicating that the trimming introduced inconsistency in fragment sizes. Since the overall quality was already good in the clean reads, the trimmed reads did not offer any improvement, instead they performed slightly worse.

Therefore, for the remaining analysis, the original clean, untrimmed paired reads will be used to avoid potential issues related to inconsistent or shortened read lengths.


The scripts used for quality control pre- and post trimming and Trimmomatic can be found here:

