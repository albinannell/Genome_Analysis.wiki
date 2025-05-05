## RNA Mapping

The goal with this section is to perform RNA mapping where the RNA data is mapped towards the assembled PacBio genome.

### Reads Quality Control
The RNA reads that will be used for mapping is Illumina paired-end reads, both for SH and Serum (Two different conditions). The quality was assessed using FASTQC. 
(skriv om qc rapporterna här. jämför innan och efter preproc)

### Reads Preprocessing
The reads were then preprocessed using Trimmomatic. I created one script to trim the reads from BH and one script to trim the reads from Serum.

### Reads Quality Control
After the preprocessing the reads were once again quality checked using FASTQC. The results are very similair to what we had before???

### RNA Mapping using BWA
Then a BWA was performed using SAMtools on what reads??

### Extract mapping information using SAMtools
SAMtools was then used to extract useful informaton from the RNA mapping performed by BWA. ...

