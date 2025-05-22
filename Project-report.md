The paper used in this project was paper 3, Metabolic Roles of Uncultivated Bacterioplankton Lineages in the Northern Gulf of Mexico “Dead Zone”. 

The aim of the project was to study the difference in bacteria and their expressions in two separate environments, one with low oxygen levels and one where hypoxia occurred. For this, there were two samples from each location which made four samples in total. The sequencing then gave paired end reads of both DNA and RNA. These reads were then used for the analysis which was performed in Uppmax.  

The first software that was used was FastQC. This program was utilized for checking the quality of the reads, both the DNA and RNA ones. To summarize the reuslt of the evaluation for all the sequences from RNA as well as DNA, MultiQC was run. This program takes multiple FastQC reports and summarizes the results in one report, thus making it easier to read. FastQC takes fastqc.gz files as input (which are raw sequencing files) and bases the result on adapter contamination, sequencing quality, GC content, duplicate reads, sequence length distribution and overrepresented sequences.  

Looking at the report from MultiQC (see figure 1), it can be seen that  the quality of the DNA reads are good, which should be the case since they were already pretrimmed to save some computational time. The RNA reads however (see figure 2), were of poorer quality and therefore in need of trimming. The MultiQC report of RNA shows that the reads were contaminated with adapters and some of the sequencing towards the 3' end were not good either. 

There was also an interesting observation made during the quality evaluation. As mentioned before, FastQC assesses the quality based on GC content. This graph would under ordinary circumstances be normally distributed but looking at the result from the MultiQC report (see figure 3) it can be seen that there are two peaks instead of one. This is most likely because we do not have an ordinary genome, but a metagenome. Metagenomes contain genes from multiple species and therefore, the GC content will also differ, thus leading to a not normally distributed curve.   

![image](https://github.com/user-attachments/assets/80e276e2-5f5b-4e57-84bc-589352c6d678)
Figure 1. MultiQC report of the mean quality for the DNA reads. 

![image](https://github.com/user-attachments/assets/0118c8f5-2883-4986-b776-049042d99bc1)
Figure 2. MultiQC report of the mean quality for the RNA reads before trimming.

![image](https://github.com/user-attachments/assets/028be883-99c6-4bd7-b710-a57498bfbabe) 
Figure 3. MultiQC report of GC content for the DNA reads. 

Following the quality evaluation of the reads, since the RNA sequencing showed lower quality, the reads had to be trimmed. This was executed with Trimmomatic. Trimmomatic is used for trimming adapters and low quality bases in the seqeuncing. It uses the ILLUMINACLIP parameter with the Illumina adapter file to remove the adapters and the SLIDINGWINDOW parameter to remove bases of low quality. The sliding window used in this project was 4:15 which means that Trimmomatic removes the bases where the average quality is lower than 15 in a window of four bases.  

After using Trimmomatic, the quality of the trimmed RNA reads were once again checked with FastQC (see figure 4). This time, it could be seen that the quality had been drastically improved and the reads could be used for the rest of the analysis. This is because Trimmomatic removes the adapters, leaving no contamination left as well as it removes bad bases in the sequencing as mentioned before.  

![image](https://github.com/user-attachments/assets/e118a677-64d9-40d3-b4fd-c1e167105a1b)
Figure 4. MultiQC report of the mean quality for the RNA reads after trimming them. 


The next step was to assemble the metagenome and this was done using the software Megahit. Megahit asssembles DNA reads into longer continuous sequences, so called contigs from metagenomic data. It finds overlapping sequences and joins them, thus forming these contigs. In this project, Megahit is a good software to use since we want to assemble a metagenome and we do not have any reference genome. 

After the metagenome had been assembled, it was evaluated with the software QUAST. QUAST checks the quality based on number of contigs, total length, how long the largest contig is, N50, GC content and number of missassemblies. With N50 means the length of which 50 percent of the genome is covered by contigs of that length or longer. The result is then summarized in a report.   

Looking at the results from quast showed that the assembly was of quite good quality (see figure 5). The total length of assembled sequences over 1000 base pairs (bp) was around 134 Mb and the largest contig was 439 576 bp long. N50 was 2540 bp which is quite short but also relatively normal when it comes to metagenomes since there are so many different species so the sample becomes very complex. The GC content was 48.41% which is also quite normal for bacteria and indicated that the assembly was not dominated by noise.   

![image](https://github.com/user-attachments/assets/d119dbf7-9936-45d1-9b74-387712f2e2d2)
Figure 5. Report of results from QUAST. 

After the quality assessment of the assembly using QUAST, it was time to map the DNA reads to the metagenome with BWA. This was done since it gives information about the coverage for each contig which is very important when binning. The coverage makes it easier for Metabat to tell which contigs that have the same origin since if the coverage is similar for two samples across different samples, it is very likely that those contigs belong to the same organism. The result from BWA was also used to generate the depth file which calculates the coverage and thus make the bin be of better quality.  

When that step was done it was time for binning with Metabat. After the bins were created, they were evaluated with CheckM. CheckM calculates the completeness and contamination of each bin and makes the evaluation based on those numbers. For a good bin, you want as high completeness as possible and a low contamination percentage. Running CheckM on the bins generated a table (see figure 6) where it was possible to see the completeness and contamiantion of each bin. From this table, the bins with a contamination of less than five percent and a completeness over 70 percent were chosen. This resulted in ten bins being appropriate for further analysis. These were bin 2, 8, 13, 15, 17, 18, 22, 31, 40 and 44. 

![image](https://github.com/user-attachments/assets/b8ce31f9-543b-40f7-a1ad-11496742fdc3)
Figure 6. Table of results from CheckM. 


After the bins had been evaluated and some of them chosen to analyse further, it was time to run Prokka for annotation of these bins. Prokka is a software that identifies the coding sequences (CDS), i.e. the genes, in the metagenome. It also predicts the function of these genes based on similarities to other proteins from known databases such as UniProt. Furthermore, it also annotates genes that make RNA, such as tRNA and rRNA. Figure 7 is an example of how an output from Prokka looks. The file that is shown is a sliver of the .gff file from bin 44. Here we can see that the program has annotated each gene and also tried to predict its function. 

![image](https://github.com/user-attachments/assets/770aa07d-3b7f-41cb-8cad-4ab8267407e8)
Figure 7. Part of the .gff file from bin 44. 

When the annotation with Prokka had been performed, BWA was run again but this time the intention was to map the RNA reads to the bins. This was done to find which reads belonged to which bin and thus, which organism the read originated from.    

The results from Prokka and BWA (where the RNA reads were mapped) were then used when running HTseq. HTseq was run to count the number of reads that were aligned to each gene in the different bins. HTseq uses the .gff files from Prokka and the bam files from BWA and iterates through each bin, looking for an overlap between a read and a gene. If it finds an overlap, it adds plus one to the count for that gene. This way, the result will be a file for each bin where each gene has a count on how many reads that were mapped to that specific gene and this is very useful when performing an expression analysis. To get HTseq to work, all rows that started with ## had to be removed as well as the nucleotide sequence at the bottom of each .gff file since HTseq assumes that the file contains nine columns and will not work otherwise.   

To get a phylogenetic placement of the bins GTDB-Tk was used. A phylogenetic placement is done to tell which organisms the bins contain. When doing the placement, it will also say what lineages the organsims have. This way, it is possible to know which domain, phylum, class, order, family, genus and species a bin belongs to. GTDB-Tk is a good program to use for this since it generates a phylogenetic tree with the bins while also naming the taxonomy for each bin. It does this by finding so called marker genes. These genes are highly conserved and exist in most bacteria. Because of this, they can give a good indication on which lineage the organism belongs to. The software also compares the marker genes to the Genome Taxonomy Database (thereby GTDB) which is a phylogeny-based taxonomy to place the bins correctly on the tree. Table 1 shows the result from GTDB-Tk with each bin having been placed in their own taxonomy. Looking at the results, it can be seen that some of the bins do not have any data in the species column. This might be due to there not being any matches against the reference in GTDB or it might be a new species that does not have a reference yet. The latter is quite likely when working with metagenomes from samples taken from different environments since many of the organisms in those samples have yet to be cultivated.  

| Bin     | Domain       | Phylum            | Class             | Order             | Family           | Genus         | Species                    |
|---------|--------------|-------------------|-------------------|-------------------|------------------|---------------|----------------------------|
| bin_2   | d__Bacteria  | p__Planctomycetota| c__Planctomycetia | o__Pirellulales   | f__UBA1268       | g__QWPN01     | s__QWPN01 sp027592945      |
| bin_8   | d__Bacteria  | p__Actinomycetota | c__Actinomycetes  | o__S36-B12        | f__GCA-2699445   | g__GCA-2699445|     N/A                       |
| bin_13  | d__Bacteria  | p__Actinomycetota | c__Acidimicrobiia | o__Acidimicrobiales| f__Ilumatobacteraceae | g__Ilumatobacter_A |         N/A             |
| bin_15  | d__Bacteria  | p__Marinisomatota | c__UBA8477        | o__UBA8477        | f__JABMPR01      | g__JABMPR01   |           N/A                 |
| bin_17  | d__Bacteria  | p__Planctomycetota| c__Planctomycetia | o__Pirellulales   | f__UBA1268       | g__UBA1268    | s__UBA1268 sp009922585     |
| bin_18  | d__Bacteria  | p__Marinisomatota | c__Marinisomatia  | o__Marinisomatales| f__TCS55         | g__TCS55      | s__TCS55 sp001577025       |
| bin_22  | d__Bacteria  | p__Nitrospinota   | c__Nitrospinia    | o__Nitrospinales  | f__VA-1          | g__Nitrohelix|           N/A                 |
| bin_31  | d__Bacteria  | p__Marinisomatota | c__Marinisomatia  | o__Marinisomatales| f__TCS55         | g__UBA2126    |          N/A                  |
| bin_40  | d__Bacteria  | p__Pseudomonadota | c__Gammaproteobacteria | o__Chromatiales | f__Sedimenticolaceae | g__VMDJ01 |        N/A                    |
| bin_44  | d__Bacteria  | p__Actinomycetota | c__Acidimicrobiia | o__Acidimicrobiales| f__UBA8592      | g__UBA8592    | s__UBA8592 sp002380145     |

Table 1. Table of taxonomic IDs for each bin that was of high enough quality to continue using for the rest of the analysis. 

After all the other steps in the project down to the phylogenetic placement had been completed, an expression analysis was done where the results from HTseq were plotted (see figures 8-17). For plotting the graphs, the output files from HTseq were sorted so that the genes with the highest read counts was placed first for each bin in both of the locations. Then, the top 20 genes from each bin in each location were turned into barplots, one graph per bin (see figures 8-17). 

As can be seen when looking at the barplots, the read count for each bin was quite low with the highest being around 600 reads to one gene in bin 44. This can be explained by the fact that only a fourth of all the bins were used for further analysis due to the remaining bins having too low quality to be accounted for. Therefore, it is most likely that many of the RNA reads did not map to the bins that were chosen but would have mapped to other bins that were not included in the analysis. In other words, most of the RNA reads belonged to other organisms that were excluded from the analysis since the bins were not good enough, thus leading to a lower read count over all.

![bin_2_top20_readcounts](https://github.com/user-attachments/assets/70b2ebe2-f038-4591-8f4a-b29404dac871)
Figure 8. Top 20 expressed genes in bin 2 from each location.

![bin_8_top20_readcounts](https://github.com/user-attachments/assets/6daf64ac-2228-4e8c-b505-6d94e9c3e438)
Figure 9. Top 20 expressed genes in bin 8 from each location.

![bin_13_top20_readcounts](https://github.com/user-attachments/assets/0b1a1d2f-d6af-4481-b75d-69303ba20315)
Figure 10. Top 20 expressed genes in bin 13 from each location.

![bin_15_top20_readcounts](https://github.com/user-attachments/assets/2c1a7cb5-24ff-4d19-a3fa-dfa29bfcb8af)
Figure 11. Top 20 expressed genes in bin 15 from each location.

![bin_17_top20_readcounts](https://github.com/user-attachments/assets/c84b0f31-deb1-4234-9a45-0da98b3d6da3)
Figure 12. Top 20 expressed genes in bin 17 from each location.

![bin_18_top20_readcounts](https://github.com/user-attachments/assets/4c529587-2807-4f18-8c88-d83062c162cf)
Figure 13. Top 20 expressed genes in bin 18 from each location.

![bin_22_top20_readcounts](https://github.com/user-attachments/assets/e6c7a28b-f763-4f29-9059-40bfd37a995a)
Figure 14. Top 20 expressed genes in bin 22 from each location.

![bin_31_top20_readcounts](https://github.com/user-attachments/assets/0a1a24a9-4778-493f-8fac-b2eb07a53635)
Figure 15. Top 20 expressed genes in bin 31 from each location.

![bin_40_top20_readcounts](https://github.com/user-attachments/assets/99239f5f-63b8-41e5-a5ec-3d6ae12c9a05)
Figure 16. Top 20 expressed genes in bin 40 from each location.

![bin_44_top20_readcounts](https://github.com/user-attachments/assets/30e11d67-5648-41bf-9de1-29e298f163f9)
Figure 17. Top 20 expressed genes in bin 44 from each location.

When comparing the genes that are expressed in the hypoxic vs low oxygen environments, it can be seen that some of them are highly expressed in an organism (e.g. one bin) when it is exposed to hypoxia while they remain expressed on lower levels when the same species are in an environment where oxygen is present. This indicates that the gene has an important role when it comes to the survival of the organism in a hypoxic environment. For example, the gene KAMEPHO_02681 in bin 2 is very active when oxygen is not present which likely means that it codes for a function that plays a big part of the survival of the organism in a hypoxic environment. 

It can also be seen that some of the genes in the bins are only expressed in one of the locations. This indicates that those genes are active in the organism either during hypoxia and not in an oxygenated environment or vice versa, that they are expressed when there is oxygen present and inactive under hypoxic circumstances. Thus, we can draw the conclusion that the genes that are active only if the organism is in an oxygenless environment, are critical for the organism to be able to survive. On the opposite hand, the genes that are active only in aerobic environments, most likely need oxygen to be expressed.  

Bin 15 is interesting since it has almost no gene expression in a hypoxic environment. However, since the bin exists for both locations, it means that the organism still survives when there is no oxygen. What is most likely though is that the organism thrives the best when there is oxygen present and is dependent on oxygen for metabolic functions. This conclusion is probably also true for the other genes that are expressed only under aerobic circumstances.   

Some of the bins had genes that were expressed equally amounts in both environments. This indicates that those genes are coding for functions that are not dependent on oxygen but are critical for the survival of the organism regardless of whether it lives in an aerobic or hypoxic environment. These genes probably code for a basic cellular function such as DNA replication or something else that every organism needs. We are able to make this assumption since the organism does not regulate the expression of these genes itself but they instead remain constantly active.

Finally, there were a couple of genes in the bins that were upregulated depending on the oxygen levels. Some were upregulated when there was no oxygen while others were upregulated when oxygen was present. This points to those organisms being metabolically flexible since they can change the gene expression depending on how much oxygen they are surrounded with. 