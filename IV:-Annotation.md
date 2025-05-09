This project uses the software Prokka to annotate the assembly. Prokka combines structural and functional annotation for the identification and prediction of the features of a genome sequence. 

## Annotation of the PacBio Assembly
Prokka was run using the following script: [01_prokka_annotation.sh](https://github.com/majanettelbladt/Genome-Analysis/blob/main/code/03_Annotation/01_prokka_annotation.sh). 

Prokka uses bacterial annotation as default, but as seen in the script, the crucial parameters are:
* **genus Enterococcus** 
* **species faecium**

There are many different output files from Prokka, including a gff-file for the complete annotation, a faa-file for further analysis or BLAST, and a tsv-file for information about all genes. The txt-file [pacbio_annotation.txt](https://github.com/majanettelbladt/Genome-Analysis/blob/main/analyses/DNA_analyses/03_structural_annotation/prokka_output/pacbio_annotation.txt) provides a summary of the annotation. As seen, Prokka identified 3118 protein-coding sequences along with 18 rRNAs, 70 tRNAs and one tmRNAs. 