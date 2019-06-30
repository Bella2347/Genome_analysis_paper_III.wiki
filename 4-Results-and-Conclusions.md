# 4.1 Assembly #
| Length | Number of contigs | Longest contig | N50 | GC (%) |
| ------ | ----------------- | -------------- | --- | ------ |
| 2,738,298| 7               | 2,573,728 | 2,573,728 | 53.78 |

The assembly was acceptable. The length was almost the same as the assembly in the paper and the GC content were also close. I have only looked at the longest contig. In the paper they got 2 contigs but because of low coverage for the second one they did not look further into it, I therefore disregared the other contigs in my assembly. 

I wanted to do a quality check with FastQC on the DNA-reads before the assembly but from what I could read they did not do a quality check on the reads in the paper, the quality assessment was done in the pipline for the assembly. I also read that FastQC is not suitable for PacBio data. The assembly was done with Canu and Canu does three steps where the first one is correction, then trimming and lastly assembly. That means that Canu already has a way of assessing the quality of the reads. But I also used the stopOnReadQuality parameter which stoped the assembly from terminating when the quality droped which suggest that the quality control and trimming done by Canu was not enough. I might have been better to not include the stopOnReadQuality parameter and see what induced the assembly to stop and then address the quality problem that seems to be present. 


# 4.2 Annotation #

# 4.3 Differential Expression #

# 4.4 Comparison with the Paper, YSK and ML-04 Assemblies #

|                                  | This assembly | DSM 14647^T | YSK       | ML-04      |
| -------------------------------- | -------------- | ----------- | --------- | ---------- |
| Length (longest contig)          | 2,573,728      | 2,610,531   | 2,330,585 | 2,406,,157 |
| GC content (%)                   | 53.78          | 54.19       |           | 54.55      |
| Number of genes                  | 2,723          | 2,541       |           | 2,471      |
| CDSs                             | 2,667          | 2,486       | 2,260     | 2,416      |
| Genes with functional prediction | 1,957          | 1,846       |           | 1,534      |
| Number of genes with COGs        |                | 1,969       |           |            |
| rRNA                             |                | 6           |           | 2          |
| tRNA                             |                | 48          |           | 48         |

# 4.5 Final Thoughts #