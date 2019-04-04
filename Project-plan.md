Paper III: Multi-omics Reveals the Lifestyle of the Acidophilic, Mineral-Oxidizing Model Species _Leptospirillum ferriphilumT_

The aim of the project is to construct a reference genome for the _Leptospirillum ferriphilumT_ and to compare the transcriptome and protein expression of two different environment. The first environment if from a continuously grown culture and the second one from a bioleaching culture containing chalcopyrite.

The data consists of long-read sequences from PacBio (SMRT). The mRNA is RNA-seq pair-end data from Illumina, three samples from the continues culture and two from the batch culture. The protein were identified with chromatography, but I am not sure about this part get. 

The analysis I plan to run is (the big stuff):
1. Genome assembly with Canu. In the paper they used HGAP3 which is a workflow developed specifically for PacBio long-reads. As I understand it, Canu can be used as the assembler in this workflow. In the paper they did a polish with Quiver.
2. Quality assessment of the assembly with QUAST and MUMmerplot.
3. Genome annotation with Prokka and possible EggNOGmapper. In the paper they constructed a database of related genomes and used a few other databases to blast the annotated proteins against to do functional annotation. 
4. Compare the assembly with the draft assembly and the reference genome of the other strains.
5. Trimming of RNA-seq reads with Trimmomatics and a quality check.
6. Mapping of RNA-seq to the assembled genome. In the paper they used bowtie2, I will use BWA as it is the recommended software. 
7. Quantifying the number of RNA-seq with HTSeq.
8. Analyse the differential expression between the samples with DESeq2.

Today the 4/4/19 the project plan will be done.
The 12/4/19 the genome assembly and annotation should be done.
The 25/4/19 the comparison with other similar genomes should be done. 
The 7/5/19 the RNA mapping should be done. 

The genome assembly takes about 12 hours and should therefore be started this week so I can work on the annotation next week. 
The functional annotation with EggNOGmapper takes about 1 hour, so it can be done during a lab but while it run I can use the other annotation programs and analyse the data from them. 
The RNA-seq mapping with BWA takes about 5 hours. During that time I can not do any differential analysi