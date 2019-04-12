# 12/4/19
The assembly was done during the night. The longest contig lenght is about 2,57 mbp which is a bit longer than in the paper. I tried assembly assessment with QUAST and MUMmer. For MUMmer I used the reference genome that I found in the course paper_III directory, this might not be correct and I will ask during the lab this afternoon. When I used MUMmer  used both mummer and nucmer. Nucmer produced and out.delta that could be used to make a gnuplot. I could not view the gnuplot and I will ask during the lab about the errors, it might be because I used my own computer and not the lab-computers.

I added README files to the directories with the data and analysis and updated the git directories with files on how the QUAST and MUMmer assessments were called.

Looked at the MUMmer plot. It was my own computer that were the problem. I should align my assembly to the assembly in the papper to see why my assembly is longer, what have been added. And also, the reference genome is the assembled genome from the paper. 

I started to look at Prokka and what parameters to use. I also divided the contigs into separate fasta files so I can blast them individualy and see where they come from. I started to look at blast and how to use that to compare my assembly to the paper. 

Next step is to find the difference between my assembly and the paper and then annotate the asembly.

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