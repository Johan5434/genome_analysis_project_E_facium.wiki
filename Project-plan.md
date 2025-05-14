| Table of contents           |
|-----------------------------|
| 1. Goals of the project     |
| 2. Article summary          |
| 3. Overview of work sessions|
| 4. Softwares     |

## 1. Goal of the project 
The goal of the project is to replicate the study performed by Zhang et al. (2017)  in their research on vancomycin-resistant Enterococcus faecium using RNA-seq and Tn-seq and evaluate any potential flaws with either this projects method or the authors conclusion. This will done by performing a genome assembly with PacBio reads, evaluate the assembly, conduct structural and functional annotation, compare synteny with a closely related genome, preprocess and quality-check the reads, align RNA‑seq data against the assembled genome, and analyze differential expression between growth in rich medium and heat-inactivated serum. Additional goals include assembling with Illumina and Nanopore reads, further assembly evaluations, plasmid identification, SNP calling, assessing antibiotic resistance, and identifying essential genes for growth in human serum via Tn‑seq data.


## 2. Article summary 
**Paper I: RNA-seq and Tn-seq reveal fitness determinants of vancomycin-resistant Enterococcus faecium during growth in human serum**

In this study, Zhang et al. investigate the genetic mechanisms that enable **Enterococcus faecium** which is a gut commensal and that is an emerging multidrug-resistant pathogen, to survive and proliferate in human blood. The authors performed a genome assembly using a combination of PacBio, Illumina, and Nanopore sequencing technologies and applied **RNA-seq** to compare gene expression profiles between growth in rich medium and human serum. Additionally, **Tn-seq** was employed to identify genes essential for fitness in serum and that reveals pathways involved in nucleotide biosynthesis and carbohydrate that uptake play crucial roles in its survival. The study provides knowledge of the mechanisms of **E. faecium** survivability in human gut biome which suggests potential targets for new antimicrobial strategies.

## 3. Overview of work sessions 

| Date   | Time | Activity                    |
|--------|------|-----------------------------|
| 28/3   | 4 h  | Compulsory Seminar         |
| 01/4   | 4 h  | Compulsory GitHub          |
| 03/4   |    | Project plan                 |
| 07/4   | 4 h  | Genome assembly (Pacbio)   |
| 10/4   | 4 h  | Genome assembly
| 10/4   | 4 h  | Assembly evaluation        |
| 25/4   | 4 h  | Annotation                 |
| 28/4   | 4 h  | Comparative genomics       |
| 05/5   | 4 h  | Annotation                 |
| 02/5   | 4 h  | RNA-trimming (reads quality control, preprocessing, reads quality control)|  
| 09/5   | 4 h  | Read mapping               |             
| 14/5   | 4 h  | Read counting              |
| 15/5   | 4 h  | DE analysis                |
| 20/5   | 4 h  | Extra                      |
| 23/5   | 4 h  | Wiki                       |
| 28/5   | 4 h  | Presentation               |
| 30/6   | 4 h  | Project presentations      |

## 4. Data Management Plan and Directory Structure
### Type of Samples

The genomic data originates from the clinical isolate E745 of vancomycin‐resistant *Enterococcus faecium*, obtained from a rectal swab during routine surveillance. The RNA-seq data was generated from cultures grown in rich medium (BHI) and in heat-inactivated human serum, enabling a comparison of gene expression under these two conditions.

### Types of Data

The project data is divided between genomic data and transcriptomic data.

**Genomic Data:**  
This includes whole-genome sequencing (WGS) data obtained from three sequencing platforms: PacBio long reads, Nanopore long reads, and Illumina short reads. The PacBio data is provided in native subreads format, while the Illumina data is in FASTQ format.

**Transcriptomic Data:**  
RNA-seq data was generated from *E. faecium* cultures grown under two different conditions (rich medium and human serum) using Illumina technology. These files are in FASTQ format and will be used for differential gene expression analysis.

The total volume of raw data is expected to increase as additional analyses (such as Tn-seq) contribute new files throughout the project workflow.

### Data Management

This section outlines the strategy for data storage and organization. All code and data are kept in separate directories, and the code is version-controlled via GitHub. File follows the following format: 

**Code Files:**  
Scripts should be named following the pattern: `order_operation_description.sh`. For instance, a preprocessing script might be named `01_preprocessing_trimming.sh`, where "01" indicates the first step, "preprocessing" is the operation type, and "trimming" describes the task.

**Data Files:**  
Data files are named as follows: `YYYYMMDD_SRRxxxx_datatype_seqtype_source.extension`. For example, a trimmed Illumina read file could be named `20240323_SRR6058604_trimmed_WGS_illumina.fastq.gz`, where:
* **YYYYMMDD** represents the date of processing.
* **SRRxxxx** is the unique sample identifier.
* **datatype** specifies the processing state.
* **seqtype** indicates the type of sequencing data.
* **source** specifies the platform.

Raw data files are preserved in their original form and accessed through symbolic links to ensure traceability and reproducibility.

## Handling metadata 
Handling of metadata was done by converting downloading and converting the original TSV file, use python to convert to CSV format, then automatically categorising each entry using a Python script. The metadata was divided based on experimental conditions: entries containing “Tn‑Seq” in the submitted_ftp field were split into two groups according to whether “BHI” or “Serum” was present, while entries without “Tn‑Seq” were assumed to be RNA‑seq data. Among the RNA‑seq entries, those named of tRNA were separated from the others. This approach ensured that the 25 experiments were systematically organised into distinct biological categories. 
## Directory Structure

.
├── analyses  
│   ├── 01_preprocessing  
│   ├── 02_genome_assembly  
│   └── 03_structural_annotation  
├── code  
│   ├── preprocessing_scripts  
│   ├── assembly_scripts  
│   ├── annotation_scripts  
│   ├── differential_expression_scripts  
│   └── various_other_scripts  
├── data  
│   ├── metadata  
│   │   └── sample_information.csv  
│   ├── raw_data  
│   │   ├── Illumina  
│   │   │   ├── 20240323_SRRXXXX_WGS_illumina.fastq.gz  
│   │   │   └── ...  
│   │   ├── Nanopore  
│   │   │   └── E745_all.fasta.gz  
│   │   └── PacBio  
│   │       └── m131023_233432_...subreads.fastq.gz  
│   └── preprocessed_data  
│       ├── trimmed_data  
│       │   └── 20240323_SRRXXXX_trimmed_WGS_illumina.fastq.gz  
│       └── quality_checked  
├── documents  
│   └── project_plan.md  
├── folders_structure.txt  
└── README.md

## 5. Softwares
* **GitHub** For version control and documentation of project development.
* **FastQC** To quickly check the quality of raw sequence data before further analysis.
* **Trimmomatic** To trim adapter sequences and low-quality bases from RNA sequences. 
* **Canu** For de novo assembly of genome data from long-read technologies Pacbio. 
* **Spades** For extra analysis for with Illumina/Nanopore. 
* **BWA** For RNA mapping and to map the reads to the assembled genome. 
* **MUMmer** For genome comparison
* **Quast** For assembly evaluation. 
* **Prokka**  For rapid and automated genome annotation.
* **FeatureCounts** To count reads per gene from mapped RNA sequences.
* **DESeq2** To perform differential expression analysis and identify significant changes in gene expression.
* **Samtools** To sort and index the alignment.
* **Artemis comparison tool (ACT)** For visualisation between DNA sequences obtained from BLAST.   

