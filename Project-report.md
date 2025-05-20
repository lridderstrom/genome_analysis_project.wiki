The paper used in this project was paper 3, Metabolic Roles of Uncultivated Bacterioplankton Lineages in the Northern Gulf of Mexico “Dead Zone”. 

The aim of the project was to study the difference in bacteria and their expressions in two separate environments, one with low oxygen levels and one with normal levels of oxygen. For this, there were two samples from each location which made four samples in total. The sequencing then gave paired end reads of both DNA and RNA. These reads were then used for the analysis which was performed in Uppmax.  

The first software that was used was FastQC. This program is utilized for checking the quality of the reads, both DNA and RNA.  
Results:  

![image](https://github.com/user-attachments/assets/80e276e2-5f5b-4e57-84bc-589352c6d678)


![image](https://github.com/user-attachments/assets/0118c8f5-2883-4986-b776-049042d99bc1)


It can be seen that the quality of the DNA reads are good, which should be the case since they were already pretrimmed to save some time. The RNA reads however, were of poorer quality and therefore in need of trimming. It can be seen that the RNA reads still have adapters left and some of the sequencing was not good either. Therefore the next software used was trimmomatic to trim the RNA reads.  

After using trimmomatic, the quality of the trimmed RNA reads were once again checked with FastQC. This time, it could be seen that the quality had been drastically improved and the reads could be used for the rest of the analysis. The quality of the reads improve after trimmomatic since the adapters and bad parts of the sequencing are removed. 

![image](https://github.com/user-attachments/assets/e118a677-64d9-40d3-b4fd-c1e167105a1b)


The next step was to assemble the metagenome. This was done using Megahit. The assembly was then evaluated with the software Quast. The reuslts from quast showed that the assembly was of quite good quality. The GC content was 41.83% which is quite normal for bacteria.  

![image](https://github.com/user-attachments/assets/e161eef1-da6c-4297-af43-5d3e8f40553c)


After that it was time to map the DNA reads to the metagenome with BWA as the result was used when binning to be able to generate the depth file and make the bin be of better quality. 

Then it was time for binning with Metabat. 

![image](https://github.com/user-attachments/assets/b8ce31f9-543b-40f7-a1ad-11496742fdc3)


CheckM
Evaluates the bins

Prokka
Used for annotation of the bins
Use bin 31, 2, 40, 13, 44, 22, 18, 15, 17, 8

GTDB-Tk 
Used for phylogenetic placement of the bins

HTseq 
Remove all rows with ## and look for cds only, also remove the nucleotide sequences at the bottom

![image](https://github.com/user-attachments/assets/cbe746ff-7494-4142-812c-87ec90a82fc3)


Low read count because I only use a small amount of all my bins so many of the reads from the whole sequencing will not map to these bins that I've chosen but instead other bins that I didn't include because of low quality. 

![image](https://github.com/user-attachments/assets/5e9f93ef-2fbc-4b67-afb0-2f50909ac953)


why did we do this - to get knowledge about what organsims there were at the two different locations. 
