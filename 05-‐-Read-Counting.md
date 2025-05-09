## Read Counting

### Read counting using Htseq

After having performed the RNA mapping using BWA and gotten the sorted and indexed bam and bai-files the next step is to perform read counting. This process is performed by using Htseq which is a Python package that counts reads that map on genomic features. 

When running the Htseq at first it resulted in an error since the .gff-file "pacbio_annotation.gff" it needed from the annotation step was inconsitent. I therefore removed all inconsistent rows in pacbio_annotation.gff with the following command: 

<pre> ```bash grep -P '^\s*#|^\S+\t\S+\t\S+\t\d+\t\d+\t\S+\t[+-.]\t\S+\t\S+' \ /home/alan4480/genome_analysis/Genome_Analysis/analyses/04_annotation/pacbio_annotation.gff \ > /home/alan4480/genome_analysis/Genome_Analysis/analyses/04_annotation/pacbio_annotation_cleaned.gff ``` </pre>

This produced a new version of the .gff-file which was consistent for all rows. The file "pacbio_annotation_cleaned.gff" was then used to perform read counting along with the .bam files from the mapping stage.
