## Analysis Workflow

<img src="https://github.com/AlinaO311/GenomeAnalysis/blob/master/analysis/preprocessing/Final_workflow-Page-1.png" width="600" height="600">

* What type of analyses will be performed to answer these questions? And in which order? 

Using the original Metadata, the analysis workflow will be similar to that defined by the researchers, however, there will be alternative tools used to keep the analysis in line with the concepts of the course. Steps will roughly follow this workflow:

1. Preprocessing 
2. Assembly
3. Alignment
4. Annotation
5. Synteny/Phylogeny analysis
6. Expression analysis

## Software

Analysis tools used by Zhang et al.:

* Assembly:
  * Celera (for long reads)
  * SPAdes(long and short reads)
  
* Alignment:
  * bwa(-M)

* Annotation  
  * Prokka

* Synteny/Phylogeny analysis
  * MEGA
  * ParSNP


Tools used here:
  
| Analysis  | Software  | Time  | Cores|
|---|---|---|---|
| RNAseq Quality Check  |  FastQC | 10 minutes | 1 |
| Trimming raw reads | Trimmomatic  | 2 hours  | 2 | 
| Contig & Scaffold Assembly |  Spades | 2 hours | 2  |
| Contig Assembly  |  Canu | 3 hours | 2 |
| Genome Assembly quality check  | Quast  | 5 minutes | 2 |
| Read-assembly alignment   | BWA  | 1 hour | 1 |
| Assembly Correction  | Pilon  | 1 hour | 2 |
| Annotation of corrected assembly  | Prokka  | 5 min | 1 |  
| Orthlogy between assembly and close relative   | BLAST  | Variable | 2 |  
| Synteny   | ACT/Artemis  | Variable | NA |
| Differential read counts   | HTseq  |  2 hours | 2 | 
| Differential Expression Analysis   | DESeq  | Variable | NA |

## Hardware

The tools used here were accessed through computer clusters through Uppsala University Rackham, the computations were performed on resources provided by SNIC through Uppsala Multidisciplinary Center for Advanced Computational Science.  

Software was pre-installed on the cluster therefore there may resource heavy dependencies that could impact the choice of tools for individual re-analysis.