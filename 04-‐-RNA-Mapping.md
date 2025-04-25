## RNA Mapping

The goal with this section is to perform RNA mapping where the RNA data is mapped towards the assembled PacBio genome.

### Reads Quality Control
The RNA reads that will be used for mapping is Illumina paired-end reads, both for SH and Serum (Two different conditions). The quality was assessed using FASTQC. 


 Reads preprocessing: Trimmomatic (50 min/file, 1 core), Reads Quality Control: FASTQC (10 min)

### Reads Preprocessing
The reads were then preprocessed using Trimmomatic.

(Trimmomatic:
kör för BH nu
Måste göra nytt script för Serum sen)

### Reads Quality Control
After the preprocessing the reads were once again quality checked using FASTQC. The results ....

