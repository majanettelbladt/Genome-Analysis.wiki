## PacBio Genome Assembly
A _de novo_ assembly of PacBio reads was performed using Canu, a software specially adapted for long-read sequencing data from PacBio or Oxford Nanopore. The analysis was executed as a batch job on the UPPMAX Snowy cluster. 
Canu performs three steps by default: 
1. **Correction** of errors in the raw long reads based on read overlaps. 
2. **Trimming** of low-quality sequences.
3. **Assembly** of the reads into contigs. 

As seen in the script [01_canu_pacbio_assembly.sh](https://github.com/majanettelbladt/Genome-Analysis/blob/main/code/02_Genome_Assembly/01_canu_pacbio_assembly.sh), Canu was run using the following parameters: 
* **genomeSize=3m**: Estimated genome size of _E. Faecium_ [(Xiang Qin et al. 2012)](https://pmc.ncbi.nlm.nih.gov/articles/PMC3433357/)
* **pacbio-raw $INPUT_DIR/*.fastq.g**z: Specifying the input as raw PacBio data. 

The output file `pacbio_assembly.contigs.fasta` contains the contigs of the assembly process.

## QUAST Evaluation of PacBio Assembly
The quality of the PacBio assembly was evaluated using QUAST. QUAST generates statistics such as:
* **Number of contigs:** The total number of assembled contigs. 
* **Total length**: The total length of all contigs in base pairs. 
* **N50**: The contig length at which 50% of the total assembly length is in contigs or longer.  
* **L50**: The number of contigs required to reach the N50 value. 
* **GC-content**: The percentage of guanine and cytosine bases in the genome. 

QUAST was run on a working node in the UPPMAX cluster Snowy by loading Quast version 5.0.2 and then using the following command: 

`python /sw/bioinfo/quast/5.0.2/snowy/bin/quast.py pacbio_assembly.contigs.fasta -o quast_output`

The output file [pacbio_assembly_report.pdf](https://github.com/majanettelbladt/Genome-Analysis/blob/main/analyses/DNA_analyses/02_genome_assembly/01_pacbio/quast_output/main_reports/pacbio_assembly_report.pdf) lists the result of the quality evaluation. Based on the results, the assembly consist of 9 contigs, each longer than 10,000 bp. The total length is 3.1 Mb, the expected size of the genome of _E. Faecium_.  The largest contig is 2,763,567 bp, which implies a well-performed assembly since one contig covers not only 50% but even 75% of the genome. Overall, these statistics suggest a good genome assembly. 

## Hybrid Assembly using SPAdes (Extra Analysis)
As an extra analysis, a hybrid _de novo_ assembly using SPAdes was performed. SPAdes assemble short reads and then scaffold them together using longer reads such as Nanopore or PacBio reads. 

The hybrid assembly provides a high-quality assembly combining the strengths of Illumina reads with the strengths of Nanopore reads. The Illumina reads are short but provide high accuracy, while the Nanopore reads have lower accuracy but help resolve repeats. 

The batch script for the SPAdes hybrid assembly can be found here: [02_spades_hybrid_assembly.sh](https://github.com/majanettelbladt/Genome-Analysis/blob/main/code/02_Genome_Assembly/02_spades_hybrid_assembly.sh)

## QUAST Evaluation of SPAdes Hybrid Assembly
A QUAST Evaluation of the SPAdes hybrid assembly was performed in the same way as for the PacBio assembly. The output file [hybrid_assembly_report.pdf](https://github.com/majanettelbladt/Genome-Analysis/blob/main/analyses/DNA_analyses/02_genome_assembly/02_nanopore_illumina/quast_output/hybrid_assembly_report.pdf) lists the result of the quality evaluation. The hybrid assembly consist of 108 contigs, with 16 contigs larger than 1000 bp and 7 over 50,000 bp. The largest contig is 1,184,553 bp, and the total assembly length is 3,130,588 bp. The N50 value is 842,521 bp, and the L50 value is 2, indicating a relatively high level of continuity.

### Comparison of quality between PacBio and hybrid assembly
Overall, the hybrid assembly has acceptable quality. However, compared to the PacBio assembly, the hybrid assembly has more contigs with shorter contig lengths. The PacBio statistics suggest that the PacBio assembly is more continuous and less fragmented. As a result, the PacBio assembly will be used in further analyses. 

## Assembly Evaluation using MUMmerplot and MUMmer(Extra Analysis)

### MUMmerplot evaluation
As an additional evaluation, MUMmerplot aligned the PacBio assembly with a complete reference genome. The analysis provides an alignment dot-plot comparing the assemblies and helps to visually inspect how well the _de novo_ assembly aligns with a reference genome. 

The reference genome used was downloaded from NCBI using the following commands:
`wget https://ftp.ncbi.nlm.nih.gov/genomes/all/GCF/001/750/885/GCF_001750885.1_ASM175088v1/GCF_001750885.1_ASM175088v1_genomic.fna.gz
gunzip GCF_001750885.1_ASM175088v1_genomic.fna.gz
mv GCF_001750885.1_ASM175088v1_genomic.fna reference_E745.fasta`

MUMmerplot was executed using the following script: [03_mummerplot_evaluation.sh](https://github.com/majanettelbladt/Genome-Analysis/blob/main/code/02_Genome_Assembly/03_mummerplot_evaluation.sh)

The output from MUMmerplot is the following dot plot: 

<img src="https://github.com/majanettelbladt/Genome-Analysis/blob/main/analyses/DNA_analyses/02_genome_assembly/01_pacbio/mummer_output/pacbio_vs_E745.png?raw=true" width="600">

In the plot above, two clear red diagonals are present, implying that two large contigs from the PacBio assembly align well with the reference genome. The fact that both diagonals run in the same direction suggests that these sequences are in the same orientation as the reference genome. The blue dots represent small alignments, such as short fragments, small contigs, or repetitive elements.

In the upper right corner of the plot, a cluster of red lines and blue dots is present, implying that many small contigs from the assembly align to a specific region of the reference. This cluster could be due to repetitive sequences in the reference genome, or it may reflect a fragmented or poorly resolved region in the assembly.

### MUMmer evaluation
Furthermore, the MUMmer tool dnadiff was used for comparing the PacBio assembly to the reference genome. The dnadiff tool analyzes differences and similarities between the sequences and generates a report of the conclusions. 

dnadiff was executed on the working node snowy on UPPMAX using the following command in the terminal: 
`dnadiff -p pacbio_vs_E745 /home/mane9823/Genome-Analysis/analyses/DNA_analyses/02_genome_assembly/01_pacbio/assembly_results/pacbio_assembly.contigs.fasta /home/mane9823/Genome-Analysis/data/reference_data/reference_E745.fasta`

The report pacbio_vs_E745.report can be found here:
* [pacbio_vs_E745.report](https://github.com/majanettelbladt/Genome-Analysis/blob/main/analyses/DNA_analyses/02_genome_assembly/01_pacbio/mummer_output/pacbio_vs_E745.report)

As seen in the MUMmer dnadiff report, the Canu assembly has a high coverage of the reference genome. Almost all assembled bases align with the reference, and the average identity is high (over 99.9%). A few structural differences were detected, including 2 relocations, 2 translocations, 484 indels, as well as 68 SNPs. These differences could be due to genetic variation between the samples, assembly errors, or biological factors such as mutations or plasmid variation.
