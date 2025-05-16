## Annotation using Prokka
This project uses the software Prokka to annotate the assembly. Prokka combines structural and functional annotation for the identification and prediction of the features of a genome sequence. 

Prokka was run using the following script: [01_prokka_annotation.sh](https://github.com/majanettelbladt/Genome-Analysis/blob/main/code/03_Annotation/01_prokka_annotation.sh). 

Prokka uses bacterial annotation as default, but as seen in the script, the crucial parameters are:
* **genus Enterococcus** 
* **species faecium**

There are many different output files from Prokka, including a GFF file for the complete annotation, a faa file for further analysis or BLAST, and a tsv file for information about all genes. The txt-file [pacbio_annotation.txt](https://github.com/majanettelbladt/Genome-Analysis/blob/main/analyses/DNA_analyses/03_structural_annotation/prokka_output/pacbio_annotation.txt) provides a summary of the annotation. As seen, Prokka identified 3118 protein-coding sequences along with 18 rRNAs, 70 tRNAs and one tmRNAs. 

## Synteny Comparison using ACT
A synteny comparison was performed between the assembled PacBio genome and the reference genome. The comparison was made using ACT (Artemis Comparison Tool), which investigates similarities and differences between genomes. ACT takes three input files: the reference genome, the query genome and a comparison file generated using blastn or nucmer. 

### BLAST-based Comparison File
The comparison file containing the alignment data between the genomes was created in blastn using the following commands: 
* `makeblastdb -in reference_E745.fasta -dbtype nucl -out reference_E745_db`
* `blastn -query pacbio_assembly.contigs.fasta -db reference_E745_db -outfmt 6 -out comparison_file.blast`

The first command creates the BLAST database for the reference genome, and the second executes the BLASTn-search to create the comparison file in the output format 6. 

### Visualisation in ACT
ACT started through the UPPMAX system, and the files were loaded into ACT for visualisation. Figure 3 shows a print screen of the output.: 

![act_output](https://github.com/user-attachments/assets/c91a5cca-3cdb-4df0-8ab2-c8c4dcc9ccdf)

**Figure 3: ACT synteny plot between the PacBio assembly and the reference genome**

As seen in figure 3, two large blocks dominate the alignment (both are red, but one of them is selected and is therefore yellow). The red color indicates good matches, and these blocks represent two large contigs that are highly similar and aligned in the same direction (forward matches).

Although the sequence identity is high for these contigs, with a percent identity of 99%, the blocks overlap in a criss-cross fashion, indicating that the order of these regions differs between the genomes. The contigs are rearranged, possibly due to a different contig assembly order or structural reshuffling in the genome. The rearrangement is purely positional, not directional, which is a key distinction when interpreting synteny.

