## ****1.1 PacBio Genome Assembly****

The PacBio reads were assembled using Canu. The script for Canu was written in a file and sent to Uppmax as a batch file. If nothing else is mentioned all following bioinformatic analyses are implemented this way.


### **1.1.1 Assembly Evaluation**

The assemblies were then evaluated using QUAST. The results from QUAST are seen below

Assembly Evaluation of Pacbio assembly 
<img width="387" alt="Skärmavbild 2025-04-10 kl  11 32 22" src="https://github.com/user-attachments/assets/7027a86f-b808-44bc-8105-53c909c234d2" />

<img width="782" alt="Skärmavbild 2025-04-10 kl  11 33 33" src="https://github.com/user-attachments/assets/dc133498-2e7d-492a-9d1d-c5ca98861e2e" />

Based on QUAST it looks like the genome assembly has worked well. The number of bases and the values of N50 and L50 align well with the numbers in the article. Although the ideal number of contigs are 7; 9 contigs are not that far off either. (The result becomes clearer when later comparing it to another assembly based on Illumina and Nanopore data). 

## ****1.2 Illumina/Nanopore Genome Assembly****

As an extra analysis another genome assembly was performed using Illumina and Nanopore data instead.

### **1.2.1 Illumina reads QC using FastQC**

The quality of the Illumina reads was controlled using FastQC. Since the data came from paired-end reads, all data were in two fasta-files, one for the forward reads and one containing the reverse reads. The result of the quality check of these two files were the following. 

<img width="272" alt="Skärmavbild 2025-05-15 kl  17 13 59" src="https://github.com/user-attachments/assets/a58d1fc9-4ead-4128-ba94-53e549a54b29" />

For both the forward and the reverse reads they showed good scores for all categories as seen in the picture above. That is because the reads already were trimmed. However, to practice trimming it was performed anyway (see the next section). 

### **1.2.2 Illumina reads preprocessing using Trimmomatic**

The reads were then trimmed with Trimmomatic using the following quality thresholds for the parameters:
- Leading: 3
- Trailing: 3
- Slidingwindow: 4:15
(For more information about why they were chosen, see questions for higher grades)

### **1.2.3 Illumina reads QC using FastQC**

After the "raw" reads had been preprocessed by Trimmomatic they were once again quality controlled using FastQC. The results can be seen in the pictures below. 

nr 1 - Unpaired:

![image](https://github.com/user-attachments/assets/cb2d8447-1ae2-42c7-b164-f06acc40f6cd)

nr 1 - paired: 

<img width="815" alt="Skärmavbild 2025-04-12 kl  16 50 53" src="https://github.com/user-attachments/assets/ebffeaf7-1004-4d97-b86e-25c3b1645168" />

nr 2 - unpaired:

<img width="821" alt="Skärmavbild 2025-04-12 kl  16 51 28" src="https://github.com/user-attachments/assets/b09d41ca-cea8-477c-bd53-52b9def01cd9" />

nr 2 - paired:

<img width="823" alt="Skärmavbild 2025-04-12 kl  16 51 48" src="https://github.com/user-attachments/assets/02e75244-add3-4e07-b751-c57a7758cd6a" />

When comparing the FastQC results of the trimmed illumina files they appear much worse compared to before they were trimmed. In fact, the "raw" illumina files before trimming with Trimmomatic had both very good FastQC reports which implies that they already had been trimmed. Within the file name of the "raw" illumina files it says "clean" which confirms this hypothesis. When later moving on to the assembly, the "raw" illumina reads should therefore be used as they already have been trimmed.


### **1.2.4 Illumina/Nanopore Genome assembly using Spades**

The "raw" Illumina reads and the Nanopore reads were together used to make a genome assembly using Spades.


### **1.2.5 Assembly Comparison**

As a second extra analysis the Spades assembly was then compared to the assembly by Canu using MUMerplot. MUMmerplot then did the following assembly evaluation comparison: 

<img width="892" alt="Skärmavbild 2025-04-16 kl  14 15 05" src="https://github.com/user-attachments/assets/242faef5-224a-423d-a0c4-6d6f68866146" />

The x-axis of the plot represents the Canu assembly using Pacbio data and the y-axis represents the Spades assembly using Illumina and Nanopore data. Each point on the graph represents a match between the two assembled sequences. Since the plot shows a high collinearity between the sequences it means that both assembly methods have produced very similair assemblies.


### **1.2.6 Assembly Evaluation**

The Spades assembly was then evaluated using QUAST. The results were there following.

<img width="425" alt="Skärmavbild 2025-04-22 kl  14 18 19" src="https://github.com/user-attachments/assets/2ebc2994-16bf-49ea-aa2a-08a9bd9dcd92" />

<img width="849" alt="Skärmavbild 2025-04-22 kl  14 18 50" src="https://github.com/user-attachments/assets/090a536a-eec3-4db0-a087-977e9bb33f71" />

By comparing these results to the result from using QUAST on the Canu assembly above, it is possible to determine which assembly that is better. 

The Canu assembly has less contigs than the SPAdes assembly (9 vs 43 contigs). The largest contig with the Canu assembly is also larger than the largest contig with the Spades assembly. The L50 is only 1 for the Canu assembly and 3 for the SPAdes assembly. All this implies that the Canu assembly is better than the Spades assembly.

Other metrics are similar for the two assemblies. There are no ambiguous bases in any of the assemblies (N's per 100kbp = 0 for both assemblies) Regarding the genome size they are very similair, which suggests that they captured the genome similarity in total.

Judging from these results the assembly by Canu and PacBio is better and should therefore be used in the following annotation steps



