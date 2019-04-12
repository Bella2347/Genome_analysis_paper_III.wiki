# Pre-assembly quality assessment
A quality check of the reads should be done. I have not get done any because I feelt I had to go on with the project.

First I thought of doing a quality check with FastQC but from what I have read it is not sutible to use on PacBio data. Information about FastQC can be found at: https://www.bioinformatics.babraham.ac.uk/projects/fastqc/

In the assembly with Canu, Canu does three steps where the first one is correction, then trimming and lastly assembly. That means that Canu already has a way of assessing the quality of the reads. More on Canu can be found at: https://canu.readthedocs.io/en/latest/quick-start.html

When I looked after sutible quality programs I found NanoPlot which is developed for NanoPore sequences but might be useful for all long read data. More can be found here: https://github.com/wdecoster/NanoPlot, it might be useful.

# Assembly with Canu
The assembly were done with Canu. The genomesize where set to 2.4mbp, the size of the draft genome. I did this because if I did not have the paper this would be the number to go after. stopOnReadQuality were set to false so that the assembly would not stop. The assembly took 12:15:23 h/m/s. I got 7 contigs, the longest were 2,573,728 bp (the paper had 2,569,357 bp).
More about Canu here: https://canu.readthedocs.io/en/latest/quick-start.html

# Quality assessment of assembly
The quality were assessed with QUAST and default options. It found that the N50 was equal to the longest contig and that L50 was 1. The GC conten were 53.78. More about QUAST can be found here: http://quast.bioinf.spbau.ru/manual.html#sec3.2

The quality of the assembly were also assessed using MUMmer. For reference I used the assembly from the paper which were found in the course directory. I used nucmer which produced an output which could be visulaized with MUMmerplot. The MUMmerplot showed a reverse alignment to the reference. It also indicated a circiluar genome. More information abour MUMmer can be found here: http://mummer.sourceforge.net/manual/#aligningdraft