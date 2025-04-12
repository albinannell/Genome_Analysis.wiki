Genome Assembly

****PacBio Genome Assembly****

The PacBio reads were assembled using Canu


**Assembly Evaluation**

The assemblies were evaluated using QUAST. The results from QUAST are seen below

Assembly Evaluation of Pacbio assembly 
<img width="387" alt="Skärmavbild 2025-04-10 kl  11 32 22" src="https://github.com/user-attachments/assets/7027a86f-b808-44bc-8105-53c909c234d2" />

<img width="782" alt="Skärmavbild 2025-04-10 kl  11 33 33" src="https://github.com/user-attachments/assets/dc133498-2e7d-492a-9d1d-c5ca98861e2e" />


****Illumina Genome Assembly****

**Illumina reads QC using FastQC**

nr 1:

<img width="818" alt="Skärmavbild 2025-04-12 kl  15 55 35" src="https://github.com/user-attachments/assets/a1aa53fd-e621-4e04-b3cd-21dd786a15e0" />


nr 2:

<img width="808" alt="Skärmavbild 2025-04-12 kl  15 54 41" src="https://github.com/user-attachments/assets/4a51ae30-5158-4bea-88cf-c5f575f77454" />


**Illumina reads preprocessing using Trimmomatic**

**Illumina reads QC using FastQC**

After the raw reads had been preprocessed by Trimmomatic they were once again quality controlled using FastQC. The results can be seen in the pictures below. 

nr 1 - Unpaired:

![image](https://github.com/user-attachments/assets/cb2d8447-1ae2-42c7-b164-f06acc40f6cd)

nr 1 - paired: 

<img width="815" alt="Skärmavbild 2025-04-12 kl  16 50 53" src="https://github.com/user-attachments/assets/ebffeaf7-1004-4d97-b86e-25c3b1645168" />

nr 2 - unpaired:

<img width="821" alt="Skärmavbild 2025-04-12 kl  16 51 28" src="https://github.com/user-attachments/assets/b09d41ca-cea8-477c-bd53-52b9def01cd9" />

nr 2 - paired:

<img width="823" alt="Skärmavbild 2025-04-12 kl  16 51 48" src="https://github.com/user-attachments/assets/02e75244-add3-4e07-b751-c57a7758cd6a" />

When comparing the FastQC results of the trimmed illumina files they appear much worse compared to before they were trimmed. In fact, the "raw" illumina files before trimming with Trimmomatic had both very good FastQC reports which implies that they already had been trimmed. Within the file name of the "raw" illumina files it says "clean" which confirms this hypothesis. When later moving on to the assembly the raw illumina reads should be used as they already have been trimmed.



