# Introduction 
This project is inspired by the paper Zhang et al., 2017 which investigated how Enterococcus faecium adapts to growth in nutrient deficient environments such as human serum. Their study combined genome assembly, RNA-seq and Tn-seq to identify genes involved in virulence, carbohydrate metabolism, and nucleotide biosynthesis. They concluded that purine/pyrimidine synthesis pathways and certain transporters are essential for growth in serum and thereby causing systemic infection.

# Goal 
The aim of this project is to reproduce and validate key findings from Zhang et al. (2017) by reimplementing a similar analysis pipeline. This pipeline goes from raw sequencing data preprocessing, through assembly and annotation, to RNA mapping and expression analysis. By doing so, the evidence can be strengthened for that metabolic genes such as purD and pyrK_2 are essential for survival in the bloodstream.

# 01 Preprocessing

## Purpose
Preprocessing is the first step in many sequencing pipelines. This step aims to prepare raw data for downstream analysis. This typically involves removing low-quality reads, filtering out contamination and artifacts and trimming adapters. For this project, the primary goal was to ensure that the data is as clean and reliable as possible before proceeding with further downstream analysis. 

## Method
For this assignment, data from Illumina, Nanopore and PacBio sequencing were provided. However, FastQC was only applied to the Illumina data, as it is designed for short-read technologies and not suitable for the long-read output of PacBio. 

The following settings and parameters were used in the script:
 
**Paired-end reads:** Both R1 (forward) and R2 (reverse) were used.   
**Output:** FastQC produced both HTML and ZIP reports.  
**Adapter trimming:** No additional adapter trimming was done, as adapters had already been removed in an earlier step.  

## Results
The FastQC analysis report provided several scores and quality measures: 

**Per Sequence Quality Scores:**  
  - Both R1 and R2 reads had high average **Phred scores**, indicating low error rates and consistent sequence quality. The single, sharp peak in the distribution confirms this.  

**Per Base Sequence Content:**  
  - The nucleotide distribution was balanced, with **A, T, C, G** present at expected levels across all positions, suggesting no significant biases or technical artifacts.  

**Per Sequence GC Content:**  
  - The GC content distribution closely followed the theoretical curve, centered around **40%**, indicating no evidence of contamination or mixed sample sources.  

**Per Base N Content:**  
  - No unknown bases (**N**) were present, confirming high data quality.  

**Sequence Length Distribution:**  
  - The reads were consistently trimmed, with the majority falling between **89-91 bp** in length.  

**Sequence Duplication Levels:**  
  - Around **80%** of the sequences were unique, indicating minimal PCR amplification artifacts or over-sequencing of specific fragments.  

**Overrepresented Sequences:**  
  - No significant overrepresented sequences or residual adapters were detected which confirms that the trimming was effective.  

## Conclusion
Overall the Illumina data passed all quality checks, indicating that it is suitable for downstream analysis without further preprocessing.

# 02 Genome Assembly  

## Purpose 

Genome assembly is the procedure in which an entire genome is constructed from the sequencing data. Ideally the end result are long contiguous data that represent the genome with few errors and gaps. In this section, both the assembly of the PacBio data and Illumina data (which was interpolated with Nanopore in a hybrid assembly) are discussed. The purpose of doing both assemblies is to try and find the best assembly to continue further using in the pipeline. 

## Method 
Two different genome assemblies were done and those were from the PacBio data, and then from the Illumina data. The Pacbio assembly was done with the Canu software and the latter was performed with the imported spades.py scripts. 

### Pacbio assembly 
The PacBio assembly was performed with a bash script and parallelised with slurm. 

The specific parameters and settings were: 
**Genome size:** Genome size was set to 3.0 m bps, which is approximately the bp size of E745. 

**Pacbio-raw:** This flag tells Canu that the reads are raw sub reads which have high error rates but long read lengths. This makes the software use more aggressive error correction. 

**Number of cores**: Number of cores to work on this job was set to 4. 

**Error and output logs:** Error logs and output logs are produced. 
 
### Illumina hybrid assembly with Nanopore 
**Paired-end reads:** Both R1 (forward) and R2 (reverse) reads were used. 

**Nanopore-flag:** The --Nanopore flag ensures that spades will take the Nanopore data into account. 

**Careful:** The careful mode increases runtime but decreases the risk of mismatches. 

**coverage:** The --cov-cutoff-auto option removes low coverage contigs which will reduce noise. 

**K-mer-sizes:** -k 21,33,55,77,99,127 were set to ensure both short and long contigs can be captured by Spades. 

## Results 
In this section, the results from both assemblies are presented. 

### PacBio assembly 
The genome assembly for the PacBio data was successful. Several index files were produced but most importantly the entire assembled genome. Also, the trimmed reads and corrected files were also produced which provides another area for further analysis. 

### Illumina and Nanopore hybrid assembly 
The main result was the contigs.fasta file and also the scaffolds.fasta. The scaffolds.fasta files contain larger unbound sequences connected by gaps where the sequence is uncertain or missing. 

## Conclusion
Both assemblies were successful and the next step, namely 03 assembly evaluation is prepared for. 

# 03 Assembly evaluation 

## Purpose 
The purpose of assembly evaluation is to assess the quality, completeness, and accuracy of the assembled genome. This step checks for contiguity, correctness, and contamination, ensuring that the assembly accurately represents the original genome before further analysis. 

## method 

The assembly evaluation step was performed for both the assembled genomes. The software used was QUAST. 

### PacBio assembly evaluation 
Standard settings for parameters were used i.e. left at default. The command that ran the script was: python "$quastpath" "$target" -o "$output_directory"

### Illumina and Nanopore hybrid assembly evaluation 
The same command was run for this assembly, with the only difference being a reference to the Nanopore data. 

## Results
Reports from both evaluations were produced and analysed in order to determine which assembly to proceed forward with. 

### PacBio assembly report 
9 contigs were reported to have been assembled, as well as a GC-content of around 39%. The entire size of the reported genome was closely similar to the study performed by Zhang et al., and likewise the largest contig was of similar size. This largest contig is most likely the entire bacterial chromosome, which is a good result. The N50, N90, L50 and L90 scores were noted. 

### Illumina and Nanopore assembly report 
In total, 90 contigs were reported, suggesting a highly fragmented assembly. GC-score was reportedly 37 % and the largest contig did not match the largest contig (likely the chromosome) in the article by Zhang et al. As with the previous assembly, the different statistical scores were also noted. 

## Conclusion and discussion
The Pacbio assembly was chosen to be the assembly to continue with due to multiple reasons. Firstly, it had a GC-score nearer the ideal score (around 38-39% for E-faecium). Secondly, it had 9 contigs, whereas the hybrid assembly had 90 contigs. Handling 90 contigs will likely be problematic in further downstream analysis as the reads might have gaps or be collapsed, meaning that there is a loss of information. Thirdly, the hybrid assembly's largest contig was not even half the size of the largest contig found in the article and in the PacBio assembly. This might also cause further issues as the boundary between plasmids and the chromosome might be harder to detect. Lastly, on all statistical scores, the PacBio assembly performed better. 

For all of the above mentioned reasons, the PacBio assembly was determined to be the genome to proceed forward with. 

# 04 Structural annotation 

## Purpose 
The purpose of annotation is to identify genes, functional elements, and other genomic features in the assembled genome. 

## Method 
The annotation was performed using **Prokka**, a popular tool for rapid bacterial genome annotation. The following parameters and settings were chosen, which may have influenced the results:  

**--genus Enterococcus** and **--species faecium** were specified to guide Prokka in choosing the most relevant databases for gene prediction. This can improve the specificity of functional annotations, but may introduce bias if the assembly contains sequences from contaminants.  

**Kingdom:**  
The **--kingdom Bacteria** flag was used to restrict the search space to known bacterial genes, reducing false positive hits from other domains.  

**Use Genus-Specific Models:**  
The **--usegenus** flag enables the use of genus-specific HMM models for more accurate gene calling. This can improve the sensitivity for known Enterococcus genes but may miss novel or divergent genes.  

## Results 
The Prokka annotation software produced several results that could be further used for more structural studies. In this case, the file **efaecium_pacbio.gff** was identified to be an important file to be outputted. Upon manual inspection, several interesting genes were found through the **productt** labelling, such as the gene providing vancyomin resistance. Also, 3118 coding genes were found which corresponds similarly to the articles 3027 found coding genes. This is important since this shows that thus far the results seem reasonable. 

## Conclusion 
The annotation seemed to have been successful and multiple files were produced which could be used for further structural and functional analysis. However, due to the aims of this project, any of these steps were not proceeded with as the focus was to map the RNA and do differential expression analysis. 

# 05 Comparative Genomics

## Purpose 
The purpose of this step was to compare the assembled genome against a whole complete reference genome to see differences and similarities. 

## Method 

The genome comparison was performed using the **MUMmer** software. Flags used are the following: 

** --maxmatch** which was used in nucmer to identify exact matches. This is important so that both small and large structural variations can be captured. 

** nucmer** Which is the alignment method inside the software. 

** delta-filter -1** flag was used to only get 1 to 1 alignments which will hopefully reduce noise and keep fragmented matches. 

##
The results came in a wide range of formats but most importantly, the graphs of the mummer plots showing the alignments. Here, we could observe that almost half of the alignments were a perfect match with the reference genome. The other half were also an identical match, but reversed however. The exact cause of this is not known. 

## Conclusion 

We see that the alignments showed positive results in that the assembled genome was very similar to the reference genome. The only notable exceptions are a few mismatches (less than 1 in 100) and that the other half was reversed. A theory as to why that could have been is that the starting points of the assembly may have differed. 

## 06 RNA trimming 

## Purpose 
In order to successfully map the RNA-data to the assembled genome it possibly has to be trimmed first. This is in order to remove low quality sequences, artefacts, contamination, adapters etc. It is also important to do quality check before and after trimming since the trimming step might reduce the amount of valuable information and in some cases reduce the quality of the data. 

## Method 
The RNA data from both BH and Serum was available in 3 different test series each, totalling to 6 series. In order to see if trimming this data with trimmomatic improves their quality, FastQC is used to quality check before- and after the trimming step. The specific parameters and settings of trimmomatic are shown below: 

**Paired-end Mode:** The **PE** option was used to process paired-end reads which makes the software generate both paired and unpaired output files. 

**Adapter Removal:** The **ILLUMINACLIP** option was set to **TruSeq3-PE-2.fa:2:30:10**, which uses the **TruSeq3** adapter file with the following settings:  

**2** Minimum number of adapter matches to trigger trimming.  

**30** Maximum mismatch rate allowed for a partial match.  

**10** Minimum length of the adapter match required for clipping.  

**LEADING:3** and **TRAILING:3** remove low-quality bases (below a Phred score of 3) from the start and end of each read.  

**SLIDINGWINDOW:4:20** applies a 4-base sliding window, trimming when the average quality within the window drops below 20.  
  
**MINLEN:50** removes reads shorter than 50 bases after trimming, thus reducing noise from short low-quality fragments.  

These settings both have advantages and disadvantages. The sliding window and base trimming setting makes it so that low-quality tails are removed while the entire read is not discarded. In an ideal case, the read quality will remain the same. The risk of this is the opposite, namely that the read quality is strictly decreased. The Adapter clipping setting further reduces downstream errors, such as contamination and noise. However, there is a risk that the **MINLEN:50** also cuts of some relevant shorter transcripts. Lastly, the **LEADING:3** and **TRAILING:3** are quite careful and they might sometimes not remove low quality bases if there is a high variance in quality. 

## Results 
After using **trimmomatic**, **FastQC** was once again used to produce a report of the quality. No significant changes were reported in the quality scores, and equally many reports from the untrimmed data to the trimmed data showed slight improvements. However, when examining the file sizes after trimming, it was shown that most of the trimmed data only contained 50-85% of the original data, which varied between files.  

## Conclusion
Since no apparent advantages were gained after trimming the RNA-data, the untrimmed was kept for further downstream analysis. This decision was also influenced by the diminished file sizes of the trimmed sets which raised concerns that important information may have been lost in the trimming step.

# 07 RNA-mapping 

## Purpose 
The purpose of RNA mapping is to align RNA-seq reads to a reference genome which allow for quantification of gene expression and differential expression analysis. 

## Method  
The RNA mapping was performed using **BWA** and **Samtools**. The purpose of this step was to align the RNA-seq reads from each sample to the **Enterococcus faecium** reference genome and generate sorted and indexed BAM files for downstream analysis. Several specific settings and parameters were chosen for this run:  

**Reference Genome:** The reference used for alignment was **e_faecium.contigs.fasta**, which was generated from the PacBio assembly.  

**File Management:**  
- SAM files were converted to BAM format with **samtools view -Sb** for more efficient storage and faster processing.  
- Temporary SAM and unsorted BAM files were deleted to reduce storage space.  
- The BAM files were then sorted with **samtools sort**, which arranges the alignments by genomic coordinate, making downstream analyses faster and more memory-efficient.  

**Indexing:** The final sorted BAM files were indexed with **samtools index**. 

**Sample Organization:** Separate output directories were created for **Serum** and **BH** samples, keeping the data organized and making it easier to compare different experimental conditions later.  

**Filename extraction:** The **basename** command with **cut -d_ -f3** was used to extract the sample names from the raw FASTQ which ensured more automation and ease of storage. 

# 08 Read counting 

## Purpose 

The purpose of read counting is to quantify the number of RNA-seq reads mapped to each gene or transcript. This is to provide a quantitive measurement of gene expression levels for differential expression analysis. 

## Method 

### Preproccessing the GGF-file 
Before the read counting script was to be run, the resulting GFF file from the previous step needed to be edited so that it conformed to GFT standards. This is important, since the **HTSeq** software expects one of the inputs to be of GFT-standard. The **grep** command was used to identify characters which did not make the GFF compatible. In the end, the cleaned GFF-file was able to be passed in the software as a GFT-file. 

### Main pipeline 
The read counting was performed using the **HTSeq** library. This is a software designed for counting RNA-seq reads that overlap with the annotated genomic features. The following settings and parameters were used in the script: 

**Sorted Bam files:** The **--format bam** option was used to specify that the input files are the sorted BAM files from the previous step. 

**Sorting Order:** The **--order pos** option indicates that the BAM files are position-sorted, which improves processing speed and memory efficiency.  

**Strandedness:** The **--stranded no** option was used, meaning the reads are assumed to be unstranded. 

**Feature Type:** The **--type CDS** option limits the counting to **CDS** (coding sequences), excluding non-coding elements like rRNA or tRNA. This was chosen due to the interest being in the coding regions. 

**Feature ID Attribute:** The **--idattr ID** option specifies that the **ID** attribute from the GFF file should be used to identify features. 

## Results 
The resulting analysis took more than 4 hours after the job had left the queue to begin working. In the end, 6 .txt files with the read counts were generated, with 3 being from the serum and the other from the BH. 

## Conclusion 
The files were generated successfully after a long processing time with 8 cores. This prompts the question as to whether anything in the algorithms in the software could be further investigated in the future. 

# 09 Differential expression analysis 

## Purpose 
The purpose is to quantify gene expression and compare the expression levels between BH and Serum conditions in Enterococcus faecium. This step follows read counting and allows us to identify which genes are up or downregulated between the two environments.

## Method 
The analysis was done locally in R using DESeq2. Six count files (three BH and three Serum) were merged into a matrix, and the groups were labeled. Genes with very low counts were filtered out.

DESeq2 handled normalization automatically. A variance-stabilizing transformation (VST) was applied to make the data easier to visualize. Gene names and product descriptions were extracted from the GFF file. Then, the average expression per group was calculated, and the top 10 upregulated genes in each group were selected by sorting the expression difference (Serum - BH). These genes were visualized in heatmaps using both gene names and product names.

## Results 
The DESeq2 results showed strong expression differences between BH and Serum. Purine biosynthesis genes (purH, purL, purQ, purC) were clearly upregulated in Serum, matching the findings in Zhang et al. (2017).

PCA plots showed that the samples clustered by condition. Heatmaps of the top 10 genes also showed clear group differences. The volcano plot confirmed that many genes had both high fold change and strong significance.
![Top 10 genes upregulated in Serum](https://github.com/user-attachments/files/20439712/Top10_Upregulated_in_Serum_vs_BH_geneONLY.pdf)

**Figure 1.** Heatmap showing the top 10 genes upregulated in *Serum*. Most of the genes are involved in purine biosynthesis and nutrient transport.

![Top 10 genes upregulated in BH](https://github.com/user-attachments/files/20439713/Top10_Upregulated_in_BH_vs_Serum_geneONLY.pdf)

**Figure 2.** Heatmap showing the top 10 genes upregulated in *BH*. The majority are linked to fatty acid metabolism and energy production.

| **Serum – Gene ID**   | **Gene name** | **Product**                                                                | **BH – Gene ID**     | **Gene name** | **Product**                                                      |
|-----------------------|---------------|-----------------------------------------------------------------------------|-----------------------|---------------|-------------------------------------------------------------------|
| EFEADKAH_02307        |               | Oligopeptide ABC superfamily ATP-binding cassette transporter, binding prot. | EFEADKAH_00193        |               | Hexose kinase, 1-phosphofructokinase family protein              |
| EFEADKAH_00582        | purH          | Bifunctional purine biosynthesis protein PurH                              | EFEADKAH_00194        |               | PTS system fructose-specific transporter subunit IIABC          |
| EFEADKAH_00585        |               | Amidophosphoribosyltransferase                                              | EFEADKAH_00831        | accA          | Acetyl-CoA carboxylase, carboxyl transferase subunit alpha      |
| purC                  | purC          | Phosphoribosylaminoimidazole-succinocarboxamide synthase                    | EFEADKAH_00832        | accD          | Acetyl-CoA carboxylase, carboxyl transferase subunit beta       |
| purQ                  | purQ          | Phosphoribosylformylglycinamidine synthase I                                | EFEADKAH_00833        |               | Acetyl-CoA carboxylase, biotin carboxylase subunit              |
| purL                  | purL          | Phosphoribosylformylglycinamidine synthase II                               | EFEADKAH_00835        |               | Acetyl-CoA carboxylase, biotin carboxyl carrier protein         |
| EFEADKAH_00586        | purL          | Phosphoribosylformylglycinamidine synthase II                               | EFEADKAH_00836        |               | Beta-ketoacyl-acyl-carrier-protein synthase II                  |
| purH                  | purH          | Bifunctional purine biosynthesis protein PurH                              | EFEADKAH_00837        |               | 3-oxoacyl-ACP reductase                                          |
| EFEADKAH_00581        |               | Phosphoribosylamine--glycine ligase                                         | EFEADKAH_00838        |               | Malonyl CoA–acyl carrier protein transacylase                   |
| EFEADKAH_00584        |               | Phosphoribosylformylglycinamidine cyclo-ligase                              | EFEADKAH_00839        |               | Acyl carrier protein                                             |


## Conclusion 
The differential expression analysis shows that genes involved in de novo purine biosynthesis (including purH, purL, purQ, and purC) are strongly upregulated in Serum compared to BH. this is similar to the findings in Zhang et al. (2017). This supports the hypothesis that Enterococcus faecium must synthesize purines when exogenous sources are limited in the bloodstream environment.

# Extra questions for grade 4 
### 1) 
The FASTQ file starts with a header line that begins with the sign @ that contains the read ID, which is often denoted as /1 or /2 to denote the forward or reverse read of a pair. After this, we find the line of nucleotide sequences (A, T, G, C) and lastly a line of quality scores, where each base is represented by a single ASCII character corresponding to its Pshred score. 

### 2) Read pre-processing is when we do either of the following: trim the low quality bases, adapter removal, filtering out reads that are too short or are high in uncertainty (often denoted N) and if we work with k-mers, we can also do error correction. 

### 3) 

Some usual quality measurements are the following: Q per base, distribution of mean Q per read, GC content (optimally 35-50%) where we look at the true distribution and the expected, the sequence length distribution, adapter content and duplication levels. 

### 4) 
To assemble genomic outputs means to "stitch" the reads back together in order to form a coherent representation of how the true genome looks like. The output is a fasta files which contains contigs and sometimes scaffolds. 

### 5) 
We can immediately get reports of N50/L50 curves, total assembly size in bp, how many contigs we have, GC content visualised and coverage distribution per reads. 

###6) 
We can get graph statistics and error rates before and after. 

### 7) 
If we use an assembler that uses OLC algorithm (such as Canu) on long read data, we expect to get few contigs for bacteria. This amount should be anywhere from 6 to 20, but that depends on how many plasmids the single chromosome bacteria has.

If we however use a software that uses the De Bruijn algorithm for short reads (from for example Illumina), we expect to get many contigs. 

To finally answer how many contigs we expect, then I would say that in an ideal case we would get as many contigs as we have chromosomes and plasmids. However, this is not always the case and we may end up with more fragments. Therefore, we expect a bit more contigs in reality than what should be ideal. 

### 8) 
A unitig is an unclear path in an assembly graph that has no branching. A contig is a sequence that is produced by merging unitigs when solving branch path issues. A scaffold is multiple contigs that are aligned and have gap placeholders. 


### 9) 
No absolutely not. Different algorithms will have different outputs and computational time. Also, the choice of parameters also have an effect on the output. 

### 10) 
98% of reference bases are covered by 1 or more read(s), and on average each covered base is sequenced 40 times.

### 11) 
Yes we could see N (which means ambiguous or unclear base) but also IUPAC codes which is R = G or C and Y = A or T. 

### 12) 
N50: length L such that 50% of assembly is in contigs ≥ L
Total assembly size vs. expected genome size (completeness inference)
Duplication rate: percentage of duplicated BUSCOs 

### 13) 
Did not use any reference assembly. 

### 14) I had more contigs (compared to Zhang et Al) which is unfortunate and I had more coding regions (seen after functional annotation). I did however get roughly the same size of the chromosome. I did not compare with any reference assembly. 

### 18) 
Structural annotation finds genomic elements that are genes, exons, introns and regulatory regions by location their positions on the DNA sequence. Functional annotation however assigns genomic sequences to biological roles such as enzymes and metabolic pathways to some predicted feature. 

### 19) 
Annotation software usually protein coding regions, tRNA, rRNA, noncoding RNA and repeats. The RNA is usually more easy to predict since they tend to be very conserved. Protein coding regions can be more dynamic however and of lower confidence when sequenced. In order to be more trusting of the results, multiple performance measures need to be assessed to give a more confident answer. 

### 20) 
Eukaryotic functional annotation is hard because genes often contain multiple exons and introns, undergo alternative splicing and have huge regulatory regions. This makes it harder to define complete open reading frames. Additionally, eukaryotic proteins frequently undergo post-translational modifications which the prokaryotes not do. 

### 21) 
By using BLAST or benchmarking against a reference proteome helps validate annotation accuracy and discover missing or misannotated genes. Metrics like annotation coverage (percentage of genes with at least one functional assignment) and annotation depth (average number of terms per gene) also provide insight into completeness and specificity.

### 22) 
BLAST+ includes blastn for nucleotide vs. nucleotide comparisons, blastp for protein vs. protein, blastx for translated nucleotide vs. protein, tblastn for protein vs. translated nucleotide, and tblastx for translated nucleotide vs. translated nucleotide.

### 23) 
The output format we choose impacts how easily results can be parsed, filtered and integrated into downstream pipelines. Plain text, XML or JSONa are some of the alternatives.  Tabular format is compact and script‐friendly while XML or JSON preserves hierarchical information useful for complex result analyses or visualization.

### 25) 
SAM files are the readable in plain text and in a tab-separated format for storing read alignments. It contains fields such as read name, mapping position, CIGAR string, mapping quality and optional tags for alignment metadata. BAM files are the binary, compressed equivalent of SAM. They take up less storage, support fast random access via indexing and reduce thread overhead in large‐scale analyses. In practice, working with BAM files is preferred because they streamline storage and computational performance without losing any alignment information

### 26) 
BH: ERR1797972: 98.59%
BH: ERR1797973: 98.65%
BH: ERR1797974: 98.64%
Serum: ERR1797969: 98.25%
Serum: ERR1797970: 98.35%
Serum: ERR1797971: 98.30%

### 27) 
Coverage varies widely, indicating uneven sequencing depth—some regions are highly covered while others are poorly covered or nearly unmapped. This could be because of biases in library prep, repetitive regions, or biological variation.

### 28) No they are similar and only differ slightly in coverage and in percentage of reads mapped to them. 

### 29) We don’t have enough replicates or samples, so the statistics won’t be strong or reliable. But from just looking at the read counts, we can still see which genes are present, which ones are more expressed, and if something stands out a lot between the conditions.

### 30) 
<img width="713" alt="Skärmavbild 2025-05-22 kl  22 44 58" src="https://github.com/user-attachments/assets/19a513ed-ce8a-434a-aee7-8a448d6e7541" />

The histogram shows that most genes have low expression levels, while a few genes are highly expressed. This is typical for RNA-seq data and indicates that the sequencing captured both broadly and specifically expressed genes. The majority of genes are covered with at least some reads which indicates that most of them are expressed to some extent. 

### 31) It is hard to determine the extent of the differences between my expression analysis and the articles because the key fundamental difference in the approach I used and that I used DEseq2 for that analysis and they used another software. I did however get a difference in expression for purine genes such as purQ, purH, purL and purC, which is in line with their findings, namely that these types of genes would be activated in Serum. However, I could also make my plots better in order to be able to extract more valuable information but the general trend is the same. 

### 32) BH and Serum cluster completely apart in the PCA, so replicates are solid and the expression clearly differs between conditions. The heatmap shows that Serum-upregulated genes are low in BH across the board. The volcano plot confirms it too – lots of genes with high log2FC and strong significance.

### 33) 
I sorted the results based on expression difference between groups (Serum – BH), not p-value. This way I could find the genes that were most strongly upregulated in either condition, which is more biologically relevant for visualisation and follow-up.

### 34) 
Yes, normalization is needed to account for differences in sequencing depth and RNA composition across samples. DESeq handles this automatically by calculating size factors, which normalize counts based on the median ratio method. So I didn’t have to do it manually.

