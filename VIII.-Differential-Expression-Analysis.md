Differential expression analysis (DE) is necessary in RNA-seq data analysis, allowing researchers to identify genes whose expression levels significantly differ between two or more conditions. In this study, DE analysis helps identify the genes in Enterococcus Faecium that are important for growth in human serum compared to a rich medium. The DE analysis in this project aims to examine whether the same or different insight in the gene expression can be found for  E. Faecium in human serum compared to the original study by Zhang et al. (2017). 

## Read counting using HTseq
The first step in the DE analysis is to count the number of RNA-seq reads that belong to each gene in the genome. The BAM files containing our mapped reads are quantified to the GFF file containing our annotated genome generated from Prokka.

Read counting is performed using the software HTSeq and the following script: 
* [01_HTseq_BH.sh](https://github.com/majanettelbladt/Genome-Analysis/blob/main/code/06_DE_analysis/01_HTseq_BH.sh)
* [02_HTseq_Serum.sh](https://github.com/majanettelbladt/Genome-Analysis/blob/main/code/06_DE_analysis/02_HTseq_Serum.sh)




