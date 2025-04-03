****Project Plan****

**1. Overview** 

1.1 Background 

The Gram-positive bacterium E. faecium is a frequent cause of bloodstream infections in hospitalized patients. The bacteria is a commensal of the human gastrointestinal tract but during an infection it can grow in blood and be harmful. The mechanisms by how the bacteria grows in blood (human serum) are unknown. The article "RNA-seq and Tn-seq reveal fitness determinants of vancomycin-resistant Enterococcus faecium during growth in human serum" by Zhang et. al uses transcriptome profiling (RNA-Seq) and a transposon mutant library (Tn-Seq) to find genes that contribute to growth of E. faecium in human serum. This project will use the same data as in the article and the main goal is similarily to find genes that contribute to the growth of E. faecium in blood. To achieve that, the goal can be divided into the subgoals seen in the next section.

1.2 Goals
- Assemble the genome of E. faecium
- Evaluate the genome assembly
- Annotate the genome: Annotate the genome by combining the assembled genome and the mapped RNA seq-data.
- Synteny comparison with a closely related genome
- RNA-Seq reads alignment against the assembled genome.
- Reads preprocessing: trimming + quality check (before and after)
- Differential expression analysis between rich medium and heat-inactivated serum
conditions.

1.3 Type of data

In table 1 below the available data is seen. It is described by the type of data, the source of the data, the tools used to create the data and other information regarding the creation of the data that is of relevance.

| Data                   | Type of data   | Source                   | Tool   | File type     | Creation (type of libraries, special adapters, potential issues, etc) |
|------------------------|----------------|----------------------------------------------------|------------------|------------------------------|---------------------------------------|
| Whole genome sequencing (WGS) | Genomic        | *E. faecium* E745 from rectal swab of hospitalized patient | Illumina         |     clean.fq.gz |  Forward and reverse strands |                                                              |
| Whole genome sequencing (WGS) | Genomic        | *E. faecium* E745 from rectal swab of hospitalized patient | PacBio           |   subreads.fastq.gz |                                                                  |
| Whole genome sequencing (WGS) | Genomic        | *E. faecium* E745 from rectal swab of hospitalized patient | Oxford NanoPore  |   fasta.gz |                                                                  |
| RNA-Seq BHI             | Transcriptomic | *E. faecium* E745 from rectal swab of hospitalized patient |   Illumina                 |   fastq.gz (trim_single and trim_paired)     | Grown in rich medium BHI (bhi/control biological replicate 1, 2 and 3)       |
| RNA-Seq Serum          | Transcriptomic | *E. faecium* E745 from rectal swab of hospitalized patient |   Illumina                 |   fastq.gz (trim_single and trim_paired)     | Grown in serum  (serum biological replicate 1, 2 and 3)                                                               
| Tn-Seq BHI             | Transcriptomic | *E. faecium* E745 from rectal swab of hospitalized patient |   Illumina                  |   pass.fastq.gz (trim)   |  Grown in rich medium BHI (bhi/control biological replicate 1, 2 and 3)    |
| Tn-Seq Hserum          | Transcriptomic | *E. faecium* E745 from rectal swab of hospitalized patient |   Illumina                  |   pass.fastq.gz (trim)   |    Grown in heat-inactivated human serum (heat-inactivated serum biological replicate 1,2 and 3)         |
| Tn-Seq Serum           | Transcriptomic | *E. faecium* E745 from rectal swab of hospitalized patient |   Illumina                 |    pass.fastq.gz (trim) | Grown in human serum (serum biological replicate 1,2 and 3)                                         |

Table 1. The available data described by the type of data, the source, the tools used to create the data, the file type and other information regarding the creation of the data that is of relevance.

---

****2. Analyses & softwares****

Table 2 below summarizes the planned analyses and which softwares to use, as well as if that analysis is mandatory to perform or not. The process refers to the processes in the deadlines in table 3 below.

| Process | Specific Analyses            | Type         | Mandatory or Optional | Software           | 
|----|------------------|-------------|----------------------|---------------------------------------|
| Genome Assembly| Genome Assembly with PacBio reads            | PacBio      | Mandatory            | Canu | 
| Genome Assembly| PacBio Assembly evaluation                   | PacBio      | Mandatory            | Quast   | 
| Genome Assembly, RNA trimming| Reads preprocessing: trimming               | Illumina       | Mandatory            | Trimmomatic      | 
| Genome Assembly, RNA trimming| Reads preprocessing: quality check (before and after) | PacBio, Illumina      | Mandatory            | FastQC   | 
| Genome Assembly| Genome assembly with Illumina and Nanopore reads | Illumina, Nanopore | Optional (Counts as 1 extra analysis)| Spades         | 
| Genome Assembly| Assembly evaluation of Illumina and Nanopore genomes | Illumina, Nanopore | Optional | Quast   | 
| Genome Assembly| Assembly evaluation comparison of PacBio assembly vs Illumina/Nanopore assembly | PacBio, Illumina, Nanopore | Optional (Counts as 1 extra analysis)| MUMmerplot    | 
| Annotation| Structural and functional annotation         | Bacteria    | Mandatory            | Prokka                                     | 
| Comparative Genomics | Synteny comparison with a closely related genome |  Illumina           | Mandatory |   ACT         |   
| RNA Mapping | RNA-Seq reads alignment against the assembled genome | Illumina            | Mandatory  |      BWA       | 
| RNA Mapping | Post mapping analysis to sort the BAM alignment file by position | Illumina  | Mandatory  | SAMtools   | 
| Read Counting| Differential expression analysis between rich medium and heat-inactivated serum conditions | Illumina | Mandatory | Htseq   | 
| Differential expression analysis| Differential expression analysis between rich medium and heat-inactivated serum conditions | Illumina | Mandatory | DeSeq2 (R library)       | 


Table 2. Necessary analysis to be performed and what software that will be used to perform it. The process refers to the main step that is being performed, and corresponds to the process in table 3.

---

****3. Timeframe****

In table 3 below the timeframe of the project is shown. More specifically each process has certain dates and hours attached to it, which refers to the planned time to perform the process. In table 3 the softwares that is planned to be used, along with the expected time to run these softwares, are shown as well.

| Date| Hours| Process  | Softwares & Estimated Time |
|-------|----|-----------|---------|
| 28/3  | 2  | Seminar (compulsory)  |
| 01/4  | 4  | GitHub Session  |
| 03/4  | 4  | Project Plan  |
| 03/4  | Deadline: Hand in Project Plan |
| 07/4  | 4  | Genome Assembly PacBio | Reads Quality Control: FASTQ (10 min), Reads preprocessing: Trimmoma (50 min/file, 1 core), Assembly: Canu (4.5 h , 1 core) | 
| 10/4  | 4  | Genome Assembly Illumina/Nanopore  | Illumina Reads Quality Control: FASTQ (10 min), Illumina Reads preprocessing: Trimmoma (50 min/file, 1 core), Illumina Reads Quality Control: FASTQ (10 min), Assembly: Spades (2 h (short + long reads)|
| 22/4  | 4  | Assembly Evaluation  | Quast (15 min/assembly), MUMmerplot (5min, 1 core) |
| 24/5  | Checkpoint 1. Finished with all of the above |
| 25/4  | 4  | Annotation  | Prokka (5 min, 1 core)
| 28/4  | 4  | Comparative genomics | ACT |
| 02/5  | 4  | RNA trimming | Reads Quality Control: FASTQ (10 min),  Reads preprocessing: Trimmoma (50 min/file, 1 core), Reads Quality Control: FASTQ (10 min) |
| 09/5  | 4  | RNA mapping  | BWA: Paired end reads: 30 min (1 core), Single reads: 15 min (1 core), SAMtools
| 13/5  | Checkpoint 2. Finished with all of the above |
| 14/5  | 4  | Read counting  | Htseq: Paired end reads: 2-7 h! (1 core), Single reads: 10 min (1 core)|
| 15/5  | 4  | Differential Expression Analysis | DeSeq2 (R library) (A few minutes usually)  |
| 18/5  | Checkpoint 3. Finished with all of the above |
| 20/5  | 4  | Wiki |
| 23/5  | 4  | Wiki |
| 23/5  | Deadline: Hand in GitHub |
| 27/5  | Deadline: Hand in Presentation |
| 28/5  | 7  | Project Presentations  |

Table 2. Timeframe of the project, including dates, number of hours, processes, softwares and expected runtimes of the softwares.

Time bottlenecks:
- PacBio genome assembly with Canu (4.5 h)
- Illumina/Nanopore genome assembly with Spades (2h)
- Read counting (2-7 h)

---

****4. Data management plan****

The data will be organized into different subfolders of the folder "data" within the directory Genome_Analysis. There will be one subfolder for metadata, one for raw_data and one for trimmed_data. See picture below.


<img width="150" alt="Skärmavbild 2025-04-01 kl  11 35 48" src="https://github.com/user-attachments/assets/2da77186-1343-49c8-9ea7-7c44431fe68f" />

The code and the data will be stored separately, where the code will be linked to the GitHub-repository for version control. The code files should be named as follows: number_process_description_sh. An annotation script would for example look as follows: 01_annotation_prokka.sh. In this case number = 01 (since it's the first file of this kind), process = annotation and description = prokka.

The raw data files will keep its original name and be accessed through symbolic links. The remaining data files will be named as follows: date_SRR_datatype_seqtype_source.extension. A trimmed PacBio read file could for example look like this: 20250402_SRR758089_trimmed_WGS_pacbio.fastq.gz









