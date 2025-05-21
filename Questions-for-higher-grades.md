# Questions for higher grades
This page presents the questions and answers to get a 4. 

## Reads Quality Control
### 1. What is the structure of a FASTQ file? How is the data quality stored in the FASTQ files, and how are paired reads identified? 
FASTQ files contain sequences and have four lines per sequence. 
1. The first line begins with a “@” and then lists the sequence identifier. 
2. The second line contains the raw sequence. 
3. The third line begins with “+” and then lists the sequence identifier and description again, although optionally, and this line can be left blank. 
4. The last line contains the quality information for the sequence. The data quality is stored as Phred quality scores,  calculated logarithmically as Q = -10 × log₁₀(P), where P is the possibility that the base call is incorrect. The score is then represented using ASCII characters, representing the corresponding base in the sequence. 

Paired reads have matching identifiers, which helps software to match corresponding reads to each other during analysis. The file names are often the same, but marked with either 1 or 2 at the end of the name to identify the read.

### 2. What is read preprocessing? 
After sequencing, the sequences contain artefacts such as adapter sequences or other errors and low-quality reads. Read preprocessing is when we clean our sequences by removing these artefacts and control the quality of our reads. Preprocessing is required for improving the data quality for further analyses. Firstly, the quality of the raw sequences is examined using tools such as FastQC, then the sequences are trimmed and filtered, before being examined again to confirm that the quality has been improved. 

### 3. What parameters are of interest when looking into read quality?
The parameters of interest about read quality are basic statistics such as the total number of reads, the sequence length, how many sequences are flagged with poor quality, and GC content. Moreover, statistics such as per-base sequence quality, per sequence quality score, per base sequence content, per sequence GC content, per base N content, length distribution, sequence duplication levels, overrepresented sequences, and adapter content are of interest. 

## Genome and Metagenome Assembly 
### 4. What does it mean to assemble genomic reads, and what should the output be?
To assemble genomic reads is to put short fragments of DNA into longer and continuous sequences. The DNA fragments used have different lengths depending on the technology used for sequencing. The assembly process is performed by aligning reads through overlapping and then merging them into longer sequences or contigs. The goal or the output of assembling reads is to reconstruct a sequence or a complete genome. 

### 5. What information can you get from the plots and reports given by the assembler (if you get any)?
The assembler Canu used for my project gives out one report file, [pacbio_assembly.report](https://github.com/majanettelbladt/Genome-Analysis/blob/main/analyses/DNA_analyses/02_genome_assembly/01_pacbio/assembly_results/pacbio_assembly.report). The report file provides information about the total number of identified reads, a histogram of read lengths, k-mer distributions, coverage before and after correction and trimming. It also provides statistics about overlaps, error rates, and assembly metrics. 

### 6. What intermediate steps generate informative output about the assembly?
The intermediate steps that generate informative output include correction, trimming, unitigging, and consensus. 

### 7. How many contigs do you expect? How many do you obtain?
For paper 1, I performed two different assemblies. One assembly was performed using PacBio data and the software Canu, and the other one was a hybrid assembly using both Illumina and ONT reads in SPAdes. The Canu assembly uses long reads and is expected to give fewer contigs than the hybrid assembly, which also uses short reads. Considering that the organism for the assembly is Enterococcus Faecium, and the strain E745 used has a genome size of approximately 3.1 Mb, I expected around 5 contigs for the Canu assembly. 

In the original article by Zhang et al. (2017), a hybrid assembly was performed using the Celera assembly and PacBio and Illumina reads, which resulted in 15 contigs. In my analysis, the Canu assembly resulted in 9 contigs ([pacbio_assembly_report.pdf](https://github.com/majanettelbladt/Genome-Analysis/blob/main/analyses/DNA_analyses/02_genome_assembly/01_pacbio/quast_output/main_reports/pacbio_assembly_report.pdf)) and the SPAdes assembly in 108 contigs ([hybrid_assembly_report.pdf](https://github.com/majanettelbladt/Genome-Analysis/blob/main/analyses/DNA_analyses/02_genome_assembly/02_nanopore_illumina/quast_output/hybrid_assembly_report.pdf)). My analysis used different methods than those used in the original article, and the results differ as a result of this. 

### 8. What are “contigs”, “unitigs” and “scaffolds”?
A contig is a continuous collection of overlapping DNA fragments forming a longer sequence.  

A unitig is an assembled part of a sequence with an unambiguous path through the assembly graph, i.e, that there are no branching points.

A scaffold consists of contigs and gaps in relation to each other to puzzle together even longer parts of the reconstructed genome. 

### 9. Do you expect the same result between different assemblers, for the same data?
No, I do not expect the same result. Different assemblers are optimized for different types of data and use different algorithms. So, even when using the same data, the results are going to be different, although the overall assembly generated should be reasonably similar, considering the same inputs. 

### 10. What does it mean that coverage of a genome is 98% at a depth of 40X?
Coverage approximately describes how many times a base in a genome sequence has been sequenced. Coverage is calculated as follows
` Coverage (C) = (number of reads × length of each reads) / genome size`

So, if the coverage of a genome is 98%, it means that 98% of all bases in the genome have been sequenced at least once. Depth refers to the number of times a base in the genome has been sequenced. So if the depth is 40X, it means that each base has been sequenced on average 40 times. 

### 11. Would you expect to see letters other than A, T, G, and C in the DNA sequence of an assembly? If so, what would they mean? 
Yes, we can expect to see other letters as well. More exactly, we can expect to see any of the IUPAC letters representing ambiguity codes. The IUPAC ambiguity codes are the following: 
* N: any nucleotide
* R: a purine (A or G)
* Y: a pyrimidine (C or T)
* S: G or C
* W: A or T
* K: G or T
* B: not A (C, G, or T)
* H: not G (A, C, or T)
* D: not C (A, G, or T)
* V: not T (A, C, or G)

## Assembly Evaluation
### 12. What are the measures that we can use to summarize the quality of an assembly? Name and explain at least three.
Measures we can use to summarize the quality of an assembly are the number of contigs, total length of the assembly, N50 and L50, and GC content. 

* N50: The contig length so that at least 50% of the total assembly length is in contigs. 
* L50: The number of contigs required to reach the N50 value.
* GC-content: The percentage of guanine and cytosine bases in the genome. 

### 13. How does your assembly compare with the reference assembly? What could have caused the differences?
As seen in the MUMmer report, [pacbio_vs_E745.report](https://github.com/majanettelbladt/Genome-Analysis/blob/main/analyses/DNA_analyses/02_genome_assembly/01_pacbio/mummer_output/pacbio_vs_E745.report),  my Canu assembly has a high coverage of the reference genome. Almost all assembled bases align with the reference, and the average identity is high (over 99.9%). A few structural differences were detected, including 2 relocations, 2 translocations, 484 indels, and 68 SNPs. These differences could be due to genetic variation between the samples, assembly errors, or biological factors such as mutations or plasmid variation.


<img src="https://github.com/majanettelbladt/Genome-Analysis/blob/main/analyses/DNA_analyses/02_genome_assembly/01_pacbio/mummer_output/pacbio_vs_E745.png?raw=true" width="600">

I also made a visual comparison in MUMmerplot between the assembly and the reference. The dot plot showed that two larger contigs aligned well with the reference genome, which implies that large portions of the genome were correctly assembled. However, my assembly had more fragmented regions, which could be due to sequencing depth, read length, read quality, or that the reference genome has been more carefully assembled and that complex and repetitive regions have been resolved. 


### 14. Do you think your assembly is better/worse than the public one? 
I believe my assembly is worse than the public reference genome since the public one has been carefully curated and is less fragmented. Although my project was carried out with an educational purpose and is not curated, the assembly seems to be quite similar to the reference. 

## Annotation

### 18. What is the difference between structural and functional annotation?
Structural annotation is the identification of the genome's physical elements, such as ORFs, genes, exons, introns, or the positions of genes. Functional annotation is the prediction or determination of the function of these elements, for example, what type of protein a gene codes for or how a gene affects biological processes. 

### 19.  What types of features are detected by the software? Would you trust the prediction of some features over others and why?
The annotation tool chosen in my project was Prokka. Prokka detects features such as CDS, rRNAs, tRNAs, signal peptides, and non-coding RNA. For identification, Prokka relies on external tools. It uses Prodigal when searching for gene identification and translation start site predictions. Prokka uses BLAST and HMMER for homology searches against curated databases. 

I would trust the predictions of tRNAs and rRNAs slightly more than those of hypothetical proteins and CDSs. rRNAs and tRNAs are often easier to identify since they are typically more conserved. The prediction of hypothetical proteins or CDSs can sometimes have weaker homology hits and could therefore be considered less reliable.

### 20. Why is it more difficult to do the functional annotation in eukaryotic genomes? 
Eukaryotic genomes are much larger than prokaryotic genomes and consist of more repetitive sequences, non-coding regions, and introns. Eukaryotic genomes also have a more complex structure that gives rise to alternative splicing, different isoforms, etc, and also more regulatory elements (often far away from the genes they regulate).  Additionally, eukaryotic genes are typically less conserved than prokaryotic ones, and homology–based function prediction can therefore be more difficult.  This makes functional annotation more computationally heavy. 


### 21. How can you evaluate the quality of the obtained functional annotation?

The quality of the functional annotation can be evaluated through tools such as BUSCO, that checks the number of properly annotated core genes. The annotations can also be evaluated by examining the sequence similarity to experimentally characterized proteins. Another way is to see if the functional annotation consists of many hypothetical proteins, which could indicate that the annotation has lower quality. Lastly, RNA-seq data can be used to validate gene prediction based on expression. 

## Homology Search
### 22. What available variants of Blast+ are out there and what type of query/database do they use? 
The available variants of Blast are blastn, blastp, blastx, tblastn, and tblastx. 
* blastn: compares nucleotide sequences to databases or among themselves. Databases used are nucleotide databases such as RefSeq RNA. 
* blastp: compares protein sequences to another protein sequence or to protein databases such as Swiss-Prot. 
* blastx: compares nucleotide query sequences that translates to six different possible protein sequences depending on ORFs against protein databases. 
* tblastn: searches for proteins in non-translated sequences. It compares the protein sequence to all possible translations of a DNA sequence. 

### 23. How relevant is the output format that you choose? 
The output format for BLAST is very relevant. There are in total 15 different formats. Some output formats, such as outfmt 0 and 1, are readable for humans.  Then, some formats are tabular and are suited for scripting and further downstream analysis. Some formats give out more detailed information about alignments, such as output formats 5 or 15.  

## Mapping
### 25. What are SAM files and what information can we find in them? How are BAM files different from SAM files and why do we always want to have BAM instead of SAM files?

Sequence Alignment Map (SAM) files store biological sequences aligned to reference sequences. They have a text-based format and consist of a header and alignment. The alignment section has 11 mandatory fields, such as the name of the query template and the reference sequence, mapping quality, the CIGAR string, etc. 

Binary Alignment Map (BAM) files are binary versions of the SAM files, and store the same data but in a compressed, binary representation. We prefer BAM files over SAM files since they require less storage. 

### 26. What percentage of your reads map back to your contigs? Why do you think that is? 
After the RNA mapping was completed, the SAMtools command `flagstat` was used to generate mapping statistics for the BAM files. Over 98% of the reads mapped back to the contigs. This high percentage indicates that the assembled PacBio genome provides good coverage in the transcribed regions and that the assembly is of high quality.

The full statistics of the RNA mapping can be found here: 
* [all_flagstat_BH.txt](https://github.com/majanettelbladt/Genome-Analysis/blob/main/analyses/RNA_analyses/02_RNA_mapping/mapped_RNA-seq_BH/all_flagstat_BH.txt)
* [all_flagstat_Serum.txt](https://github.com/majanettelbladt/Genome-Analysis/blob/main/analyses/RNA_analyses/02_RNA_mapping/mapped_RNA-seq_Serum/all_flagstat_Serum.txt)

### 27. What do you interpret from your read coverage differences across the genome?
For determining the read coverage, the SAMtools command `coverage` was used. Generally, the read coverage for the first contig is high, with 95-97% coverage. This indicates that this contig is well covered. For the smaller contigs, the coverage is somewhat lower (around 85-95%). The difference in read coverage across the genome mirrors the variation in gene expression since RNA-seq data is based on transcripts. Genes and regions with higher read coverage are likely more expressed, while those with lower read coverage can imply low expression. These differences in coverage can therefore provide insights into which genes are more active and less active in human serum compared to rich medium for E. Faecium. 

The full coverage statistics for each replicate can be seen below: 
* [ERR1797969_coverage.txt](https://github.com/majanettelbladt/Genome-Analysis/blob/main/analyses/RNA_analyses/02_RNA_mapping/mapped_RNA-seq_Serum/ERR1797969_coverage.txt)
* [ERR1797970_coverage.txt](https://github.com/majanettelbladt/Genome-Analysis/blob/main/analyses/RNA_analyses/02_RNA_mapping/mapped_RNA-seq_Serum/ERR1797970_coverage.txt)
* [ERR1797971_coverage.txt](https://github.com/majanettelbladt/Genome-Analysis/blob/main/analyses/RNA_analyses/02_RNA_mapping/mapped_RNA-seq_Serum/ERR1797971_coverage.txt)
* [ERR1797972_coverage.txt](https://github.com/majanettelbladt/Genome-Analysis/blob/main/analyses/RNA_analyses/02_RNA_mapping/mapped_RNA-seq_BH/ERR1797972_coverage.txt)
* [ERR1797973_coverage.txt](https://github.com/majanettelbladt/Genome-Analysis/blob/main/analyses/RNA_analyses/02_RNA_mapping/mapped_RNA-seq_BH/ERR1797973_coverage.txt)
* [ERR1797974_coverage.txt](https://github.com/majanettelbladt/Genome-Analysis/blob/main/analyses/RNA_analyses/02_RNA_mapping/mapped_RNA-seq_BH/ERR1797974_coverage.txt)

### 28. Do you see big differences between replicates? 
No, I do not see any big differences between the replicates as can be seen in the `coverage.txt` files listed above. 

## Read Counting
### 30. What is the distribution of the counts per gene (plot a histogram of read counts per gene)? Are most genes expressed? How many counts would indicate that a gene is expressed? 

The histogram below shows the distribution of read counts per gene. It was generated using Python, using the code [read_count_histogram.py](https://github.com/majanettelbladt/Genome-Analysis/blob/main/code/06_DE_analysis/read_count_histogram.py). The y-axis is scaled logarithmically and show the number of genes, and the x-axis plots the read count per gene. 

<img src="https://github.com/majanettelbladt/Genome-Analysis/blob/main/analyses/RNA_analyses/03_DE_analysis/01_HTseq/read_count_histogram.png?raw=true" width="800">

As seen in the histogram, most genes have relatively low expression levels, and only a few genes have very high counts. This is expected in RNA-Seq data, where many genes are expressed at lower levels under the given conditions.

In general, a read count greater than 10 is often used as a threshold to consider a gene as expressed. In this dataset, after combining all HTSeq count files, approximately 85% of genes have at least one mapped read, suggesting they are transcribed to some degree. About 53% of the genes have more than 10 reads, meaning that more than half of the genome is actively expressed. These statistics was derived from the Python script. 


### 31. If your expression results differ from those in the published article, why could it be?

This project identified 556 significantly differentially expressed genes (q < 0.001, |log2FC| > 1), which is shown in the [output file](https://github.com/majanettelbladt/Genome-Analysis/blob/main/code/06_DE_analysis/DEseq2.9949213.out) generated during the analysis. The original article identified 860 significant genes (q < 0.001, fold change > 2 < 0.5). Although the fold-change threshold corresponds, this difference might depend on the original study using different methods for steps such as data filtering and how they handled lowly expressed genes.

Many of the genes found most upregulated in human serum align with the results in the original study. Among the most upregulated genes in serum, a cluster of genes involved in purine biosynthesis was identified, such as _purD, purH, purM, purF, purL, purQ, purS_, and _purC_. These results align well with the findings in Zhang _et al_.'s study that found purD and purH as necessary for _E. Faecium_'s growth in human serum.

The article identified the gene _manY_2_ as necessary for the growth in serum, but this gene was not identified in this project as significantly differentially expressed.

### 32. How do the different samples and replicates cluster together?
The PCA plot below was generated using Python and the script [DESeq2_PCA.py](https://github.com/majanettelbladt/Genome-Analysis/blob/main/code/06_DE_analysis/DESeq2_PCA.py). 

<img src="https://github.com/majanettelbladt/Genome-Analysis/blob/main/analyses/RNA_analyses/03_DE_analysis/02_DESeq2/PCA_plot.png?raw=true" width="800">

As seen in the PCA plot, the replicates in rich medium are clustering close to each other. This implies that these replicates have good reproducibility and a small variation. The replicates in serum are however more spread out in PC2, where replicate 3 is very far away. All replicates in serum are, however, close to each other in the PC1 dimension. 

### 33. How did you sort your differential expression results? Why?
I sorted the results from the DE analysis based on adjusted p-value (padj). This was to prioritize those genes that are statistically significant and make sure no false discoveries are counted. To make sure the results are biologically relevant, I also made a log2 fold change for values greater than 1 or less than -1, which corresponds to at least double or half of the respective expression levels. 

### 34. Do you need a normalization step? What would you normalize against? Does DESeq do it?

A normalization step is necessary to compare the expression levels between samples with different sizes of libraries and sequencing depths. In this analysis, the normalization was made automatically by DESeq2 through calculations of size factors, where the expression level of each sample is adjusted relative to an average value of all samples. 




