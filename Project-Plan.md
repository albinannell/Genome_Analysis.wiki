****Project Plan****

**1. Overview** 

1.1 Background and Goals: The Gram-positive bacterium E. faecium is a frequent cause of bloodstream infections in hospitalized patients. The bacteria is a commensal of the human gastrointestinal tract but during an infection it can grow in blood and be harmful. The mechanisms by how the bacteria grows in blood (human serum) are unknown. The goal of this project is therefore to find genes that contribute to growth of E. faecium in human serum. This is done using transcriptome profiling (RNA-Seq) and by sequencing a transposon mutant library (Tn-Seq).

1.2 Type of sample
1.3 Type of data

---

****2. Which analyses/softwares****

Table 1 below summarizes the planned analyses and which softwares to use, as well as if that analysis is mandatory to perform or not. The process refers to the processes in the deadlines in table 2 below.

| Process | Specific Analyses                                      | Type         | Mandatory or Optional | Software                                    | Installed       |
|----|------------------|-------------|----------------------|---------------------------------------|----------------|
| Genome Assembly| Genome Assembly with PacBio reads            | PacBio      | Mandatory            | Spades?? (står spades på s44 men flye på s41) | UPPMAX         |
| Genome Assembly| PacBio Assembly evaluation                   | PacBio      | Mandatory            | CheckM? (Finns massa olika)               | UPPMAX         |
| Genome Assembly| Reads preprocessing: trimming               | ?           | Mandatory            | Trimmomatic (bara för Illumina?)           | UPPMAX         |
| Genome Assembly| Reads preprocessing: quality check (before and after) | ?       | Mandatory            | FastQC (bara för Illumina?)                | UPPMAX         |
| Genome Assembly| Genome assembly with Illumina and Nanopore reads | Illumina, Nanopore | Optional | Spades?                                     | UPPMAX         |
| Genome Assembly| Assembly evaluation of Illumina and Nanopore genomes | Illumina, Nanopore | Optional | Quast, MUMmerplot? (Finns massa olika)     | UPPMAX         |
| Annotation| Structural and functional annotation         | Bacteria    | Mandatory            | Prokka                                     | Locally, UPPMAX |
| Comparative Genomics | Synteny comparison with a closely related genome |             | Mandatory            |                                            |                |
| RNA Mapping | RNA-Seq reads alignment against the assembled genome |             | Mandatory            |        BWA                       | UPPMAX          |
| Read Counting| Differential expression analysis between rich medium and heat-inactivated serum conditions | Comparison | Mandatory | Htseq                                      | UPPMAX         |

Table 1. Necessary analysis to be performed and what software that will be used to perform it. The process refers to the main step that is being performed, and corresponds to the process in table 2.

---

****3. timeframe****

In table 2 below the timeframe of the project is shown.

| Date| Hours| Process  | Softwares & Estimated Time |
|-------|----|-----------|---------|
| 28/3  | 2  | Seminar (compulsory)  |
| 01/4  | 4  | GitHub Session  |
| 03/4  | 4  | Project Plan  |
| 03/4  | Deadline: Hand in Project Plan |
| 07/4  | 4  | Genome Assembly PacBio | Reads Quality Control: FASTQ (10 min), Reads preprocessing: Trimmoma (50 min/file, 1 core), Assembly: Spades (2 h (short + long reads), 1 core) | 
| 10/4  | 4  | Genome Assembly Illumina/Nanopore  | 
| 22/4  | 4  | Assembly Evaluation  | Quast? (15 min/assembly) |
| 24/5  | Checkpoint 1. Finished with all of the above |
| 25/4  | 4  | Annotation  | Prokka (5 min, 1 core)
| 28/4  | 4  | Comparative genomics | ?  |
| 02/5  | 4  | RNA trimming | ? |
| 09/5  | 4  | RNA mapping  | BWA: Paired end reads: 30 min (1 core), Single reads: 15 min (1 core)
| 13/5  | Checkpoint 2. Finished with all of the above |
| 14/5  | 4  | Read counting  | ???? |
| 15/5  | 4  | Differential Expression Analysis | Htseq: Paired end reads: 2-7 h! (1 core), Single reads: 10 min (1 core) |
| 20/5  | 4  | Wiki  |
| 23/5  | 4  | Wiki |
| 23/5  | Checkpoint 3. Finished with all of the above |
| 23/5  | Deadline: Hand in GitHub |
| 27/5  | Deadline: Hand in Presentation |
| 28/5  | 7  | Project Presentations  |

Table 2. Timeframe of the project


Time bottlenecks:
- Gene assembly with Spades (2h per assembly?)
- Differential expression analysis (2-7 h)

---

****4. Data management plan****
I will organize the data into different subfolders of the folder "data" within the directory Genome_Analysis. There will be one subfolder for metadata, one for raw_data and one for trimmed_data. See picture below
<img width="150" alt="Skärmavbild 2025-04-01 kl  11 35 48" src="https://github.com/user-attachments/assets/2da77186-1343-49c8-9ea7-7c44431fe68f" />

Organizing your working directory








