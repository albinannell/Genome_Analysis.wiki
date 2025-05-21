## 4.1 Background
The goal with this section is to do a differential expression analysis. To do this, first 
RNA mapping is done where the RNA data is mapped towards the assembled PacBio genome.

Then read counting is performed in order to determine how many reads that map to genes using the output from mapping and annotation. Finally a differential expression analysis can be performed using the output from the read counting.

The RNA reads that will be used for mapping is Illumina paired-end reads, both for SH and Serum (two different conditions). There are 3 biological replicates (paired end reads) for Serum and 3 for BH.  The replicates for Serum are numbered 69, 70 and 71 and the replicates for BH are numbered 72, 73 and 74. Each of these replicates consists of two reads where pass 1 corresponds to the forward read and pass 2 corresponds to the reverse read for that pair.

## 4.2 Reads Quality Control
The quality of the RNA reads was assessed using FastQC. In total 12 different FastQC reports were created, one for each read. The picture below corresponds to read number 69 with pass 1.

<img width="650" alt="Skärmavbild 2025-05-05 kl  17 53 58" src="https://github.com/user-attachments/assets/bcf79506-8285-425d-8d86-d9103e411557" />

<img width="265" alt="Skärmavbild 2025-05-05 kl  17 54 14" src="https://github.com/user-attachments/assets/a42a4e83-84ee-4287-98a7-e3ad5a9c0d78" />

As can be seen in the above pictures some aspects in the report are good but some show orange warnings or red fails. The basic statistics, per base sequence quality, per sequence quality scores, per base N content and adapter content are good according to this FastQC report. This is true for all 12 reads and FastQC reports. (Some other reads also have more aspects that pass the FastQC quality control)

## 4.3 Reads Preprocessing
The reads were then preprocessed using Trimmomatic (and the same settings as in the DNA assembly), in the hope of receiving better FastQC results. I created one script to trim the reads from BH and one script to trim the reads from Serum.

## 4.4 Reads Quality Control
After the preprocessing, the reads were once again quality checked using FastQC. Once again 12 FastQC reports were created were the report for the trimmed read nr 69 pass 1 can be seen below.

<img width="850" alt="Skärmavbild 2025-05-05 kl  17 51 22" src="https://github.com/user-attachments/assets/49aed827-1270-4936-97ee-b29534a3811c" />

<img width="275" alt="Skärmavbild 2025-05-05 kl  17 51 59" src="https://github.com/user-attachments/assets/fb2b6bf9-a380-4464-894a-9bbaa133fe84" />

If comparing the FastQC reports for read nr 69 pass 1 before and after trimming it is possible to conclude that they are almost identical. In general the reads pass and fail the same evaluation modules and this is true for all reads. The only difference in this case is that the trimmed read has a slightly shorter total sequence. 

The likely explanation behind this is that the "raw reads" actually were trimmed before we received them. The word "trim" is in the names of the raw reads which does imply that they already were trimmed. 

Even though some parameters fail according to the FASTQC report the RNA reads may still be used for RNA mapping. The reads still passes the important basic statistics which evaluates the number of reads among other things. It also passes "per base sequence quality" which implies high base call quality among all positions. It also passes "per sequence quality scores" where most reads overall have high quality. Furthermore it also passes "per base N content" and "adapter content" so no significant adapter contamination is detected. 

The orange warnings include per tile sequence quality. This means that some tiles on the flow cell used for sequencing had slightly lower quality. This is usually not critical unless it is very widespread. Another orange warning is per base sequence content. This refers to that the proportions of A, T, G and C are not balanced across positions. This is normal for RNA-seq and can therefore be ignored. Per sequence GC content is also orange but it is not alarming that it differs slightly from the expected. It could reflect just reflect biological features. The final orange warning was for sequence length distribution, where it expects a distribution of read lengths, but mine were all 100 bp long. This might be perfectly normal if the sequencing instrument was set to generate fixed-length reads or if the reads had been trimmed to a uniform length during preprocessing. 

The red crosses which indicates fails or major warnings included sequence duplication levels and overrepresented sequences. High duplication and overrepresentation is normal in RNA-seq since some genes are highly expressed, for example genes that transcribe rRNA.

In general it is normal for FastQC to fail some modules for RNA-seq because of different expression levels (but could also be due to some technical steps). Because it passed more important modules like basic statistics, per base sequence quality, per sequence quality score and adapter content it is my view that the reads can be used in the upcoming RNA mapping steps and further analysis without problems.

Since the trimmed reads are not better than the original "raw" data reads, the "raw" RNA reads for BH and Serum will be used in the downstream analysis.

## 4.5 RNA Mapping 

A script was then created where BWA was used to map the replicates (both from BH and Serum) individually towards the genome assembled by PacBio data. Within the same script SAMtools was then used to create a sorted BAM-file. To avoid outputting heavy intermediate files in SAM-format, all SAM-tools commands were piped in one pipeline within the script. "samtools view" were used to create bam-files, "samtools sort" were used to sort these files and "samtools index" were used to index these files. The resulting files were the following bam and bai files, where the two last numbers (69-74) refer to the 6 different reads that were used in the mapping: 

Serum_ERR1797969_sorted.bam  
Serum_ERR1797969_sorted.bam.bai  
Serum_ERR1797970_sorted.bam  
Serum_ERR1797970_sorted.bam.bai  
Serum_ERR1797971_sorted.bam  
Serum_ERR1797971_sorted.bam.bai  
BH_ERR1797972_sorted.bam  
BH_ERR1797972_sorted.bam.bai  
BH_ERR1797973_sorted.bam       
BH_ERR1797973_sorted.bam.bai  
BH_ERR1797974_sorted.bam   
BH_ERR1797974_sorted.bam.bai    


## 4.6 Read Counting 

After having performed the RNA mapping using BWA and gotten the sorted and indexed bam and bai-files the next step was to perform read counting. This process is performed by using Htseq which is a Python package that counts reads that map on genomic features. More specifically it counts the amount of reads that map against each gene.

When running Htseq at first it resulted in an error since the .gff-file "pacbio_annotation.gff" it needed from the annotation step was inconsistent. I therefore removed all inconsistent rows in pacbio_annotation.gff with the following command to transform it to look like a gtf file: 

<pre> ``` grep -P '^\s*#|^\S+\t\S+\t\S+\t\d+\t\d+\t\S+\t[+-.]\t\S+\t\S+' \ /home/alan4480/genome_analysis/Genome_Analysis/analyses/04_annotation/pacbio_annotation.gff \ > /home/alan4480/genome_analysis/Genome_Analysis/analyses/04_annotation/pacbio_annotation_cleaned.gff ``` </pre>

This produced a new version of the .gff-file which was consistent for all rows. The file "pacbio_annotation_cleaned.gff" was then used to perform read counting along with the .bam files from the mapping stage.


## 4.7 Differential Expression Analysis
The next step was to perform a differential expression analysis between rich medium (BHI) and heat-inactivated serum (Serum). Differential expression analysis uses the count table (with the number of reads mapped to each gene) from the read counting step as input. 

DeSeq2 is a R package in Bioconductor which was used to perform the differential expression analysis. I created one .R-file called deseq2_analysis.R containing the script for DeSeq2 which I then ran locally using the following commands: 

`module load bioinfo-tools`

`module load R_packages/4.3.1`

`Rscript deseq2_analysis.R`

From running the script I got three files, one file called deseq2_results.csv containing a table of genes with statistical metrics to tell me which genes that are significantly expressed between the two conditions. I also got a PCA-plot that shows how the samples cluster by condition. See the picture below.

<img width="1269" alt="Skärmavbild 2025-05-14 kl  10 58 56" src="https://github.com/user-attachments/assets/eb66dab3-98b1-4b6c-9fa9-c7765bca67ed" />

The PCA-plot shows how the samples from BHI cluster together and samples from Serum cluster together. Since PC1 accounts for 99% of the variability it suggests that BHI and Serum are easily separated into clusters, which indicates that they have highly different expression profiles.

### 4.7.1 Finding the number of genes that were differentially expressed

The csv-file contained 2922 genes. To analyze further which genes that are the most differently expressed I sorted the csv file by running the following command. It sorts the csv-file based on the third column "log2FoldChange".

`(head -n 1 deseq2_results.csv && tail -n +2 deseq2_results.csv | LC_ALL=C sort -t, -k3,3n) > sorted_deseq2_results.csv`

I used the same metrics for differential expression as the article, meaning that I then filtered out all genes with a Log2FoldChange between -1 and 1 (which is equal to a FoldChange between 0.5 and 2). The number of genes then went down to 1292. 

To make sure that the results were statistically significant I also (like the article) filtered out the genes where the padj-value was above 0.001. The final table that contained statistically significantly differently expressed genes contained exactly 1200 genes. 

### 4.7.2 Finding specific genes that were most differently expressed

The log2FoldChange represents the fold change in gene expression between the two conditions Serum and BHI on a log2 scale. Positive values of log2FoldChange indicates that the gene is more expressed in the Serum condition compared to the BHI condition. Negative values values means that the gene is less expressed in the Serum condition compared to in the BHI condition.

The genes that were most underexpressed in Serum corresponds to the genes where log2FoldChange had the largest negative value:

<img width="946" alt="Skärmavbild 2025-05-14 kl  15 29 48" src="https://github.com/user-attachments/assets/2fe47c0b-cab4-423a-99b0-183222a03784" />

The rows that were most overexpressed in Serum corresponds to the genes where log2FoldChange had the largest positive value:

<img width="941" alt="Skärmavbild 2025-05-14 kl  15 30 45" src="https://github.com/user-attachments/assets/448299db-7bf0-4964-b991-a1c65b25b5b0" />

The geneID was then used to look up the function of the genes using the annotation previously performed using Prokka. The following table include information about the three genes that had highest negative log2FoldChange-values. It means that these are the genes that were least expressed in Serum compared to in BHI.

| ID              | Start position | End position | Name     | Function                                      |
|----------------|----------------|--------------|----------|-----------------------------------------------|
| EFEADKAH_00193  | 179356         | 180270       | lacC_1   | Tagatose-6-phosphate kinase                   |
| EFEADKAH_00839 | 828343         | 828567       | acpA     | Acyl carrier protein                          |
| EFEADKAH_00838 | 827319         | 828236       | fabD     | Malonyl CoA-acyl carrier protein transacylase |

The following table include information about the three genes that had highest positve log2FoldChange-values. It means that these genes were the most expressed in Serum compared to in BHI.

| ID              | Start position | End position | Name  | Function                                                             |
|----------------|----------------|--------------|-------|----------------------------------------------------------------------|
| EFEADKAH_00588 | 581680         | 581934       | purS  | Phosphoribosylformylglycinamidine synthase subunit PurS             |
| EFEADKAH_00587 | 581007         | 581678       | purQ  | Phosphoribosylformylglycinamidine synthase subunit PurQ             |
| EFEADKAH_00589 | 581934         | 582662       | purC  | Phosphoribosylaminoimidazole-succinocarboxamide synthase            |

### 4.7.3 Comparison with article

The original article states that 860 genes were found to be significantly differentially expressed. My differential expression analysis showed 1200 significantly differentially expressed genes which is more than the article. However, since we probably used different settings through many of the analyses it is not strange that the numbers differ.

It is also interesting to compare the specific genes I found with the genes they found were differently expressed in the article. The genes that were least expressed in Serum compared to BH were the following according to the article.

<img width="1011" alt="Skärmavbild 2025-05-14 kl  18 12 58" src="https://github.com/user-attachments/assets/71035858-fa8d-4c2d-914b-5bc4437b96f2" />

It's interesting to see that all three genes in the top are the same! They have used the values for FoldChange in the last column so 0.01 for Lac_1 is equivalent to the log2FoldChange-value of log2(0.01) which is -6.64. That value is pretty similar to the result I got where the log2FoldChange-value for Lac_1 was -6.02. For AcpA and fabD the FoldChange-values were 0.02 which corresponds to log2FoldChange-values of -5.64. That is very similar to the values I received which were -5.70 and -5.64. 

The genes that were most expressed in Serum compared to in BH were the following according to the article.

<img width="1138" alt="Skärmavbild 2025-05-14 kl  18 27 16" src="https://github.com/user-attachments/assets/bf0e3b4c-6ff2-4f32-8a3c-cb057d7e0984" />

It can be seen that the genes I found were most differently expressed are not the same as the article found. However, the top genes were all within the pur-family for both my results and the article. All genes within this family are involved in the biosynthesis of purines (such as adenine and guanine). 

The article says that "a gene cluster in purine biosynthesis was among the most upregulated genes in E. faecium E745 upon growth in serum" which aligns with my findings. The genes I found to be most upregulated purQ,S and C are all next to each other which can be seen by their start and stop positions. This is also confirmed at fig2B in the article where they are shown. From that picture it is also possible to see that purD, H, N, M and L are all found next to each other right before purQ, S and C.

According to the article, other studies have shown that purine biosynthesis is important for growth in Serum for 
E. coli and S pyogenes, making it not surprising that it seems to be of importance for E. faecium as well. The article also mentions that in many types of bacteria nucleotide biosynthesis contributes importantly to the virulence. The ability to de novo synthesize nucleotides appear to be essential for a pathogen spreading through the blood. My results, along with the results from the article, indicates that de novo synthesis of nucleotides is important for E. faecium growth in blood as well. As the article concludes, the proteins encoded by these genes can serve as target in the development of novel anti-infective medicines to treat bloodstream-infections by E. faecium. 

### 4.7.4 Biological discussion

Bacteria that grow rapidly require a constant supply of nucleotides, (purines and pyrimidines for DNA replication, RNA transcription and for getting energy (ATP, GTP)). In a rich medium like BHI, which likely contains dead cells and microbial lysis (which contains extracellular nucleotides), there is no need to synthesize nucleotides de novo. However, the bloodstream is poor in free nucleotides which results in that E. faecium has to synthesize these nucleotides de novo in order to survive and replicate.

On the other hand lacC_1, acpA and fabD were highly downregulated in Serum compared to in the rich medium BHI. In medium rich of nutrients (like BHI) many metabolic pathways are upregulated to maximize bacterial growth. In human serum, which is not very nutritious, bacteria often downregulate non-essential and energy-expensive biosynthetic pathways to save resources. AcpA and fabD are part of the fatty acid biosynthesis which is not that necessary in Serum as it contains host-derived fatty acids. Synthesizing fatty acids is also energetically expensive, so downregulating it reduces the demand for energy. LacC is involved in the catabolsim of certain sugars that often are present in the gut, but not at all as much in the blood. Therefore it is useless to transcribe the LacC-gene in Serum, which explains the downregulation of that gene. 

## 4.8 Conclusion 

To conclude the bacteria downregulates genes that are non-essential for growth and survival in order to save energy that can be used for more important processes. Instead the bacteria upregulated genes that are used in the biosynthesis of purines since that is essential for the bacteria to grow and replicate in that condition. 

Therefore the proteins within the purine biosynthesis can serve as targets in the development of new medicines to treat bloodstream-infections by E. faecium.


