## Questions to get a 4: 

### Reads quality control 

1. What is the structure of a FASTQ file? How is the quality of the data stored in the FASTQ files and how are paired reads identified? 
A FASTQ file has four lines per read where the first line is the sequence identifier that starts with a “@”. The second line contains the raw nucleotide sequence (A, T, G, C). The third line starts with a “-” or “+” and contains the sequence identifier once again. The fourth line contains the quality score (Phred score) encoded using ASCII. A higher score corresponds to a higher confidence in the base call. Paired reads are identified by that a second file is given containing the reverse strands, having the same headers in the same order as the first FASTQ file.

2. What is read preprocessing? 
Reads preprocessing is about cleaning raw reads before assembly or mapping. There are several steps that can be done in this step and some read types require more preprocessing than others. Examples of read preprocessing steps include trimming low-quality ends, removing amplification adapters and removing contaminants from the data.

3. What parameters are of interest when looking into read quality? 
One parameter is the sequence quality per base, the phred score, where a high phred score corresponds to high probability of the base being correct. Another parameter is the GC-content per sequence.

### Genome Assembly 

4. What does it mean to assemble genomic reads and what should the output be? 
It means to reconstruct the original genome from overlapping short and/or long reads. The output should be a set of contigs/scaffolds representing the genome of the organism. Ideally you would like the output to have the same number of contigs as the number of chromosomes or plasmids that the organism has. The output should be in FASTA format.

5. What information can you get from the plots and reports given by the assembler (if you get any)? 
You can get the number of contigs and scaffolds, the largest contig, statistics like N50 and N90 and coverage statistics. You can also get information about the total assembly length and GC-content of the assembly.

6. What intermediate steps generate informative output about the assembly? 
When using Canu it first does read correction (a form of preprocessing step) which improves the accuracy of the raw data. The reads are then trimmed to remove adapters, low quality regions and short reads. Then the genome is assembled. All of these intermediate steps produce data about error rates, quality of reads, graph complexity among other things which are stored in log files.

7. How many contigs do you expect? How many do you obtain? 
I expect the output to have the same number of contigs as the number of chromosomes or plasmids that the organism has. I obtained 8 contigs when running Canu on PacBio data. According to the article (article 1) the organism has 1 chromosome and 6 plasmids. Canu has therefore identified one contig “two much”, but that is not unusual. This can be due to sequencing errors, repeats or low coverage. The number therefore depends on the quality of the data, the read length, the assembler and the genome complexity. 

8. What are “contigs”, “unitigs” and “scaffolds”? 
A contig is a continuous sequence assembled without any gaps.
A unitig is a stretch of a DNA-sequence, where all reads agree on one path, and there are no conflicting paths based on the read data.
A scaffold is an ordered and oriented set of contigs, with gaps (Ns) between them


9. Do you expect the same result between different assemblers, for the same data? 
I do not necessarily expect the same result from the different assemblers. Different assemblers use different algorithms and use varying parameters and error correction methods. Therefore the result can vary in contig number, length and N50 among other things.

10. What does it mean that coverage of a genome is 98% at depth of 40X? 
It means that 98% of all base positions in the genome are covered by at least 40 reads.

11. Would you expect to see other letters than A, T, G, C in the DNA sequence of an assembly? If so, what would they mean? 
Yes, other letters are possible. In that case, they represent that the true base is unknown. N means that i could be A, T, C or G and other letters like R says that it could be either A or G.


### Assembly evaluation 

12. What are the measures that we can use to summarize the quality of an assembly? Name and explain at least three. 
N50: The length of a contig such that 50% of the genome consists of contigs of this size or longer.
L50: The count of the smallest number of contigs that is needed to reach 50% of the genome length.
Total length: The total length of the assembly. Ideally it should match the expected genome size.

13. How does your assembly compare with the reference assembly? What could have caused the differences? 
My assembly contains 8 contigs (Canu assembly using PacBio data) while the reference assembly contains 1 chromosome and 6 plasmids. The extra contig I’ve got can be the result of that another assembler was used, other parameters were used etc. The total length of the assembled genome was 3,120,557 base pairs in my case and the longest contig was 2,763,567 base pairs. That corresponds well to the article which states that the chromosome has a length of 2,765,010 bp.

14. Do you think your assembly is better/worse than the public one? 
I would guess that my assembly is worse than the public one since I only tested using two assemblers and used very basic variables when running the algorithm.


### Annotation 

18. What is the difference between structural and functional annotation? 
Structural annotation identifies genomic features such as genes, exons/introns, promoter etc and where on the genome they are located. Functional annotation then sets a biological meaning to regions identified by structural annotation. The functional annotation describes the biological function of the genetic element.

19. What types of features are detected by the software? Would you trust the prediction of some features over others and why? 
The annotation software that was used was Prokka. It uses different tools and is therefore able to find different types of features. These features include coding regions, t-RNA-genes, rRNA genes, signal leader peptides and non-coding RNA. Since tRNA and rRNA are highly conserved I would trust the prediction of tRNA-coding genes and rRNA-coding genes a lot. However, regions labeled "hypothetical protein" I would not at all trust as much since it only means that the region might be a protein. It is labeled that because of no known homologs or only weak matches and might not even be a protein coding region.

20. Why is it more difficult to do the functional annotation in eukaryotic genomes? 
This is because the gene structure of eukaryotes is much more complex. Eukaryotic genes are often divided into several exons with introns in between. Alternative splicing also makes it possible for one gene to produce multiple proteins which complicates annotation a lot. In contrast, bacterial genomes are usually uninterrupted open reading frames without splicing.

21. How can you evaluate the quality of the obtained functional annotation? 
BUSCO stands for benchmarking universal single-copy orthologs and is a useful tool that checks for the presence of genes that are expected in the lineage of the organism you are annotating. High BUSCO completeness indicates that the annotation captures most functional genes. You can also review the annotation statistic and see if the percentage of genes with assigned function matches the expectations for that organism. 

### Homology search 

22. What available variants of Blast+ are out there and what type of query/database do they use?
 - Blastn: Searches in a nucleotide database using a nucleotide query sequence.
- Blastp: Searches a protein database using a protein query.
- Blastx: Searches a protein database with a a translated nucleotide query sequence.
- Tblastn: Searches in a translated nucleotide database with a protein query.
- Tblastx: Searches in a translated nucleotide database with a translated nucleotide query sequence.

23. How relevant is the output format that you choose? 
The output format is very important depending on what the application is. Sometimes you want a format that directly is human readable and sometimes it needs to be in a certain format because it is required by following bioinformatic analysis. Examples of formats include pairwise format, XML Blast output format, tabular format and sequence alignment/map format (SAM).


### Mapping 

25. What are SAM files and what information can we find in them? How are BAM files different from SAM files and why do we always want to have BAM instead of SAM files? 
SAM files stands for sequence alignment map files and are text-files that contain information about how well reads align to a reference genome or assembly. More specifically they include the read name, a description of the alignment, the read quality, mapping positions and uniqueness of the alignment among othe things. BAM files are the binary (compressed) version of SAM files which are much smaller in size and indexed. This makes them take upp less storage space, and are faster to work with when continuing and doing more analysis like read counting.

26. What percentage of your reads map back to your contigs? Why do you think that is?
For all replicates for both BH and Serum between 98.25% and 98.65% of the reads map back to the genome assembly by PacBio. The high mapping rate indicates that the assembly is highly complete and representative of the real genome. It is normal for a small fraction of the reads to not map which can be due to several factors. There could be sequencing errors in the reads or there could be incomplete regions or gaps in the assembly. BWA might have discarded those reads if they were below a certain mapping threshold. 

27. What do you interpret from your read coverage differences across the genome? 

By using the following commands the read coverage for each replicate was shown (this is for replicate BH_ERR1797972). 

`module load bioinfo-tools`

`module load samtools`

`samtools coverage BH_ERR1797972_sorted.bam`

<img width="861" alt="Skärmavbild 2025-05-09 kl  11 54 08" src="https://github.com/user-attachments/assets/6eb5e79d-b57e-4b7a-9cb6-2031dd2a850c" />

For BH_ERR1797973 the results were the following.

<img width="850" alt="Skärmavbild 2025-05-15 kl  10 10 18" src="https://github.com/user-attachments/assets/69f38247-a07f-4068-bec6-42d16e337fbf" />

For BH_ERR1797974 the results were the following.

<img width="861" alt="Skärmavbild 2025-05-15 kl  10 13 31" src="https://github.com/user-attachments/assets/c3a83ad5-07e2-486f-bb7c-fde5c8164bc4" />

For Serum_ERR1797969 the results were the following.

<img width="861" alt="Skärmavbild 2025-05-15 kl  10 18 39" src="https://github.com/user-attachments/assets/8b18b739-c96a-4e87-a7e6-c658c007ce11" />

For Serum_ERR1797970 the results were the following.

<img width="861" alt="Skärmavbild 2025-05-15 kl  10 21 44" src="https://github.com/user-attachments/assets/c3102db5-2d6d-40e6-ad14-9b82e4e6df62" />

For Serum_ERR1797971 the results were the following.

<img width="870" alt="Skärmavbild 2025-05-15 kl  10 24 36" src="https://github.com/user-attachments/assets/786e7266-140d-4e61-8296-ee11ea72f375" />

When doing DNA mapping you want equal read coverage across the whole genome. However, when performing RNA mapping it is normal that the read coverge varies since different genes are expressed in different amount and especially in different conditions. Higher read coverage corresponds to a higher gene expression level, whilst low or no coverage in a region corresponds to that the gene is not or barely expressed under that condition.

For all replicates and under both conditions the read coverage for contig 1 (the largest contig / the chromosome) was much higher than the other contigs. That means that genes in that contig are expressed in much higher levels than genes in the other contigs. When comparing the read coverage for contig 1 between Serum and BHI it is also possible to see that the read coverage is higher for BHI than for Serum. That means that the total gene expression level is higher in BHI than in Serum. That is also realistic since BHI is a richer medium where the bacteria can have more processes ongoing, while it has to save more energy and stop unnecessary processes in the Serum.

28. Do you see big differences between replicates? 
The read depth varies a bit between replicates as can be seen in the pictures in question 27 above. The read coverage for the largest contig is 847 for BH_ERR1797974 and 937 for BH_ERR1797973. However, that read coverage is still higher than the read coverage for the largest contig in all replicates of Serum.

### Read counting 

30. What is the distribution of the counts per gene (plot a histogram of read counts per gene)? Are most genes expressed? How many counts would indicate that a gene is expressed? 

For all replicates for both BHI and Serum I created a histogram showing the read counts per gene. The replicates within BHI and Serum had very similar read count histograms respectively but the read counts between BHI and Serum differed a bit. This is the read count histogram for Serum_ERR1797969:

<img width="805" alt="Skärmavbild 2025-05-14 kl  11 38 14" src="https://github.com/user-attachments/assets/8f0f3458-6782-4bb1-bc98-40bb900d631b" />

It can be seen that most genes are not expressed (as there is a large peak at read count 0). This is normal for RNA-seq as most genes should not be expressed or very low expressed at a certain condition in a given cell. Only a few genes have very high read counts and are expressed a lot, which is also what we expect.

How many counts that indicate that a gene is expressed can vary but the read count should roughly be at least 10 for a gene to be expressed. In the graph above a few genes were highly expressed reaching read count over 100 000. 

The following graph shows the read count histogram for BH_ERR1797972

<img width="776" alt="Skärmavbild 2025-05-14 kl  11 28 56" src="https://github.com/user-attachments/assets/4ef1d04e-40c3-4488-a520-03e3c277a932" />

The overall shape of the histogram is similair but it can be seen that the read counts are a bit different for some genes which are expressed in much higher amounts than in Serum. This indicated that some genes are differently expressed between BH and Serum.

### Expression analyses 

31. If your expression results differ from those in the published article, why could it be? 
As described in section 4 the genes that I found to be least expresses in Serum compared to in BHI were lacC_1, acpA and fabD which aligns with the results from the article. However, for the genes that were most expressed in Serum compared to in BHI I found other genes at the top compared to the article. In both cases the genes were within the pur-family and from the same gene-cluster. They all are part of the purine-biosynthesis (See section 4.7.1). It is therefore not surprising that many of these genes are expressed together. The reason I found other pur-genes at the top compared to the article is likely due to that different methods/models and parameters have been used when performing the assembly, annotation, RNA mapping, read counting and differential expression analysis. Different methods, thresholds or parameters in for example the read mapping could result in different results.

32. How do the different samples and replicates cluster together? 
As seen by the PCA plot in the wiki about Differential expression, the samples from BHI and the samples from Serum are far apart from each other, suggesting differential expression. The replicates of BHI cluster together and the replicates of Serum also cluster together, which is expected since they should have roughly the same expression levels of genes.

33. How did you sort your differential expression results? Why? 
I sorted my differential expression results based on log2FoldChange since that is a measurement of how differently expressed genes were in Serum compared to in BHI. I also filtered out the results with padj-values above 0.001, since that means that these results were not statistically significant. I chose the same thresholds as the article. See section 4.7.1.

34. Do you need a normalization step? What would you normalize against? Does DESeq do it? 
Yes, in order to be able to compare different studies with each other the results of the differential expression analysis has to be normalized. This is due to that different studies could use different library sizes and have varying sequencing depths among other things. If I were to normalize the results manually a good idea would be to normalize it against the library size. However, deseq2 has a built in normalization step which accounts for specific size-factors like library size and composition of the sample. The results of log2FoldChange and padj are normalized.

## Questions to get a 5: 

### Reads quality control 

1. How is the quality of your data? 
When doing FastQC on the Illumina DNA data the per-base quality scores were consistently high (above Q30). GC content was 37% for both forward and reverse Illumina reads and no sequence was flagged as poor quality. Therefore the quality of the Illumina data seems to be of high quality. The Illumina RNA data was also quality checked with FastQC. See the discussion about the quality of that data in sections 4.2-4.4.

2. How important is read preprocessing for downstream analyses and why? 
Read preprocessing removes adapters and low-quality regions and therefore prevents errors in downstream analyses such as assembly, mapping or annotation. It is very important for de novo assembly.

3. What can generate the “fails” in FastQC that you observe in your data? Can these cause any problems during subsequent analyses? 
Low-quality-bases at read ends (especially in Illumina) can generate failures. Other sources can be adapter contamination, poor GC distribution and overrepresented sequences such as primers or repeats. These issues can cause poor assemblies, misaligned reads and incorrect annotations. However, for RNA it is normal to observe some fails since we expect different genes to be expressed in different amount. That will not lead to any problems in subsequent analysis.

### Reads preprocessing 

4. How many reads have been discarded after trimming? 
After preprocessing the Illumina DNA reads for genome assembly with Trimmomatic, 99.98% of the input paired-end reads survived. The discarded reads were all on the reverse strand, meaning that all forward reads survived the trimming but 0.02% of the reverse reads were discarded. However, for the unpaired reads a majority of the reads were discarded for the forward reads and all reads were discarded for the reverse reads.

(For the RNA replicates it trimmed down only 0.00-0.06% of the replicates, which also is a very small part of the replicates.)

5. How can this affect your future analyses and results? 
The reason for the trimming to trim such a small part of the DNA and RNA reads was because the data had already been trimmed actually. Because the trim was so small the future analyses won’t be affected very much in this case. This was true both for the Illumina DNA data as well as the Illumina RNA reads.

6. How is the quality of your data after trimming? 
The quality of the data after trimming was once again evaluated using FastQC for the Illumina DNA data. However, the quality report after trimming was actually worse than the report before trimming. This is likely because the data was not raw, but instead trimmed from the beginning. Similarily the RNA data did not improve after trimming either, as it was already trimmed. See section 4.4 for a more in depth analysis on that.

7. What quality threshold did you choose for the leading/trailing/slidingwindow parameters, and why? 
When trimming both the DNA reads and the RNA replicates I chose the following quality thresholds for the parameters:
Leading: 3
Trailing: 3
Slidingwindow: 4:15
The quality threshold for leading and trailing were chosen to 3 since that means that Trimmomatic removes low-quality bases from the start if the quality score is below 3, and does the same for the end. A slidingwindow of 4:15 means that it trims when a 4-base window drops below an average quality score of 15.

### Genome Assembly 

8. What are the k-mers? What are the problems and benefits of choosing a small or a large k-mer? 
K-mers are short DNA sequences of length k used in assembly graphs. Small k-mers are better for low coverage and tolerates more errors. However it increases graph complexity and leads to more false connections. A large k-mer reduces the number of false paths in the graph but may miss overlaps in low-coverage regions.

9. Some assemblers can include a read-correction step before doing the assembly. What is this step doing? 
This step identifies and corrects sequencing errors. It uses the frequency of k-mers and overlaps to find and fix mismatches or insertions, which increases the accuracy of the assembly.

### Annotation
 
10. How many features of each kind are detected in your contigs? Do you detect the same number of features as the authors? How do they differ? 
From my annotation using Prokka I detected 3135573 bases, 9 contigs, 3118 CDS (Coding DNA sequences), 18 rRNA, 70 tRNA and 1 tmRNA.

The annotated genome from the article is available at NCBI. The following numbers are shown there:

<img width="541" alt="Skärmavbild 2025-05-15 kl  16 02 09" src="https://github.com/user-attachments/assets/98beb274-9020-4c45-b842-5257ecab865a" />

They detected 18 rRNA in total which aligns with my annotation using Prokka. They also found 3076 CDS and 71 tRNA which is similar to the number I found but not quite the same. They also found 4 ncRNAs and I found 1 tmRNA. The tmRNA is a however a form of ncRNA. 

11. How many genes are annotated as ‘hypothetical protein’? Why is that so? How would you tackle that problem? 
1372 genes are annotated as 'hypothetical protein'. This is not unusual for prokaryotic genomes. One reason is that these sequences don't match any known protein in the databases Prokka is using for annotation. Prokka relies on curated databases and if a gene has no strong homology it says "hypothetical protein". Also, many of these genes may be real but we do not know yet what they do. To improve the annotation we could use more broader tools like BLAST or InterProScan. BLASTp could be used against NCBI or Swiss-prot to maybe find more matches. InterProScan could also be used to detect conserved domains (even if the full function still is unknown).

### Homology search 

14. What is the e-value and the bitscore? How do they relate to your database’s size? Do we expect low or high values of e-values and bitscores for the best blast matches? 
The e-value is an estimate of how many hits with a certain score you would expect just by random chance when searching in a database of a particular size. The e-value gets higher as the size of the database increases. The bitscore on the other hand is sort of a normalized version of the e-value and is independent of the size of the database. It is the required size of the sequence database in which the current match could be found just by random chance. For the best blast matches we expect low e-values (which mean that they are significantly important) and a high bitscore which corresponds to a strong alignment quality.

### Mapping 

15. What can cause mRNA reads not to map properly to genes in the chromosome? Do you expect this to differ between prokaryotic and eukaryotic projects? 
Low quality reads due to sequencing errors or poor base quality can lead to mismatches when mapping with a reference genome. In my case I used my own assembly of PacBio data as reference for the mapping. If there are errors in that assembly it will also lead to that mRNA reads can not map properly. Artefacts from library preparation and sequencing adapters can also interfere with mapping. I expect these factors not to differ that much between prokaryotic and eukaroytic projects. However, in eukaryotes if mRNA reads come from several exons that have been spliced it is difficult to map them back to the reference genome. For eukaryotes we therefore need a spliced alignment to use as a reference. This is generally not a problem in prokaryotes.

16. Why can there be reads that don’t align to genes? How does that relate to the type of sequencing data you are mapping? 
It may be because the reference genome is incomplete or has not been fully annotated. It could also be due to sequencing errors or low quality reads. Reads with repetitive sequences or genes from certain gene families (such as rRNA) may map to multiple locations, which lead to that many aligners discard them completely. Aligners have a certain threshold for the length of the reads and if the reads are below that, they will not be aligned to any genes. The aligners have this setting to make sure that most alignments actually are true and not just caused by random chance, but this also results in some short reads remaining unmapped. The type of sequencing data can vary between stranded/unstranded, paired end/single end reads, if they are poly(A)-selected or if the reads come from a total RNA-seq including tRNA and non-coding RNAs etc. For example stranded libraries might improve mapping to genes.


### Expression analyses 

17. What effect and implications does the p-value selection have on the expression results? 
The chosen p-value threshold determines which genes that are considered significantly differentially expressed. With a less stringent p-value (a higher p-value) more genes will pass the cutoff. However, that also increases the false positives, genes that had different expression levels just by random chance and not because of the different conditions. A more stringent p-value (a lower p-value) decreases the number of genes that pass the cutoff which leads to a lower amount of false positives. However, this instead increases the amount of false negatives, genes that were differently expressed but not enough to pass the threshold. The optimal p-value depends on the application of the differential expression analysis and if less false positives or less false negatives is prioritized. In my differential expression analysis I chose to use the q-value instead of the p-value (see question 18). I chose the q-value threshold to be 0.001 to be able to compare with the article who also had a q-value of 0.001.

18. What is the q-value and how does it differ from the p-value? Which one should you use to determine if the result is statistically significant? 
With differential expression analysis we test thousand of hypothesis simultaneously and 5% will end up with a significant p-value of < 0.05 just by chance. The q-value is a sort of adjusted p-value that is corrected for multiple testing to control the false positives. It controls the False Discovery Rate (FDR) with Benjamini-Hochberg correction. I should use the q-value to determine if the result is statistically significant. When running Deseq2 it gives me the "padj"-value which essentially is the q-value.

19. What would you do to increase the statistical power of your expression analysis?
To increase the statistical power of the expression analysis I could increase the number of replicates in order to reduce variance and increase the detection power. I should of course also use as high quality RNA reads and reference genome as possible. I could also filter out genes with low counts in order to reduce noise from these weakly expressed genes.
