# 27/5/19
Did not write a perl-script. First I tried to use R, but it did not work so I used awk. Finished the presentation. Made a blast search of the different strains.

# 26/5/19
Made the analysis with DESeq. I used all the files, even the single pairs. Sorted out the significant genes. I plan to see what genes these are tomorrow by writing a perl script that match the gene-tag to the gene prediction, but the time is runing out. Started to make the powerpoint.

# 24/5/19
Make a count table and information table about the runs for the DESeq analysis. Ran the analysis, but I am not sure that I did all the necessary steps. I will look at the result and re-run if necessary.

For the run c6 no counts were retrived and I have therefore left out this run.

# 21/5/19
Installed DESeq2.

# 15/5/19
Ran the other bam files. c6 gave an error again, I don't know why.

# 14/5/19
Finally figured out how to run EggNOGmapper. I had to input the protein sequences for the predicted genes which I had recived from prokka in the form of a .faa file. I also sent away the bam files to be counted with htseq.

# 13/5/19
The script failed because my disk quota was exceded. The files created by bwa was really big, to solve this they were sorted and converted to bam-files, this time it worked.

# 12/5/19
Ran the script for the bwa alignment of RNA-reads and started to look into htseq which will be used to count the reads. To run htseq with paired end reads the alignment has to be sorted, I looked into samtools to use to sort the files. I think I might have to combine all aligned files for each run in one sam-file, at least it will result in one result file for each run.

# 10/5/19
Tested the mapping with BWA in interactive and started to prepare the sbatch script.

# 7/5/19
Ran FastQC on one file. Ran Trimmomatic on the same file and then FastQC on the trimmed read to see if the quality improved.
Made a sbatch script for the RNA-mapping with bwa. Next step is to do the RNA-mapping.
Made soft links to all trimmed RNA-files.

# 2/5/19
Wrote down the correct paths to the RNA-files in the trimmomatic script.
Looked into how to check the quality of the reads with FastQC in order to figure out what the parameters should be set to when doing the trimming.

# 25/4/19
Downloaded the annotation from the paper.
Did blastn again and tried to understand the output and IGV and Artemis.
Started to read about the trimming of the RNA reads. I might try to do a quality check with FastQC before trimming. 
I feel that it is hard to understand how I know if the annotation is correct/good, how to compare with other genomes, especially if I want to compare in order to improve my assembly or annotation.
My plan now is to: 
1. trim the RNA reads and 
2. then ask about my blastn comparison between my assembly and the paper, and
3. then compare the different annotations to see if my is good, then
4. mapp the RNA reads, and while they are mapping
5. I will look more into the comparison between genomes.
I don't know if this will work but my brain feels like slush so I have to do something else and take a small break from analysing.

# 24/4/19
Fixed the github mess-up.
Used artemis to view the annotation.
Downloaded annotation for the YSK and ML-04 strains.
Used blastn to compare the paper assembly and my assembly. Tried to figure out how to view the comparison but the file-format seem to be wrong.
Tried to do annotation with eggNOGmapper but the webbapplication or the uppmax version did not work.
I will skipp the eggNOGmapper annotation for now and try to compare the annotations and assemblies to improve the assembly and annotation.

# 22/4/19
Used prokka to annotate the contig-file from canu.
Made soft links to the RNA-reads and named them so they can be connected to a run, alias and batch/continues sample.
Added the  RNA-seq and Comparison pages on git-wiki.
Messed up when renaming the directories in git, will fix it later.

# 12/4/19
The assembly was done during the night. The longest contig lenght is about 2,57 mbp which is a bit longer than in the paper. I tried assembly assessment with QUAST and MUMmer. For MUMmer I used the reference genome that I found in the course paper_III directory, this might not be correct and I will ask during the lab this afternoon. When I used MUMmer  used both mummer and nucmer. Nucmer produced and out.delta that could be used to make a gnuplot. I could not view the gnuplot and I will ask during the lab about the errors, it might be because I used my own computer and not the lab-computers.

I added README files to the directories with the data and analysis and updated the git directories with files on how the QUAST and MUMmer assessments were called.

Looked at the MUMmer plot. It was my own computer that were the problem. I should align my assembly to the assembly in the papper to see why my assembly is longer, what have been added. And also, the reference genome is the assembled genome from the paper. 

I started to look at Prokka and what parameters to use. I also divided the contigs into separate fasta files so I can blast them individualy and see where they come from. I started to look at blast and how to use that to compare my assembly to the paper. 

Next step is to find the difference between my assembly and the paper and then annotate the asembly.

I also updated the page genome assembly and created the page genome annotation.

# 11/4/19
Wrote a sbatch script for the canu assembly. First I tried it in the interactive mode to see that it worked, I discovered some small errors and corrected them before submitting the job.

Rest of the time I read about QUAST and MUMmer which I will use for the quality assessment of the genome assembly. The useful information from QUAST seems to be: number of contigs, longest contig, GC-content and N50. To run MUMmer you seem to have to have another sequence to compare to, for this one might be able to use the draft sequence or the complete sequences from the other strains?

I also read about Prokka and EggNOGmapper. Prokka seems straight forward to use. Hoppfully I will be able to do some quality assessment and annotation tomorrow. 

I have not done a quality assessment on the raw PacBio-reads get because I felt I was behind and there were no recommended software for this. But I will see if I can do that later as practice if I have time.

# 9/4/19
I made soft links to the DNA raw reads and read more about quality checks and Canu. As I understand FastQC is not sutible for PacBio data, even if it works the results would not say much. NanoPlot seem to be a software that might be useful for long reads. It is developed for NanoPore, I will look in to this.

# 5/4/19
I was sick and have therefor not started the quality check or the assembly.

# 4/4/19
Added the project plan to the git-wiki.
Got familiar with the data.
Read about FastQC and Canu.
Made directories for code and notes and added a file to keep bash commands like how to load modules and the path to the data.