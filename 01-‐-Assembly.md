## ****1.1 PacBio Genome Assembly****

The PacBio reads were assembled using Canu. I set the genome size to 3m since the genome had approximatey 3 million bases according to the article. The script for Canu was written in a file and sent to Uppmax as a batch file. If nothing else is mentioned all following bioinformatic analyses are implemented this way.


### **1.1.1 Assembly Evaluation**

The assembly was then evaluated using QUAST. The results from QUAST are seen below

Assembly Evaluation of Pacbio assembly 
<img width="387" alt="Skärmavbild 2025-04-10 kl  11 32 22" src="https://github.com/user-attachments/assets/7027a86f-b808-44bc-8105-53c909c234d2" />

<img width="782" alt="Skärmavbild 2025-04-10 kl  11 33 33" src="https://github.com/user-attachments/assets/dc133498-2e7d-492a-9d1d-c5ca98861e2e" />

Based on QUAST it looks like the genome assembly has worked well. The number of bases and the values of N50 and L50 align well with the numbers in the article. Although the ideal number of contigs are 7; 9 contigs are not that far off either. 

## ****1.2 Illumina/Nanopore Genome Assembly****

As an extra analysis another genome assembly was performed using Illumina and Nanopore data instead.

### **1.2.1 Illumina reads QC using FastQC**

The quality of the Illumina reads was controlled using FastQC. Since the data came from paired-end reads, all data were in two fasta-files, one for the forward reads and one containing the reverse reads. The result of the quality check of these two files were the following. 

<img width="272" alt="Skärmavbild 2025-05-15 kl  17 13 59" src="https://github.com/user-attachments/assets/a58d1fc9-4ead-4128-ba94-53e549a54b29" />

<img width="685" alt="Skärmavbild 2025-05-16 kl  18 03 57" src="https://github.com/user-attachments/assets/bcdb0341-5c94-43a3-a32e-b898454570bc" />

<img width="714" alt="Skärmavbild 2025-05-16 kl  18 39 39" src="https://github.com/user-attachments/assets/03dc26b6-8682-478f-bd01-67eec5a9c231" />

For both the forward and the reverse reads they showed good scores for all categories as seen in the picture above. That is because the reads already were trimmed. However, to practice trimming it was performed anyway (see the next section). 

### **1.2.2 Illumina reads preprocessing using Trimmomatic**

The reads were then trimmed with Trimmomatic using the following quality thresholds for the parameters:
- Leading: 3 (Removes bases from the beginning if their quality score is below 3)
- Trailing: 3 (Removes bases from the end if their quality score is below 3)
- Slidingwindow: 4:15 (Applies a moving window of 4 bases and starts trimming when the average quality in the window is less than 15)
I used these settings in order to clean obvious low-quality segments and still retain good data. 

### **1.2.3 Illumina reads QC using FastQC**

After the "raw" reads had been preprocessed by Trimmomatic they were once again quality controlled using FastQC. FastQC produced quality controls both both paired and unpaired reads. The results can be seen in the pictures below. 

The forward un-paired read:

<img width="272" alt="Skärmavbild 2025-05-16 kl  18 04 35" src="https://github.com/user-attachments/assets/45e57593-80ff-468e-ba5d-0afea03d6ae6" />

<img width="594" alt="Skärmavbild 2025-05-16 kl  18 04 45" src="https://github.com/user-attachments/assets/6d366593-b62d-41eb-bca6-ef0617c747dd" />

The reverse un-paired read: 

<img width="280" alt="Skärmavbild 2025-05-16 kl  18 05 20" src="https://github.com/user-attachments/assets/c8e19366-870b-49ad-8bdc-f4fe8292c7da" />

<img width="579" alt="Skärmavbild 2025-05-16 kl  18 05 38" src="https://github.com/user-attachments/assets/bf07a3a6-f39d-41e0-9af9-30f0e4066adb" />

It is obvious from the FastQC report summary that these trimmed reads have some issues since a few categories have orange warnings and a few have red fails. However, the main issue is that when comparing the total number of sequences it has gone from 1666667 before trimming down to only 320 for the forward reads after trimming which clearly is way to few bases to do a genome assembly with. This is because for example the quality control for the unpaired forward reads only show the reads on the forward strand that is still there after trimming, but whose complimentary reads on the reverse reads has been trimmed off. This is true for 320 sequences on the forward strand. 

It is more relevant to look at the forward and reverse paired FastQC-results. They look like the following:

Forward paired reads:

<img width="283" alt="Skärmavbild 2025-05-20 kl  13 45 44" src="https://github.com/user-attachments/assets/e5fed5fb-f450-426b-be7e-2703dc0a40e8" />

<img width="585" alt="Skärmavbild 2025-05-20 kl  13 45 53" src="https://github.com/user-attachments/assets/2654afff-e90c-491f-ae82-1533c5db6d4e" />

Reverse paired reads:

<img width="283" alt="Skärmavbild 2025-05-20 kl  13 46 36" src="https://github.com/user-attachments/assets/7688685e-b0f2-4ef2-aa4b-15411c1ae691" />

<img width="556" alt="Skärmavbild 2025-05-20 kl  13 46 53" src="https://github.com/user-attachments/assets/15180cbe-841b-4df4-bf8f-caef3670e252" />

As can be seen above the paired reads passes all criteria except the sequence length distribution. It looks like the following for the forward reads (and similar for the reverse reads).

<img width="861" alt="Skärmavbild 2025-05-20 kl  13 49 46" src="https://github.com/user-attachments/assets/024f72f9-17a2-4aa9-bae6-61cccd2b16cc" />

It can be seen that although most sequences are still 90 bases long some has been trimmed and are now shorter. Since almost all reads have remained untrimmed that is a sign that the sequences already were trimmed and that trimming therefore was unnecessary.

In fact, the "raw" illumina files before trimming with Trimmomatic had already very good FastQC reports which implies that they already had been trimmed. Within the file name of the "raw" illumina files it says "clean" which confirms this hypothesis. When later moving on to the assembly, the "raw" illumina reads should therefore be used as they already have been trimmed.


### **1.2.4 Illumina/Nanopore Genome assembly using Spades**

The "raw" paired-end (forward and reverse) Illumina reads and the Nanopore reads were together used to make a genome assembly using Spades. By using both short read Illumina reads and long Nanopore reads the pros of both technologies can be used. The short reads with high accuracy can therefore be combined with the long reads that are more error prone. I set the k-mer size to 55 which is a moderate value which I thought would be useful for this dataset with reasonably high coverage and read lengths of 90 bases.


### **1.2.5 Assembly Comparison**

As a second extra analysis the Spades assembly was then compared to the assembly by Canu using MUMerplot. MUMmerplot then did the following assembly evaluation comparison: 

<img width="892" alt="Skärmavbild 2025-04-16 kl  14 15 05" src="https://github.com/user-attachments/assets/242faef5-224a-423d-a0c4-6d6f68866146" />

The x-axis of the plot represents the Canu assembly using Pacbio data and the y-axis represents the Spades assembly using Illumina and Nanopore data. Each point on the graph represents a match between the two assembled sequences. Since the plot shows a high collinearity between the sequences it means that both assembly methods have produced very similar assemblies.


### **1.2.6 Assembly Evaluation**

The Spades assembly was then evaluated using QUAST. The results were there following.

<img width="425" alt="Skärmavbild 2025-04-22 kl  14 18 19" src="https://github.com/user-attachments/assets/2ebc2994-16bf-49ea-aa2a-08a9bd9dcd92" />

<img width="849" alt="Skärmavbild 2025-04-22 kl  14 18 50" src="https://github.com/user-attachments/assets/090a536a-eec3-4db0-a087-977e9bb33f71" />

By comparing these results to the result from using QUAST on the Canu assembly above, it is possible to determine which assembly that is better. 

The Canu assembly has less contigs than the SPAdes assembly (9 vs 43 contigs). The largest contig with the Canu assembly is also larger than the largest contig with the Spades assembly. The L50 is only 1 for the Canu assembly and 3 for the SPAdes assembly. All this implies that the Canu assembly is better than the Spades assembly.

According to the article the chromosome was 2 765 010 basepairs long which is much more similar to the assembly using Canu where the largest contig was 2 763 567 basepairs long, compared to the assembly using Spades where the largest contig was 840 748 basepairs long. The bacteria has 1 chromosome and 6 plasmids so the ideal number of contigs should be 7. The assembly using Canu was therefore much closer in that aspect as well (9 vs 43 contigs).

Other metrics are similar for the two assemblies. There are no ambiguous bases in any of the assemblies (N's per 100kbp = 0 for both assemblies) Regarding the genome size they are also very similar.

Judging from these results the assembly by Canu and PacBio is better and should therefore be used in the following annotation steps.



