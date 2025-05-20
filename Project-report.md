The paper used in this project was paper 3, Metabolic Roles of Uncultivated Bacterioplankton Lineages in the Northern Gulf of Mexico “Dead Zone”. 

The aim of the project was to study the difference in bacteria and their expressions in two separate environments, one with low oxygen levels and one where hypoxia occurred. For this, there were two samples from each location which made four samples in total. The sequencing then gave paired end reads of both DNA and RNA. These reads were then used for the analysis which was performed in Uppmax.  

The first software that was used was FastQC. This program was utilized for checking the quality of the reads, both the DNA and RNA ones. To summarize the reuslt of the evaluation for all the sequences from RNA as well as DNA, MultiQC was run. This program takes multiple FastQC reports and summarizes the results in one report, thus making it easier to read. FastQC takes fastqc.gz files as input (which are raw sequencing files) and bases the result on adapter contamiantion, sequencing quality, GC content, duplicate reads, sequence length distribution and overrepresented sequences.  

Looking at the report from MultiQC, it can be seen that  the quality of the DNA reads are good, which should be the case since they were already pretrimmed to save some time. The RNA reads however, were of poorer quality and therefore in need of trimming. The MultiQC report of RNA shows that the reads are contaminated with adapters and some of the sequencing towards the 3' end was not good either. Therefore the next software used was trimmomatic to trim the RNA reads. 

![image](https://github.com/user-attachments/assets/80e276e2-5f5b-4e57-84bc-589352c6d678)
Figure 1. 

![image](https://github.com/user-attachments/assets/0118c8f5-2883-4986-b776-049042d99bc1)
Figure 2.

![image](https://github.com/user-attachments/assets/028be883-99c6-4bd7-b710-a57498bfbabe) 
Figure 3. 

After using trimmomatic, the quality of the trimmed RNA reads were once again checked with FastQC. This time, it could be seen that the quality had been drastically improved and the reads could be used for the rest of the analysis. The quality of the reads improve after trimmomatic since the adapters and bad parts of the sequencing are removed. 

![image](https://github.com/user-attachments/assets/e118a677-64d9-40d3-b4fd-c1e167105a1b)
Figure 4. 


The next step was to assemble the metagenome. This was done using Megahit. The assembly was then evaluated with the software Quast. The reuslts from quast showed that the assembly was of quite good quality. The GC content was 41.83% which is quite normal for bacteria.  

![image](https://github.com/user-attachments/assets/e161eef1-da6c-4297-af43-5d3e8f40553c)


After that it was time to map the DNA reads to the metagenome with BWA as the result was used when binning to be able to generate the depth file and make the bin be of better quality. 

Then it was time for binning with Metabat. After the bins were created, they were evaluated with CheckM. This generated a table where it was possible to see the completeness and contamiantion of each bin. From this table, the bins with a contamination of less than five percent and a completeness over 70 percent were chosen. This resulted in ten bins being appropriate for further analysis. These were bin 2, 8, 13, 15, 17, 18, 22, 31, 40 and 44. 

![image](https://github.com/user-attachments/assets/b8ce31f9-543b-40f7-a1ad-11496742fdc3)


After the bins had been evaluated, it was time to run prokka for annotation of the bins. The result was then used for HTseq where the .gff files that Prokka generated were used to align the reads to the bins. 

GTDB-Tk 
Used for phylogenetic placement of the bins

HTseq 
Remove all rows with ## and look for cds only, also remove the nucleotide sequences at the bottom

![bin_2_top20_readcounts](https://github.com/user-attachments/assets/70b2ebe2-f038-4591-8f4a-b29404dac871)
![bin_8_top20_readcounts](https://github.com/user-attachments/assets/6daf64ac-2228-4e8c-b505-6d94e9c3e438)
![bin_13_top20_readcounts](https://github.com/user-attachments/assets/0b1a1d2f-d6af-4481-b75d-69303ba20315)
![bin_15_top20_readcounts](https://github.com/user-attachments/assets/2c1a7cb5-24ff-4d19-a3fa-dfa29bfcb8af)
![bin_17_top20_readcounts](https://github.com/user-attachments/assets/c84b0f31-deb1-4234-9a45-0da98b3d6da3)
![bin_18_top20_readcounts](https://github.com/user-attachments/assets/4c529587-2807-4f18-8c88-d83062c162cf)
![bin_22_top20_readcounts](https://github.com/user-attachments/assets/e6c7a28b-f763-4f29-9059-40bfd37a995a)
![bin_31_top20_readcounts](https://github.com/user-attachments/assets/0a1a24a9-4778-493f-8fac-b2eb07a53635)
![bin_40_top20_readcounts](https://github.com/user-attachments/assets/99239f5f-63b8-41e5-a5ec-3d6ae12c9a05)
![bin_44_top20_readcounts](https://github.com/user-attachments/assets/30e11d67-5648-41bf-9de1-29e298f163f9)



Low read count because I only use a small amount of all my bins so many of the reads from the whole sequencing will not map to these bins that I've chosen but in
stead other bins that I didn't include because of low quality. 



why did we do this - to get knowledge about what organsims there were at the two different locations. 
