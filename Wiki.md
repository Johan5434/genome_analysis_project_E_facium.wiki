Hi and welcome to the wiki. 

Here the purpose, methods, results and analysis for each pipeline step will be motivated. 

# 01 Preprocessing

## Purpose
Preprocessing is the first step in any sequencing pipeline and aims to prepare raw data for downstream analysis. This typically involves removing low-quality reads, filtering out contamination and artifacts, and trimming adapters. For this project, the primary goal was to ensure that the data is as clean and reliable as possible before proceeding with mapping and assembly.

## Method
For this assignment, data from **Illumina**, **Nanopore**, and **PacBio** sequencing platforms were provided. However, **FastQC** was only applied to the Illumina data, as it is designed for short-read technologies and not suitable for the long-read output of **PacBio**. 

**Illumina Data:**
- **Paired-end reads:** Both R1 (forward) and R2 (reverse) reads were included in the analysis.  
- **Output:** FastQC produced both HTML and ZIP reports.  
- **Adapter trimming:** No additional adapter trimming was done, as adapters had already been removed in an earlier step.  

## Results
The FastQC analysis produced several key quality metrics:

- **Per Sequence Quality Scores:**  
  - Both R1 and R2 reads had high average **Phred scores**, indicating low error rates and consistent sequence quality. The single, sharp peak in the distribution confirms this.  

- **Per Base Sequence Content:**  
  - The nucleotide distribution was balanced, with **A, T, C, G** present at expected levels across all positions, suggesting no significant biases or technical artifacts.  

- **Per Sequence GC Content:**  
  - The GC content distribution closely followed the theoretical curve, centered around **40%**, indicating no evidence of contamination or mixed sample sources.  

- **Per Base N Content:**  
  - No unknown bases (**N**) were present, confirming high data quality.  

- **Sequence Length Distribution:**  
  - The reads were consistently trimmed, with the majority falling between **89-91 bp** in length.  

- **Sequence Duplication Levels:**  
  - Around **80%** of the sequences were unique, indicating minimal PCR amplification artifacts or over-sequencing of specific fragments.  

- **Overrepresented Sequences:**  
  - No significant overrepresented sequences or residual adapters were detected, confirming that the trimming was effective.  

## Conclusion
Overall, the Illumina data passed all quality checks, indicating that it is suitable for downstream analysis without further preprocessing. The consistently high base quality, uniform read lengths, and lack of contamination make this data a reliable input for the next steps in the pipeline.
