## PacBio Genome Assembly
A _de novo_ assembly of PacBio reads was performed using Canu, a software specially adapted for long-read sequencing data from PacBio or Oxford Nanopore. The analysis was executed as a batch job on the UPPMAX Snowy cluster. 
Canu performs three steps by default: 
1. **Correction** of errors in the raw long reads based on read overlaps. 
2. **Trimming** of low-quality sequences
3. **Assembly** of the reads into contigs. 

As seen in the script _canu_pacbio_assembly_script.sh_, Canu was run using the following parameters: 
* genomeSize=3m: Estimated genome size of _E. Faecium_ [(Xiang Qin et al. 2012)](https://pmc.ncbi.nlm.nih.gov/articles/PMC3433357/)
* pacbio-raw $INPUT_DIR/*.fastq.gz: Specifying the input as raw PacBio data. 

The output file _pacbio_assembly.contigs.fasta_ contains the contigs of the assembly process, and the file _pacbio_assembly.report_ presents a process summary. 

## QUAST Evaluation of PacBio Assembly
The quality of the PacBio assembly was evaluated using QUAST. QUAST generates statistics such as the following:
* Number of contigs: The total number of assembled contigs. 
* Total length: The total length of all contigs in base pairs. 
* N50: The contig length at which 50% of the total assembly length is in contigs or longer.  
* L50: The number of contigs required to reach the N50 value. 
* GC-content: The percentage of guanine and cytosine bases in the genome. 

QUAST was run on a working node in the UPPMAX cluster Snowy by loading Quast version 5.0.2 and running it directly on the assembly file using the following command: 

`python /sw/bioinfo/quast/5.0.2/snowy/bin/quast.py pacbio_assembly.contigs.fasta -o quast_output`

The output file _report.pfd_ lists the result of the quality evaluation. Based on the results, the assembly consist of 9 contigs, each longer than 10,000 bp. The total length is 3.1 Mb, which is the expected size of the genome of E. Faecium.  The largest contig is 2763567 bp, which implies well-performed assembly since only one contig covers not only 50% but even 75% of the genome. Overall, these statistics suggest a good genome assembly. 

##_ Hybrid Assembly using SPAdes_
As an extra analysis, a hybrid _de novo_ assembly using SPAdes was made. SPAdes assembles short reads and then scaffolds them together using longer reads such as Nanopore or PacBio reads. 

The hybrid assembly provides an assembly of high quality that combines the strenghts of the Illumina reads with the strengths of Nanopore reads. The Illumina reads are short but provide a high accuracy while the Nanopore reads have lower accuracy but are helpful for resoving repeats. By combining these reads, a more complete and accurate assembly is made. 

The batch script for the SPAdes hybrid assembly can be found here: spades_nanopore_illumina_assembly_script.sh

## QUAST Evaluation of SPAdes Hybrid Assembly
A QUAST Evaluation of the SPAdes hybrid assembly was performed in the same way as for the PacBio assembly. The output file _..._ lists the result of the quality evaluation. Based on the results, the assembly consist of X contigs, each longer than X bp. 



