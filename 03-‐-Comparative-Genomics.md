## 3.1 Comparative Genomics

The goal with this part was to do a synteny comparison between my PacBio genome assembly and a reference genome using ACT (Artemis Comparison Tool).

To run ACT it needs three files, the genome assembly, a reference genome and a comparison file containing the alignment data between the two assemblies.

### 3.1.1 Creating necessary files

The reference genome was downloaded from NCBI. A reference genome for the same species Enterococcus faecium E745 was found under the name "Genome assembly ASM175088v1". The fasta file called GCF_001750885.1_ASM175088v1_genomic.fna.gz was downloaded to a folder in my uppmax account. The file was renamed to reference_E745.fasta. 

BLAST was used to create the comparison file that ACT would need. The following commands were run to create the comparison file "comparison_file.blast" in the uppmax system.

`module load bioinfo-tools`

`module load blast/2.12.0+`

`makeblastdb -in reference_E745.fasta -dbtype nucl -out reference_E745_db`

`blastn -query assembly.contigs.fasta -db reference_E745_db -outfmt 6 -out comparison_file.blast`

### 3.1.2 Running ACT

The next step was to run ACT. I therefore ran the following commands:

`module load artemis/16.0.0`

`act`

By using the command "act" another window containing ACT opened. In there the files used to perform ACT were chosen (assembly.contigs.fasta, reference_E745.fasta and comparison_file.blast). When running ACT the following result could be seen:

![Screenshot_20250425_131820](https://github.com/user-attachments/assets/8759ecb8-fe9b-4245-9af8-52b012cf102d)

The sequence at the top (tiq000000001) is my assembled genome using PacBio data and the sequence at the bottom (NZ CP014529.1) is the reference genome. The ACT program can only compare one contig with another contig and in this case it uses the biggest contig from my assembly which corresponds to the chromosome of the bacteria. Two large segments were syntenic regions, which can be seen by the two red segments in the figure above. The syntenic regions appear to be in different parts of the genome in my genome assembly compared to the reference genome. This is not the case in reality but the reason behind this is that the reference genome is circular while my assembly is linear. When having a circular genome a certain gene is chosen to be the start of the genome, while having a linear genome the start is simply the start of the assembly. These different start points is the reason for seeing two major segments of matching sequences in the genome instead of one. In reality the chromosome of the bacteria is circular.

There are many other smaller matches which usually occur because there will always be some minor matches between different segments of the genome. But the important thing with this comparison is that there are two major syntenic regions that together span the whole contig which implies that the genome assembly matches the reference genome well. By doing ACT it can be concluded that the genome assembly by PacBio is of high quality. 
