Comparative Genomics

module load bioinfo-tools

module load blast/2.12.0+

makeblastdb -in reference_E745.fasta -dbtype nucl -out reference_E745_db

blastn -query assembly.contigs.fasta -db reference_E745_db -outfmt 6 -out comparison_file.blast

module load bioinfo-tools

![Screenshot_20250425_131820](https://github.com/user-attachments/assets/8759ecb8-fe9b-4245-9af8-52b012cf102d)
