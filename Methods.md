##  Data

Genomic data comes from Illumina Paired End, PacBio , Nanopore sequencing.

Transcriptome (RNA-seq)data comes from Illumina Paired End.



## Workflow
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
  
| Analysis  | Software  | Time  | 
|---|---|---|
| RNAseq Quality Check  |  FastQC |   |  
| Trimming  | Trimmomatic  |   |  
| Contig & Scaffold Assembly  |  Spades |   |   
| Contig Assembly  |  Canu |   |  
| Assembly quality check  | Quast  |   |
| Read-assembly alignment   | BWA  |   |  
| Alignment Correction  | Pilon  |   |  
| Annotation of corrected assembly  | Prokka  |   |  
| Orthlogy between assembly and close relative   | BLAST  |   |  
| Synteny   | ACT/Artemis  |   |  
| Differential read counts   | HTseq  |   | 
| Differential Expression Analysis   | DESeq  |   |  
