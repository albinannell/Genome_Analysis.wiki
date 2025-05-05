## RNA Mapping

The goal with this section is to perform RNA mapping where the RNA data is mapped towards the assembled PacBio genome.

### Reads Quality Control
The RNA reads that will be used for mapping is Illumina paired-end reads, both for SH and Serum (Two different conditions). The quality was assessed using FASTQC. 
(skriv om qc rapporterna här. jämför innan och efter preproc)

### Reads Preprocessing
The reads were then preprocessed using Trimmomatic. I created one script to trim the reads from BH and one script to trim the reads from Serum.

### Reads Quality Control
After the preprocessing the reads were once again quality checked using FASTQC. The results are very similair to what we had before???

((Till din GitHub-sida förväntas du reflektera över varför, var resultatet förväntat? Fundera på vad de olika kvalitetsparametrarna som FASTQC utvärderar betyder och för de parametrar där du har varningar/fails- riskerar detta att skapa problem och isåfall på vilket sätt?))

Since the trimmed reads are not better than the original raw data reads, the raw data RNA reads for BH and Serum will be used in the downstream analysis.

### RNA Mapping using BWA
A script was then created where BWA was used to map the reads (both from BH and Serum) towards the assembled genome by pacbio DNA reads. Within the same script SAMtools was the used to create a sorted BAM-file. To avoid outputting heavy intermediate files in SAM-format, all SAM-tools commands were piped in one pipeline within the script. "samtools view" were used to create bam-files, "samtools sort" were used to sort these files and "samtools index" were used to index these files. The resulting files were the following bam and bai files, where the two last numbers (69-74) refer to the 6 different reads that were used in the mapping: 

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







