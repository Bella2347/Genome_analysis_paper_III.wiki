Paper III: Multi-omics Reveals the Lifestyle of the Acidophilic, Mineral-Oxidizing Model Species _Leptospirillum ferriphilumT_

The aim of the project is to construct a reference genome for the _Leptospirillum ferriphilumT_ and to compare the transcriptome and protein expression of two different environment. The first environment if from a continuously grown culture and the second one from a bioleaching culture containing chalcopyrite.

The data consists of long-read sequences from PacBio (SMRT). The mRNA is RNA-seq pair-end data from Illumina, three samples from the continues culture and two from the batch culture. The protein were identified with chromatography, but I am not sure about this part get. 

The analysis I plan to run is (the big stuff):
1. Quality check of the data with **FastQ**.
2. Genome assembly with **Canu**. In the paper they used HGAP3 which is a workflow developed specifically for PacBio long-reads. As I understand it, Canu can be used as the assembler in this workflow. In the paper they did a polish with **Quiver**.
3. Quality assessment of the assembly with **QUAST** and **MUMmerplot**.
4. Genome annotation with **Prokka** and possible **EggNOGmapper**. In the paper they constructed a database of related genomes and used a few other databases to blast the annotated proteins against to do functional annotation. 
5. Compare the assembly with the draft assembly and the reference genome of the other strains.
6. Trimming of RNA-seq reads with **Trimmomatics** and a quality check.
7. Mapping of RNA-seq to the assembled genome. In the paper they used bowtie2, I will use **BWA** as it is the recommended software. 
8. Quantifying the number of RNA-seq with **HTSeq**.
9. Analyse the differential expression between the samples with **DESeq2**.

Today the 4/4/19 the project plan will be done.
The 12/4/19 the genome assembly and annotation should be done.
The 25/4/19 the comparison with other similar genomes should be done. 
The 7/5/19 the RNA mapping should be done. 

The genome assembly takes about 12 hours and should therefore be started this week so I can work on the annotation next week. 
The functional annotation with EggNOGmapper takes about 1 hour, so it can be done during a lab but while it run I can use the other annotation programs and analyse the data from them. 
The RNA-seq mapping with BWA takes about 5 hours. During that time I can not do any differential analysis so this can be done while I analyse the comparison between related genomes. The installation of DESeq2 can take some time and should therefor be done in advance, maybe during the RNA-seq mapping.

The files will be organised as follows. They will be named acoriding to what-was-done_origin.
- git repository
-- code
-- notes
- DNA
- - assembly
- -- 1. pre-quality control
- -- 2. assembly
- -- 3. polishing
- -- 4. post-quality controll
- - annotation
- -- 1. prokka
- -- 2. EggNOGmapper
- - comparison
- RNA-seq
- - quality check
- - trimming
- - mapping
- - quantification
- differential expression analysis