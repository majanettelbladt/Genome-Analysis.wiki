The next step in this process is to align the RNA-Seq reads to the assembled genome to identify the expressed genes and their expression levels. RNA mapping is also an important step needed for performing Differential expression. 

## _Indexing of the genome using SAMtools_
_The RNA-Seq reads are aligned to pacbio_annotation.fna, the file containing the annotated and assembled PacBio genome. However, before mapping, the genome has to be indexed. The indexing is performed using the software SAMtools, which provides different methods for manipulating alignments. The SAMtools module was loaded on the Snowy cluster on UPPMAX, and the following command was executed for the indexing:_
_`samtools faidx pacbio_annotation.fna`_

The command `samtools faidx` creates an indexed file containing the positions for all sequences in the genome. This is required so that mapping tools can read specific sequences from the genome during the mapping. 

## Indexing of the genome using BWA
Before aligning the RNA-Seq reads, the assembled and annotated genome (pacbio_annotation.fna) must be indexed to perform an efficient read mapping. This was done using the BWA tool on the Snowy cluster at UPPMAX.

The indexing was performed with the following command:
`bwa index pacbio_annotation.fna`

This command generates several index files (.bwt, .pac, .ann, .amb, .sa) that allow BWA to quickly locate matching regions in the genome during the alignment process. 



## RNA Mapping using BWA
RNA mapping is performed using BWA (Burrows-Wheeler Aligner), a software for mapping reads to a reference genome. The RNA reads are mapped to the genome in two batches, once for the reads expressed in human serum and once for the reads expressed in rich medium. 

