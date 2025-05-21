## 2.1 Background

After having completed genome assembly, the next step was to annotate the genome. I had two assembled genomes since I used both Canu and Spades, but only annotated the genome based on the genome assembly using PacBio data and Canu, since that genome assembly was better.

## 2.2 Annotation results

The annotation was done using Prokka. The results were the following: 

contigs: 9

bases: 3135573

CDS (Coding DNA sequences): 3118

rRNA: 18

tRNA: 70

tmRNA: 1

The results of the annotation from the article was found on NCBI. They detected 18 rRNA in total which aligns with my annotation using Prokka. They also found 3076 CDS and 71 tRNA which is similar to the number I found but not quite the same. They also found 4 ncRNAs and I found 1 tmRNA. The tmRNA is a however a form of ncRNA. It is not strange that they differ slightly since we probably have used different settings when performing both the genome assembly and annotation. 
