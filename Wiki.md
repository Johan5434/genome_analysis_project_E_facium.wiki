Hi and welcome to the wiki. 

Here the purpose, methods, results and analysis for each pipeline step will be motivated. 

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
The Pacbio assembly was chosen to be the assembly to continue with due to multiple reasons. Firstly, it had a GC-score nearer the ideal score (between 40-55%). Secondly, it had 9 contigs, whereas the hybrid assembly had 90 contigs. Handling 90 contigs will likely be problematic in further downstream analysis as the reads might have gaps or be collapsed, meaning that there is a loss of information. Thirdly, the hybrid assembly's largest contig was not even half the size of the largest contig found in the article and in the PacBio assembly. This might also cause further issues as the boundary between plasmids and the chromosome might be harder to detect. Lastly, on all statistical scores, the PacBio assembly performed better. 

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

**Paired-end Mode:** The **PE** option was used to process paired-end reads, generating both paired and unpaired output files. 

**Adapter Removal:** The **ILLUMINACLIP** option was set to **TruSeq3-PE-2.fa:2:30:10**, which uses the **TruSeq3** adapter file with the following settings:  
**2** - Minimum number of adapter matches to trigger clipping.  
**30** - Maximum mismatch rate allowed for a partial match.  
**10** - Minimum length of the adapter match required for clipping.  
**Quality Trimming:**  
**LEADING:3** and **`TRAILING:3`** remove low-quality bases (below a Phred score of 3) from the start and end of each read.  
**SLIDINGWINDOW:4:20** applies a 4-base sliding window, trimming when the average quality within the window drops below 20.  
**Minimum Length:**  
**`MINLEN:50`** removes reads shorter than 50 bases after trimming, reducing noise from short, low-quality fragments.  


These settings have both advantages and disadvantages. The sliding window approach and base trimming ensure that low-quality tails are removed without discarding entire reads which hopefully improved the overall read quality. Adapter clipping further reduces downstream mapping errors and contamination. However, the **MINLEN:50** cutoff may remove some biologically relevant short transcripts, potentially impacting downstream RNA-seq analysis. The **LEADING:3** and **TRAILING:3** settings are also quite permissive and might not fully remove low-quality bases if the quality is highly variable.

## Results 
After using **trimmomatic**, **FastQC** was once again used to produce a report of the quality. No significant changes were reported in the quality scores, and equally many reports from the untrimmed data to the trimmed data showed slight improvements. However, when examining the file sizes after trimming, it was clear that most of the trimmed data only contained 50-85% of the original data. 

## Conclusion
Since no apparent advantages were gained after trimming the RNA-data, the untrimmed was kept for further downstream analysis. This decision was also influenced by the diminished file sizes of the trimmed sets which raised concerns that important information may have been lost in the trimming step.

# 07 RNA-mapping 

## Purpose 
The purpose of RNA mapping is to align RNA-seq reads to a reference genome which allow for quantification of gene expression and differential expression analysis. 

## Method  
The RNA mapping was performed using **BWA** and **Samtools**. The purpose of this step was to align the RNA-seq reads from each sample to the **Enterococcus faecium** reference genome and generate sorted and indexed BAM files for downstream analysis. Several specific settings and parameters were chosen for this run:  

**Reference Genome:** The reference used for alignment was **e_faecium.contigs.fasta**, which was generated from the PacBio assembly. This ensures that the reads are mapped to the correct genomic context.  

**Paired-End Mapping:** The **`bwa mem`** algorithm was used with the **`-t 4`** flag, specifying 4 threads per alignment, which helps speed up the process. The algorithm is optimized for long reads and paired-end data, making it suitable for the trimmed Illumina RNA-seq reads.  

**File Management:**  
- SAM files were converted to BAM format with **`samtools view -Sb`** for more efficient storage and faster processing.  
- Temporary SAM and unsorted BAM files were deleted to reduce storage space.  
- The BAM files were then sorted with **`samtools sort`**, which arranges the alignments by genomic coordinate, making downstream analyses like variant calling faster and more memory-efficient.  

**Indexing:** The final sorted BAM files were indexed with **`samtools index`**, allowing for rapid random access during downstream analyses.  

**Sample Organization:** Separate output directories were created for **Serum** and **BH** samples, keeping the data organized and making it easier to compare different experimental conditions later.  

**Sample Batching:** A loop structure was used to process each sample separately, reducing redundancy in the script and making it easier to expand to additional samples if needed.  

**Filename Parsing:** The **`basename`** command with **`cut -d_ -f3`** was used to extract the sample names from the raw FASTQ filenames, ensuring that the output files have consistent and informative names.  

---

### **Potential Impact of These Settings:**  

These settings are generally well-chosen for the task. The use of **`bwa mem`** with multiple threads improves alignment speed, while the conversion to BAM format reduces file size and increases processing speed for downstream steps. The use of **`samtools sort`** ensures that the data is in the correct order for further analyses like variant calling or expression quantification. However, the lack of **`-M`** or **`-R`** flags for **`bwa mem`** means that PCR duplicates are not marked, which could be a concern if PCR amplification was part of the library preparation.

