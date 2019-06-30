# 4.1 Assembly #
| Length | Number of contigs | Longest contig | N50 | GC (%) |
| ------ | ----------------- | -------------- | --- | ------ |
| 2,738,298| 7               | 2,573,728 | 2,573,728 | 53.78 |

The assembly was acceptable. The length was almost the same as the assembly in the paper and the GC content were also close. I have only looked at the longest contig. In the paper they got 2 contigs but because of low coverage for the second one they did not look further into it, I therefore disregarded the other contigs in my assembly. 

I wanted to do a quality check with FastQC on the DNA-reads before the assembly but from what I could read they did not do a quality check on the reads in the paper, the quality assessment was done in the pipeline for the assembly. I also read that FastQC is not suitable for PacBio data. The assembly was done with Canu and Canu does three steps where the first one is correction, then trimming and lastly assembly. That means that Canu already has a way of assessing the quality of the reads. But I also used the stopOnReadQuality parameter which stopped the assembly from terminating when the quality dropped which suggest that the quality control and trimming done by Canu was not enough. I might have been better to not include the stopOnReadQuality parameter and see what induced the assembly to stop and then address the quality problem that seems to be present. 

I should also have checked if my assembly was circular. If the end overlap that could explain why my assembly was longer than the assembly in the paper.


# 4.2 Annotation #
| Genes | CDSs | CDS with function | Hypothetical proteins | 
| ----- | ---- | ----------------- | --------------------- |
| 2,723 | 2,667 | 1,957 | 1,169 |

In the paper they used a custom database of related genomes and did a blast search for the annotated genes to get the function. Since they did a much more through annotation this is probably the reason why the number of genes and CDSs with a function differ. Some of the genes probably do not have any function and are false positives making it look like I found more genes when this probably is not the case. 


# 4.3 Differential Expression #
As said in the method I looked at the genes that had a significant differential expression. This did not say anything about the how much different they were expressed and just under normal chance we would expect to see some genes differentially expressed. I found 503 significant genes of which 181 were hypothetical proteins. 364 COG labels were found. The most common categories after unknown function were energy production and conversion, after that cell wall biogenesis, translation, ribosomal structure and biogenesis and cell motility. These categories does not say much about how the bacteria react to different environments. All these categories are important and since I did not look at the level of expression it is hard to make an biological interpretation. A small interpretation is that since the batch cultures were grown using a different oxidizing medium, CuFeS_2, instead of ferrous iron the way energy is produced and conserved should differ between the cultures and looking at the COG categories it looks like this did in fact differ between the cultures.

![COG pie-chart](https://github.com/Bella2347/Genome_analysis_paper_III/blob/master/figures/chart.png)

A problem with the differential expression was that the run ERR2117288 did not result in any mapped reads. I guess this was a problem when I did the mapping. The time was tight so I did not investigate further what happened but only excluded this run from the differential expression analysis. 

# 4.4 Comparison with the Paper, YSK and ML-04 Assemblies #

|                                  | This assembly | DSM 14647^T | YSK       | ML-04      |
| -------------------------------- | -------------- | ----------- | --------- | ---------- |
| Length (longest contig)          | 2,573,728      | 2,569,357   | 2,330,585 | 2,406,,157 |
| GC content (%)                   | 53.78          | 54.19       |           | 54.55      |
| Number of genes                  | 2,723          | 2,541       |           | 2,471      |
| CDSs                             | 2,667          | 2,486       | 2,260     | 2,416      |
| Genes with functional prediction | 1,957          | 1,846       |           | 1,534      |

I compared my assembly to the assembly in the paper and the other two complete genome assemblies of other strains, YSK and ML-04. My assembly and the paper had a lot incommon. The length were close, and would probably be the same if I checked if my assembly was circular, the GC content similar. Compared to the other strains the genome length was a bit longer and the GC content was still rater similar. There were a few more genes in my assembly and the paper assembly than in the other strains which can be because of the longer assembly. In the paper they identified genes for atmospheric nitrogen fixation which were not present in the other strains which probably contributed to the higher number of genes in this strain. 

I also did a blast alignment which showed that my assembly was 88% (ML-04) and 89% (YSK) identical to the other strains. They were similar in longer regions with regions of no similarity. I interpret this as that they are closely related but differ from different insertion and deletion events. 

I wanted to get an alignment file for the different assemblies which could be visualized using Artemis but none of the files from the Blast output worked so I based my assumption on the alignment from the small graphical output given from blast.

ML-04
![ML-04](https://github.com/Bella2347/Genome_analysis_paper_III/blob/master/figures/ML-04.png)

YSK
![YSK](https://github.com/Bella2347/Genome_analysis_paper_III/blob/master/figures/YSK.png)

# 4.5 Final Thoughts #
It is hard to make an biological interpretation if the data you base the interpretation is not good enough. One of the goals for this project was to analyse the difference between two different cultures, grown in different mediums. I am not comfortable to make any interpretations about the difference because I do not feel that the data I generated is good enough to say anything, I can only make vague speculations. It is also hard even if the data is good to make an interpretation, if you find that one gene is highly differentially expressed you can still only speculate in why this is. To make these speculations more accurate or trustworthy the one making the interpretations should have insight into the species in questions and the metabolic mechanisms. This might be excuses to not make an interpretation of the results but I rather decline to make any large assumptions since I feel that I do not know enough about the bacteria in question. The assumptions I will make is that the sequencing data is rather good since my assembly was very close to the assembly in the paper so the results in the paper have a valid foundation in the data.
