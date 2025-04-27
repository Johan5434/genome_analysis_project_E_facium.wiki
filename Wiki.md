| date / stuff done / comments |
|------------------------------|
| **2 april** <br><br>
Downloaded the metadata which the authors uploaded to database as TSV file. Wrote two python scripts which first converted this file to csv file, then another which splitted these metadata files into three new csv files depending on their biological category. This was done to organise the data into distinct categories. The categories are: tRNA in serum and tRNA in BHI (i.e not serum) and then sequenced RNA. 
| **3 april** <br><br>
| **4 april** <br><br>
Finalized the bash script for the PacBio genome assembly. All came out well and received 9 contigs. 
| **5 april** <br><br>
| **6 april** <br><br>
Wrote bash script and performed FastQC checking of the Illumina data as well as genome assembly of the Illumina with Nanopore using spades hybrid assembly. Also, the FastQC checks with the illumina data was very successful. 
| **7 april** <br><br>
| **8 april** <br><br>
| **10 april** <br><br>
Started working on quast script for doing the assembly evaluation. Using bash and slurm but cannot make it work 
| **11 april** <br><br>
Finished the bash script and found the above mentioned reason why it did not work at first (path issues). The reports for both the illumina (assembled with Nanopore in combination) and pacbio came out. 

The quast result provided insights into as to why the pacbio assembly is more preferable to further work on in this case: 
N50 - Pacbio had ~275000 , while the illumina had had ~150000. We see that for the pacbio, a greater part of the sequenced data is contained in a longer unbroken sequence (config) compared to with the illumina case. 

Contigs - Pacbio had 9, while illumina had 43. This makes the illumina data harder to further analyse as we might firstly have problems with interpreting forwards and reverse reads together. Pacbio had 9 contigs. This makes it likely that the Pacbio sequencing managed to capture the entire chromosome and the length of that chromosome is also comparable to the length of the chromosome in which the researchers found in their experiments. 

L50 - illumina had 6, and pacbio had 1. 

L90 - Illumina had 17, while pacbio had 2. 

This is important, since this shows how many contigs need to be accounted for in order to cover 50% respectively 90% of the genome. This makes the case that Pacbio is the more suitable dataset to make an assembly with and further analyse. 

All in all, the pacbio dataset will be used to further analyse E-Faecium due to the difficulties in using the Illumina dataset. 
| **12 april** <br><br>
| **23 april** <br><br>
| **25 april** <br><br>
| **26 april** <br><br>

