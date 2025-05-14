The paper used in this project was paper 3, Metabolic Roles of Uncultivated Bacterioplankton Lineages in the Northern Gulf of Mexico “Dead Zone”. 


Methods used in the project: 

FastQC 
Used for checking the quality of the sequencing. 

Trimmomatic
Used for trimming the rna reads so they get better quality


Megahit
Used to assemble the metagenome

Quast
Evaluates the assembly of the metagenome

Metabat
Used to do binning

CheckM
Evaluates the bins

Prokka
Used for annotation of the bins
Use bin 31, 2, 40, 13, 44, 22, 18, 15, 17, 8

GTDB-Tk 
Used for phylogenetic placement of the bins

HTseq 
Remove all rows with ## and look for cds only, also remove the nucleotide sequences at the bottom

Low read count because I only use a small amount of all my bins so many of the reads from the whole sequencing will not map to these bins that I've chosen but instead other bins that I didn't include because of low quality. 

why did we do this - to get knowledge about what organsims there were at the two different locations. 
