The DNA data can be found at: https://www.ncbi.nlm.nih.gov/Traces/study/?acc=ERP023978
The RNA data can be found at: https://www.ncbi.nlm.nih.gov/Traces/study/?acc=ERP024141

# Pre-assembly quality assessment
The quality of the reads can be checked with FastQC. Information about FastQC can be found at: https://www.bioinformatics.babraham.ac.uk/projects/fastqc/

When you assemble with Canu it includes a pre-processing and in the paper they did not specify that they did a quality check. More on Canu can be found at: https://canu.readthedocs.io/en/latest/quick-start.html

I will do a quality check with FastQC for practice even though it is not nessecary. After further inspection I do not think that FastQC is good to use for PacBio data. I will look in to how NanoPlot works: https://github.com/wdecoster/NanoPlot, it might be useful.

# Assembly with Canu
This page explains how to use Canu: https://canu.readthedocs.io/en/latest/quick-start.html

# Quality assessment of assembly
QUAST: http://quast.bioinf.spbau.ru/manual.html#sec3.2
MUMmer: http://mummer.sourceforge.net/manual/#aligningdraft