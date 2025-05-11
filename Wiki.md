| date / stuff done / comments |
|------------------------------|
| **2 april** <br><br>Downloaded the metadata which the authors uploaded to database as TSV file. Wrote two python scripts which first converted this file to csv file, then another which splitted these metadata files into three new csv files depending on their biological category. This was done to organise the data into distinct categories. The categories are: tRNA in serum and tRNA in BHI (i.e not serum) and then sequenced RNA. |
| **3 april** <br><br> |
| **4 april** <br><br>Finalized the bash script for the PacBio genome assembly. All came out well and received 9 contigs. |
| **5 april** <br><br> |
| **6 april** <br><br>Wrote bash script and performed FastQC checking of the Illumina data as well as genome assembly of the Illumina with Nanopore using spades hybrid assembly. Also, the FastQC checks with the illumina data was very successful. |
| **7 april** <br><br> |
| **8 april** <br><br> |
| **10 april** <br><br>Started working on quast script for doing the assembly evaluation. Using bash and slurm but cannot make it work |
| **11 april** <br><br>Finished the bash script and found the above mentioned reason why it did not work at first (path issues). The reports for both the illumina (assembled with Nanopore in combination) and pacbio came out.  <br><br>The quast result provided insights into as to why the pacbio assembly is more preferable to further work on in this case:  <br><br>N50 - Pacbio had ~275000 , while the illumina had had ~150000. We see that for the pacbio, a greater part of the sequenced data is contained in a longer unbroken sequence (config) compared to with the illumina case.  <br><br>Contigs - Pacbio had 9, while illumina had 43. This makes the illumina data harder to further analyse as we might firstly have problems with interpreting forwards and reverse reads together. Pacbio had 9 contigs. This makes it likely that the Pacbio sequencing managed to capture the entire chromosome and the length of that chromosome is also comparable to the length of the chromosome in which the researchers found in their experiments.  <br><br>L50 - illumina had 6, and pacbio had 1.  <br><br>L90 - Illumina had 17, while pacbio had 2.  <br><br>This is important, since this shows how many contigs need to be accounted for in order to cover 50% respectively 90% of the genome. This makes the case that Pacbio is the more suitable dataset to make an assembly with and further analyse.  <br><br>All in all, the pacbio dataset will be used to further analyse E-Faecium due to the difficulties in using the Illumina dataset. |
| **12 april** <br><br> |
| **23 april** <br><br>Completed genome annotation using Prokka, found several interesting things.  <br><br>The pacbio assembly contains 9 contigs, with roughly the same amount of bps as the authors Zhang et al.. 3118 coding genes were found.  18 rRNA, 70 tRNA and 1 tmRNA were also found.  <br><br>I managed to achieve files covering the entire genome and several files were achieved. Also, Genbank annotations were found and by searching for "product" in a GFF3 file, the two vancyomin genes mainly contribution to resistance were identified and located (located contig, id and place in sequential order).  <br><br>Contrary to my presumptions, vanA was not the name of the gene cluster to be identified as the culprit of vancyomin resistance, but rather vanB. Also identified two DfrD gene variants which apparently also have something to do with the resistance. |
| **25 april** <br><br> |
| **26 april** <br><br>Started working on syntheni comparison script |
| **26 april** <br><br> |
| **29 april** <br><br>Had a brief look at the syntheni comparison script but nothing productive. Found (asked chatgpt and it kindly provided two links from ncbi) a closely related genome to do syntheni comparison with. The command I ran is here:  <br><br>wget https://ftp.ncbi.nlm.nih.gov/genomes/all/GCF/000/174/395/GCF_000174395.2_ASM17439v2/GCF_000174395.2_ASM17439v2_genomic.fna.gz  <br><br>wget https://ftp.ncbi.nlm.nih.gov/genomes/all/GCF/000/174/395/GCF_000174395.2_ASM17439v2/GCF_000174395.2_ASM17439v2_genomic.gff.gz |
| **26 april** <br><br> |
| **1 maj** <br><br>was not very productive this day |
| **1 maj** <br><br> |
| **1 maj** <br><br> |
| **5 maj** <br><br>Finalized the syntheni comparison script and sent it to batch with 8 cores and using the MUMmer software. However this was uneccesary since it took approximately 11 seconds to complete. MUMmer output showed great similarity between reference genome and my genome |
| **8 maj** <br><br> |
Finalized RNA-trimming script and ran it, producing fastqc results for both before and after trimming with trimmomatic 

| **10 maj** <br><br> |
Revisited the trimming step from 8 maj, and noticed that something was off with the quality and quantity. 

Firstly, I noticed that the quality did in fact increase after trimming the RNA data. However, half of the files failed to be reported on by fastqc which I thought was weird. 

Therefore, started looking into as why that could be. Noticed after running ls -lh *.fastq.gz > (report_before/after_serum/bh).txt , which produced neat results of the file sizes. Saw that the sizes of the files are reduced by at best 50%, at worst 90% and most of the cases around 80%, which to me suggests why fastqc couldn't report on small and weird files. 

Will therefore start looking in to the parameters of trimmomatic. 
| **11 maj** <br><br> |
From the investigation yesterday, found the reason why trimmomatic was weird. Had reseted some parameters. 

Started looking in to side by side comparison between the trimmed sets and the raw data. About half of the reports state no difference. The other half, states a slight difference. In this case, two thirds of this slight difference is in favour of the newly trimmed sets. This is mostly from GC count, per base sequence content and sequence length distribution. The last third, is in favour of the none trimmed sets. 

Overall, the trimming seems to have done no particular big changes but show a slight improvement. 
| **12 maj** <br><br> |



