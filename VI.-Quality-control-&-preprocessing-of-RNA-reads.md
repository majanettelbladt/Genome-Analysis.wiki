## Quality control of RNA reads using FastQC
The quality of the paired RNA reads from human serum and the rich medium was evaluated using FastQC. 

The FastQC reports for the RNA sequences indicated overall high per-base quality; however, several warnings and failures could be observed, including multiple peaks in GC content, high levels of duplicated reads, and overrepresented sequences. These suggest technical biases and possible contamination, which could impact downstream analyses. The results of the RNA reads in the rich medium were similar, although the GC content appeared normal. The complete set of reports from FastQC is listed here: 

* [FastQC reports for RNA reads in rich medium](https://github.com/majanettelbladt/Genome-Analysis/tree/main/analyses/RNA_analyses/01_preprocessing/fastqc_raw/fastqc_raw_BH)
* [FastQC reports for RNA reads in human serum](https://github.com/majanettelbladt/Genome-Analysis/tree/main/analyses/RNA_analyses/01_preprocessing/fastqc_raw/fastqc_raw_serum)

## Trimming of reads using Trimmomatic
Trimmomatic was used to trim the reads. It ran on the Snowy cluster at UPPMAX and was executed in two batch scripts: one for reads in human serum and one for the paired reads from the rich medium. The scripts are:
* [02_trimmomatic_BH.sh](https://github.com/majanettelbladt/Genome-Analysis/blob/main/code/04_RNA_preprocessing/02_trimmomatic_BH.sh)
* [02_trimmomatic_serum.sh](https://github.com/majanettelbladt/Genome-Analysis/blob/main/code/04_RNA_preprocessing/02_trimmomatic_serum.sh)

## Quality control after trimming 
FastQC was used to evaluate the quality of the reads after trimming. The script can be found here: 
* [03_fastqc_post_trim.sh](https://github.com/majanettelbladt/Genome-Analysis/blob/main/code/04_RNA_preprocessing/03_fastqc_post_trim.sh)

The FastQC reports can be found here: 
* [fastqc_trimmed_BH](https://github.com/majanettelbladt/Genome-Analysis/tree/main/analyses/RNA_analyses/01_preprocessing/fastqc_trimmed/fastqc_trimmed_BH)
* [fastqc_trimmed_serum](https://github.com/majanettelbladt/Genome-Analysis/tree/main/analyses/RNA_analyses/01_preprocessing/fastqc_trimmed/fastqc_trimmed_serum)

## Results and reflection
The FastQC reports after trimming showed no evident improvement in read quality. The warnings and failures remained in almost all cases post-trimming. This outcome is likely due to the "raw" reads already being of high quality. As mentioned in part II, the raw reads obtained for the project have already been pre-processed and trimmed to a certain level. Since the base quality was good and the adapter content was already low, further trimming did not improve these parameters. Warnings such as GC content and many duplicated reads typically arise from library creation or PCR artefacts that trimming cannot resolve. 

Since the quality improvement is negligible, further analyses will be performed using the "raw" reads obtained. 



