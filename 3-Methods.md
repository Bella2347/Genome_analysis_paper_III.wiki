# 3.1 Assembly
The assembly was done using Canu using [this](https://github.com/Bella2347/Genome_analysis_paper_III/blob/master/code/1_dna_assembly/canu_assembly.sh) script. The genome size was set to 2.4mbp, the size of the draft genome. I did this because if I did not have the paper this would be the number to go after. stopOnReadQuality were set to false so that the assembly would not stop if the quality dropped. 

The assembly took 12:15:23 h/m/s and resulted in 7 contigs, were the longest was 2,573,728 bp.

## 3.1.1 Assessing the Quality of the Assembly
The quality was assessed with QUAST using the default options, the script used can be found [here](https://github.com/Bella2347/Genome_analysis_paper_III/blob/master/code/1_dna_assembly/quast_assessment.txt). It found that the N50 was equal to the longest contig and that L50 was 1. The GC content were 53.78.

The quality of the assembly was also assessed using MUMmer, using [this](https://github.com/Bella2347/Genome_analysis_paper_III/blob/master/code/1_dna_assembly/mummer_assessment.txt) script. For reference I used the assembly from the paper which were found in the course directory. I used nucmer which produced an output which could be visualized with MUMmerplot. The MUMmerplot below shows a reverse alignment to the reference and indicated that the assembly is circular.

![Mummerplot of the assembly using the paper assembly as reference.](https://github.com/Bella2347/Genome_analysis_paper_III/blob/master/figures/1_mummerplot.png)


# 3.2 Annotation
The annotation was done in two steps using Prokka and then EggNOGmapper for functional annotation.

## 3.2.1 Prokka
The annotation with Prokka was done by specifying the genus and species of bacteria, the other parameters were left as default. The script can be found [here](https://github.com/Bella2347/Genome_analysis_paper_III/blob/master/code/2_dna_annotation/prokka_annotation.txt).

Prokka gave 2,723 coding regions of which 2,661 were CDS. It identified 1,169 hypothetical proteins. For 1,553 CDSs Prokka found a functional prediction.

## 3.2.2 EggNOGmapper
The functional annotation with EggNOGmapper was done using their online-tool. The gene sequences were taken from the output of Prokka. 

EggNOGmapper gave a functional prediction for 1,951 of the CDS found by Prokka.


# 3.3 RNA-seq
I choose to only trim the reads from one run to save space since the trimmed-reads were available.

There were 20 RNA-seq files. 8 files were from the 2 batch samples (4 from each sample), 12 sequences were from the 3 continues culture samples (4 from each sample). The naming and how they relate to the different runs and samples can be found in [this](https://github.com/Bella2347/Genome_analysis_paper_III/blob/master/notes/naming_of_rna-reads.tsvhttps://github.com/Bella2347/Genome_analysis_paper_III/blob/master/notes/naming_of_rna-reads.tsv) document.

## 3.3.1 Quality Assessment
The quality was checked with FastQC, using [this](https://github.com/Bella2347/Genome_analysis_paper_III/blob/master/code/4_rna_trimming/quality_check.txt) script. FastQC was run on the file: batch_14B_31_1.fastq.gz. The result from FastQC showed that it would be possible to trim on leading and trailing on a quality of 28.

![Per base quality before trimming.](https://github.com/Bella2347/Genome_analysis_paper_III/blob/master/figures/per_base_quality.png)

## 3.3.2 Trimming
Trimmomatic was run on batch_14B_31_1.fastq.gz and batch_14B_31_2.fastq.gz with the parameters: trimming on leading and trailing with a quality below 28. A minimum length of 36, using phred33 and the adapters TruSeq3.PE.fa (the file they used for the adaptors in the paper). The script can be found [here](https://github.com/Bella2347/Genome_analysis_paper_III/blob/master/code/4_rna_trimming/trimmomatic.sh).

## 3.3.3 Quality assessment of Trimmed Reads
After the trimming the quality of the output file trimmed_batch_14B_31_1_paired.fastq.gz was checked with FastQC again to see if the quality had improved, which it had. The same commands were used as in the pre-trimming quality check.

![Per base quality after trimming.](https://github.com/Bella2347/Genome_analysis_paper_III/blob/master/figures/trimmed_per_base_quality.png)
 
## 3.3.4 Mapping
The mapping was done using BWA using the Prokka annotation. Since the files generated from the mapping were so big samtools were used on the output to sort and convert the output to bam-files. The script for the mapping can be found [here](https://github.com/Bella2347/Genome_analysis_paper_III/blob/master/code/5_rna_mapping/bwa.sh).

## 3.3.5 Quantifying
To count the level of expression HTseq was used. The reads were counted on the attribute ID, which was the ID-tag for the predicted genes. The script can be found [here](https://github.com/Bella2347/Genome_analysis_paper_III/blob/master/code/6_rna_count/htseq.sh). Some of the bam-files did not result in any counted reads, for example c6.

## 3.3.6 Differential Expression
The differential expression analysis was done using the R package DESeq. The counted files were loaded into R and the files corresponding to run c6 were dropped since they contained zero or very small amount of counts. The expression was compared between the different cultures and the genes with a significant differential expression were found by sorting on the adjusted p-value to have an expected false discovery rate of 1%. The result from the DESeq analysis were written to a tab-separated file. The script for these steps can be found [here](https://github.com/Bella2347/Genome_analysis_paper_III/blob/master/code/6_rna_count/deseq.txt).

I tried to use R to match the count for the genes with the information about the genes from Prokka and EggNOGmapper but R had problems reading in the tab-separated files. The R code I tried can be found [here](https://github.com/Bella2347/Genome_analysis_paper_III/blob/master/code/7_expression_analysis/match_sign_genes_with_annotation.txt). Instead I used awk and grep to analyse the expressions. 

I made a file that only contains the ID-tags for the genes with a significant differential gene expression between the different cultures. Using awk I then took all genes from the Prokka annotation which matched this list, I did the same for the EggNOGmapper annotation. There were 503 significant genes, 181 were hypothetical proteins predicted by Prokka. For the EggNOGmapper I looked at the COGs (clusters of orthologous groups) labels. The awk and bash commands used and be found [here](https://github.com/Bella2347/Genome_analysis_paper_III/blob/master/code/7_expression_analysis/one_liners.txt).


# 3.4 Comparison with Related Genomes
I downloaded the assembly (.fna.gz) for the strains ML-04 and YSK complete genomes from:  
ML-04: https://www.ncbi.nlm.nih.gov/assembly/GCF_000299235.1  
YSK: https://www.ncbi.nlm.nih.gov/assembly/GCF_000695975.1  
The files were named ml-04_assembly.fna.gz and ysk_assembly.fna.gz.  

The different assemblies were compared using Blastn on the web.  

The comparisons of the annotations were done by looking at the annotations for the other strains and the information in the paper this project was based on and the paper for the ML-04 assembly (Mi et al. 2011). 