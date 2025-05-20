1/ worked on project plan

2/4 worked on project plan

3/4 worked on project plan

7/4
Add softlinks: 

[liri5181@rackham2 raw_data]$ ln -s /proj/uppmax2025-3-3/Genome_Analysis/3_Thra                                                                                                     sh_2017/DNA_trimmed/SRR4342129_1.paired.trimmed.fastq.gz
[liri5181@rackham2 raw_data]$ ln -s /proj/uppmax2025-3-3/Genome_Analysis/3_Thra                                                                                                     sh_2017/DNA_trimmed/SRR4342129_2.paired.trimmed.fastq.gz
[liri5181@rackham2 raw_data]$ ln -s /proj/uppmax2025-3-3/Genome_Analysis/3_Thra                                                                                                     sh_2017/DNA_trimmed/SRR4342133_1.paired.trimmed.fastq.gz
[liri5181@rackham2 raw_data]$ ln -s /proj/uppmax2025-3-3/Genome_Analysis/3_Thra                                                                                                     sh_2017/DNA_trimmed/SRR4342133_2.paired.trimmed.fastq.gz

[liri5181@rackham2 raw_data]$ ln -s /proj/uppmax2025-3-3/Genome_Analysis/3_Thra                                                                                                     sh_2017/RNA_untrimmed/SRR4342137.1.fastq.gz
[liri5181@rackham2 raw_data]$ ln -s /proj/uppmax2025-3-3/Genome_Analysis/3_Thra                                                                                                     sh_2017/RNA_untrimmed/SRR4342137.2.fastq.gz
[liri5181@rackham2 raw_data]$ ln -s /proj/uppmax2025-3-3/Genome_Analysis/3_Thra                                                                                                     sh_2017/RNA_untrimmed/SRR4342139.1.fastq.gz
[liri5181@rackham2 raw_data]$ ln -s /proj/uppmax2025-3-3/Genome_Analysis/3_Thra                                                                                                     sh_2017/RNA_untrimmed/SRR4342139.2.fastq.gz

Run quality check on raw RNA data and pretrimmed DNA data:
Bash command: Does analysis on all files named fastq.gz 
[liri5181@s7 raw_data]$ fastqc *.fastq.gz

created a file containing a summary of the analyses with MultiQC

Bash command: $ multiqc . 

Trimmed the RNA data with trimmomatic (see code folder)
sbatch /home/liri5181/genome_analysis_project/code/trimming_script.sh

8/4
Evaluated results from trimmed RNA data

bash command: fastqc *_trimmed.fastq.gz
 
multiqc .

10/4 performed metagenome assembly
[liri5181@rackham2 raw_data]$ sbatch /home/liri5181/genome_analysis_project/code/metagenome_assembly_code.sh
Read length = 50-101 bases => k list = 45,65,85,105,125

22/4 performed quast evaluation on metagenome assembly
sbatch quast.sh

25/4 performed mapping of DNA reads to metagenome 
sbatch map_dna.sh

4/5 performed binning 
sbatch binning.sh

Rename bins from . to _:
[liri5181@rackham2 bins_metabat]$ for f in bins.*.fa; do   newname=$(echo "$f" | sed 's/bins\./bin_/');   if [ "$f" != "$newname" ]; then     mv "$f" "$newname";   fi; done

Create local database of checkm:

[liri5181@rackham2 bins_metabat]$ cd
[liri5181@rackham2 ~]$ cd genome_analysis_project/
[liri5181@rackham2 genome_analysis_project]$ mkdir CheckM_data
[liri5181@rackham2 genome_analysis_project]$ cd CheckM_data/
[liri5181@rackham2 CheckM_data]$ module load bioinfo-tools CheckM/1.1.3
pplacer/1.1.alpha19 : Several complimentary python scripts are available, do 'module help pplacer/1.1.alpha19' for more information
To set up a CheckM data directory, see 'module help CheckM/1.1.3'
[liri5181@rackham2 CheckM_data]$ mkdir 2015_01_16
[liri5181@rackham2 CheckM_data]$ cd 2015_01_16/
[liri5181@rackham2 2015_01_16]$ cd ..
[liri5181@rackham2 CheckM_data]$ cp -av $CHECKM_DATA/checkm_data_2015_01_16.tar.gz .
‘/sw/bioinfo/CheckM/data/checkm_data_2015_01_16.tar.gz’ -> ‘./checkm_data_2015_01_16.tar.gz’
[liri5181@rackham2 CheckM_data]$ cd 2015_01_16/
[liri5181@rackham2 2015_01_16]$ tar xzf ../checkm_data_2015_01_16.tar.gz
[liri5181@rackham2 2015_01_16]$ checkm data setRoot $PWD
It seems that the CheckM data folder has not been set yet or has been removed. Please run 'checkm data setRoot'.

Path [/home/liri5181/.checkm] does not exist so I will attempt to create it
Path [/home/liri5181/.checkm] has been created and you have permission to write to this folder.
(re) creating manifest file (please be patient).
[2025-05-04 12:43:42] INFO: CheckM v1.1.3
[2025-05-04 12:43:42] INFO: checkm data setRoot /home/liri5181/genome_analysis_project/CheckM_data/2015_01_16
[2025-05-04 12:43:42] INFO: [CheckM - data] Check for database updates. [setRoot]

Path [/home/liri5181/genome_analysis_project/CheckM_data/2015_01_16] exists and you have permission to write to this folder.
(re) creating manifest file (please be patient).

Path [/home/liri5181/genome_analysis_project/CheckM_data/2015_01_16] exists and you have permission to write to this folder.
(re) creating manifest file (please be patient).

Run checkM:
sbatch CheckM_script.sh

9/5 run prokka
sbatch run_prokka.sh

run bwa alignment
sbatch map_rna_reads.sh

12/5 
clean .gff files to be able to run htseq:

[liri5181@rackham1 genome_analysis_project]$ for GFF in /home/liri5181/genome_analysis_project/analyses/dna/04_annotation/prokka_output/*/*.gff; do
>   CLEANED="${GFF%.gff}_clean.gff"
>   grep -v '^#' "$GFF" > "$CLEANED"
> done

run htseq
sbatch run_htseq.sh

14/5
clean files from dna sequence: 

[liri5181@rackham2 bin_8]$ sed '/^>k/,$d' bin_8_clean.gff > bin_8_new_clean.gff

run htseq 
sbatch run_htseq.sh

run GTDB-Tk
sbatch run_gtdbtk.sh

20/5
Sorted result from HTseq to show the genes with the highest read counts
 for f in *_counts.txt; do
>   { grep -v '^__' "$f" | sort -k2,2nr; grep '^__' "$f"; } > "${f%.txt}_sorted.txt"
> done











