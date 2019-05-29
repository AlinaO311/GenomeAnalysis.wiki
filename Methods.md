## Analysis Workflow

<img src="https://github.com/AlinaO311/GenomeAnalysis/blob/master/analysis/preprocessing/Final_workflow-Page-1.png" width="600" height="600">

* What type of analyses will be performed to answer these questions? And in which order? 

Using the original Metadata, the analysis workflow will be similar to that defined by the researchers, however, there will be alternative tools used to keep the analysis in line with the concepts of the course. Steps will roughly follow this workflow:

1. Preprocessing 
2. Assembly
3. Alignment
4. Annotation
5. Synteny comparison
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

Software was pre-installed on the cluster therefore there may resource heavy dependencies that could impact the choice of tools for individual re-analysis. All software was run by first loading the module that contained all software used here, then loading the necessary software within batch scripts.

    module load bioinfo-tools
    module load FastQC

### 1. Preprocessing: FastQC and trimming

FastQC is used as a quality control check to ensure that the qaulity of the raw data looks good and there are no problems or biases in your data which may affect how you can usefully use it. FastQC provides a QC report to help identify issues that originate from either the sequencer or in the starting library material. FastQC  can  run  as  a  stand  alone  interactive application for the immediate analysis of small numbers of FastQ files or in a non-interactive  mode  where  it  would  be  suitable  for  integrating  into  a  larger  analysis pipeline for the systematic processing of large numbers of files. The method used here was the non-interactive mode and report files were visualized through local software on University hardware due to the process results being located at remote clusters.

###### Default parameters used, specification for output directory and infiles

`fastqc -o ~/analysis/transcriptome/preproccessing/FASTQC/ $i`

After initial quality was assessed, trimming was done according to the following parameters:


###### Default parameters for Paired End reads as outlined in manual[![(Trimmomatic)](http://www.usadellab.org/cms/uploads/supplementary/Trimmomatic/TrimmomaticManual_V0.32.pdf)](http://www.usadellab.org/cms/uploads/supplementary/Trimmomatic/TrimmomaticManual_V0.32.pdf)

`trimmomatic PE -phred33 ~/path_to/untrimmed/ERR1797969_pass_1.fastq.gz ~/path_to/untrimmed/ERR1797969_pass_2.fastq.gz ERR1797969_1.paired.fq ERR1797969_1.unpaired.fq ERR1797969_2.paired.fq ERR1797969_2.unpaired.fq ILLUMINACLIP:/trimmomatic/0.36/adapters/TruSeq3-PE-2.fa:2:20:10 LEADING:3 TRAILING:3 SLIDINGWINDOW:4:15 MINLEN:36 `

Results from the Quality Assesment pre and post trimming can be seen under the Interpretation page.

### 2. Assembly: Contig assembly and Quality Assessment

#### 2.1 Canu Assembly

The genomic assembly that was used in further analysis was assembled from PacBio(short reads) with Canu.

###### Default parameters used for Canu[![(2017, Koren S, Walenz BP, Berlin K, Miller JR, Phillippy AM)](https://canu.readthedocs.io/en/latest/index.html)](https://canu.readthedocs.io/en/latest/index.html) , specification for genomeSize based on information provided from the original research paper and for pacbio sequencing technology.

`canu -p canu -d canu_outdir genomeSize=2.7m -pacbio-raw /home/path/to_raw_data/genomics_data/PacBio/`


    Why Canu?

Canu [Koren and Walenz 2017] was branched from Celera Assembler in 2015, and specialized for single-molecule high-noise sequences. Efficient and accurate assembly of large repeats and closely related haplotypes are the challenges addressed with Canu, a complete reworking of Celera Assembler that is specifically designed for noisy single-molecule sequences. Canu can support nanopore sequencing, halves depth-of-coverage requirements, and improves assembly continuity while simultaneously reducing runtime by an order of magnitude on large genomes. These advances result from new overlapping and assembly algorithms, including an adaptive overlapping strategy based on tf-idf weighted MinHash and a sparse assembly graph construction that avoids collapsing diverged repeats and haplotypes. Celera is no longer maintained as of 2015, the original paper was likely in development when Celera was still the assembler of choice

#### 2.2 Spades Assembly
    Why Spades?

For an assembly comparison, Illumina[long reads] and Nanopore[short reads] sequencing files were assembled with Spades. Comparison of the quality of assemblies allows correction for biases in particular sequencing and assembly technologies. 

## 2.3 Quast quality assessment

Assembly quality was assessed through Quast by comparing both assembly quality reports through comparison of the reference assembly from the original paper to our assemble contigs.

`python quast.py -r /home/raw_data/E745_assembled_genome.fasta /home/path_to/assembly/canu_outdir/canu.contigs.fasta `

### 3. Alignment: Assembly correction and RNA-seq Alignment

#### 3.1 Assembly to read mapping with BWA

Canu contigs were mapped back to the raw Illumina reads with BWA.

``

#### 3.2 Assembly correction with Pilon 

The resulting SAM file was then used to correct the assembly with Pilon.

``
#### 3.3 RNA map to Genome with BWA

The resulting fasta file was then used to map RNA-seq data to the Genome Assembly with BWA.

``

### 4. Annotation 

The assembly fasta generated from Pilon was then annotated using Prokka.

``

### 5. Synteny comparison

Synteny comparison was done locally by calling ACT in the terminal.

``
### 6. Expression analysis

#### 6.1 HTseq counts

#### 6.2 