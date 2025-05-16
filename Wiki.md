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

### Pacbio assembly 

### Illumina and Nanopore hybrid assembly 

