Differential expression analysis (DE) is necessary in RNA-seq data analysis, allowing researchers to identify genes whose expression levels significantly differ between two or more conditions. In this study, DE analysis helps identify the genes in _Enterococcus Faecium_ that are important for growth in human serum compared to a rich medium. This analysis examines whether the insights regarding gene expression for 
_E. Faecium_ in human serum is similar to the ones found in the original study by Zhang et al. (2017). 

## Reads count
Before DE analysis, the number of RNA-seq reads that belong to each gene in the genome has to be determined. The reads counting was performed using the software [HTSeq](https://htseq.readthedocs.io/en/release_0.9.1/count.html#count). The necessary inputs for HTSeq are the BAM files containing our mapped reads and the GFF file containing our annotated genome generated from Prokka.


Read counting was performed on UPPMAX using the following SLURM scripts: 
* [01_HTseq_BH.sh](https://github.com/majanettelbladt/Genome-Analysis/blob/main/code/06_DE_analysis/01_HTseq_BH.sh)
* [02_HTseq_Serum.sh](https://github.com/majanettelbladt/Genome-Analysis/blob/main/code/06_DE_analysis/02_HTseq_Serum.sh)

## Differential Expression Analysis
The DE analysis was carried out using[DESeq2](https://rdrr.io/bioc/DESeq2/man/), an R package. The DESeq2 package can normalize the counts, model the variation of expression levels, and identify the genes with significant differences in expression levels. The script also includes Log2 fold change shrinkage to get a better estimate with a corresponding MA plot for visualisation. Further on, a heatmap for visualizing the most significantly differently expressed genes was generated. The script for the differential analysis is written in R and can be viewed here: 
* [03_DESeq2.R](https://github.com/majanettelbladt/Genome-Analysis/blob/main/code/06_DE_analysis/03_DESeq2.R)

Note: The following row in the R script:  `resLFC <- lfcShrink(dds, coef="condition_Serum_vs_BH", type="apeglm", lfcThreshold=1)` calculates log2 fols as log₂(expression in Serum / expression in BH). This 

## Results

Tables 1 and 2 list the most significantly differentially expressed genes and the products they form. The tables are derived from the output files from DESeq2:
* [filtered_downregulated_annotations.txt](https://github.com/majanettelbladt/Genome-Analysis/blob/main/analyses/RNA_analyses/03_DE_analysis/02_DESeq2/filtered_downregulated_annotations.txt)
* [filtered_upregulated_annotations.txt](https://github.com/majanettelbladt/Genome-Analysis/blob/main/analyses/RNA_analyses/03_DE_analysis/02_DESeq2/filtered_upregulated_annotations.txt)
 
### Table 1: Downregulated Genes

| locus_tag     |  gene | product                                           |                                         
|---------------|-------|-----------------------------------------------------------------|
| EFEADKAH_00192| glcR  | HTH-type transcriptional repressor GlcR                         |     
| EFEADKAH_00193| lacC_1| Tagatose-6-phosphate kinase                                     |                      
| EFEADKAH_00194| fruA_1| PTS system fructose-specific EIIABC component                   |
| EFEADKAH_00344| ahpF  | NADH dehydrogenase                                              |                       
| EFEADKAH_00345| ahpC  | Alkyl hydroperoxide reductase C                                 |                    
| EFEADKAH_00831| accA  | Acetyl-coenzyme A carboxylase carboxyl transferase              |
| EFEADKAH_00832| accD  | Acetyl-coenzyme A carboxylase carboxyl transferase subunit beta |         
| EFEADKAH_00833| cfiB  | 2-oxoglutarate carboxylase small subunit                        |                                        
| EFEADKAH_00834| fabZ_2| 3-hydroxyacyl-[acyl-carrier-protein] dehydratase FabZ           | 
| EFEADKAH_00835| accB  | Biotin carboxyl carrier protein of acetyl-CoA carboxylase       |                      
| EFEADKAH_00836| fabF  | 3-oxoacyl-[acyl-carrier-protein] synthase 2          |                    
| EFEADKAH_00837| fabG_2| 3-oxoacyl-[acyl-carrier-protein] reductase FabG      |
| EFEADKAH_00838| fabD  | Malonyl CoA-acyl carrier protein transacylase        |
| EFEADKAH_00839| acpA  | Acyl carrier protein                                 |                       
| EFEADKAH_00840| fabH  | 3-oxoacyl-[acyl-carrier-protein] synthase 3          |                    
| EFEADKAH_00841| -     | hypothetical protein  |
| EFEADKAH_01340| -     | hypothetical protein  |
| EFEADKAH_01773| -     | hypothetical protein  |                       
| EFEADKAH_01807| -     | hypothetical protein  |                    
| EFEADKAH_02599| glyQ  | Glycine--tRNA ligase alpha subunit|

### Table 2: Upregulated Genes

| locus_tag     |  gene | product                                                         |                                         
|---------------|-------|-----------------------------------------------------------------|
| EFEADKAH_00308| -     | hypothetical protein                                            |     
| EFEADKAH_00314| yghA  | putative oxidoreductase YghA                                    |                      
| EFEADKAH_00580| ydhF  | Oxidoreductase YdhF                                             |
| EFEADKAH_00581| purD  | Phosphoribosylamine--glycine ligase                             |                       
| EFEADKAH_00582| purH  | Bifunctional purine biosynthesis protein PurH                   |                    
| EFEADKAH_00583| purN  | Phosphoribosylglycinamide formyltransferase                     |
| EFEADKAH_00584| purM  | Phosphoribosylformylglycinamidine cyclo-ligase                  |         
| EFEADKAH_00585| purF  | Amidophosphoribosyltransferase                                  |                                        
| EFEADKAH_00586| purL  | Phosphoribosylformylglycinamidine synthase subunit PurL         | 
| EFEADKAH_00587| purQ  | Phosphoribosylformylglycinamidine synthase subunit PurQ         |                      
| EFEADKAH_00588| purS  | Phosphoribosylformylglycinamidine synthase subunit PurS         |                    
| EFEADKAH_00589| purC  | Phosphoribosylaminoimidazole-succinocarboxamide synthase        |
| EFEADKAH_00955| -     | hypothetical protein                 |
| EFEADKAH_00981| -     | hypothetical protein                 |                       
| EFEADKAH_00983| -     | hypothetical protein                 |                    
| EFEADKAH_01569| queT_2| Queuosine precursor transporter QueT |
| EFEADKAH_02307| dppE  | Dipeptide-binding protein DppE       |
| EFEADKAH_02308| -     | hypothetical protein                 |                       
| EFEADKAH_02323| msmX  | Oligosaccharides import ATP-binding protein MsmX  |                    
| EFEADKAH_02946| ohrB_2| Organic hydroperoxide resistance protein OhrB     |

## Heatmap of differentially expressed genes
The most significant upregulated and downregulated genes are shown in the heatmap below. Each row in the heatmap represents a gene ID, and each column represents a biological sample. The colors indicate the degree of gene expression, where blue represents downregulation and red indicates upregulation.

<img src="https://github.com/majanettelbladt/Genome-Analysis/blob/main/analyses/RNA_analyses/03_DE_analysis/02_DESeq2/Rplots-2.png?raw=true" alt="Heatmap" width="800"/>

## MAplot of the differential analysis

The MAplot below visualizes the log2-difference of gene expression between rich medium and human serum compared to the average expression levels for each gene. Each dot represents a gene, and dots near y=0 are expressed approximately the same in both conditions. Dots above the upper blue line represent genes upregulated in human serum compared to the growth medium. Dots below the lower blue line represent downregulated genes in human serum compared to the growth medium. Blue dots represent significantly differentially expressed genes after LFC-shrinkage. 

The X-axis of the plot illustrates the average logarithmic expression levels. Genes to the left have a lower expression, while those to the right have higher expression levels. The triangles represent the genes with greater fold changes than the y-scale of the plot reaches. These genes have been clipped from the plot, but represent the most significantly differentially expressed genes.  

<img src="https://github.com/majanettelbladt/Genome-Analysis/blob/main/analyses/RNA_analyses/03_DE_analysis/02_DESeq2/Rplots-1.png?raw=true" alt="Heatmap" width="600"/>




