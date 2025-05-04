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





