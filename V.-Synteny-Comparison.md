## Synteny Comparison using ACT

A synteny comparison was made between the assembled PacBio genome and the reference genome downloaded earlier in the project. The comparison was made using ACT (Artemis Comparison Tool), which investigates similarities and differences between genomes.  
ACT takes three input files; the reference genome, the query genome and a comparison file generated using blastn or nucmer. 

I began by creating the comparison file containing the alignment data between the genomes using blastn. I ran ACT on the UPPMAX system and loaded the three files into ACT for visualisation. 

Conserved regions appeared as colored blocks linking the sequences, allowing me to detect syntenic regions, inversions, insertions, deletions, and other structural variations. This visualization helped to interpret genome rearrangements and supported further comparative genomic analyses.

