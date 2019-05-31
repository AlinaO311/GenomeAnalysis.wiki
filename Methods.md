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

## Hardware

The tools used here were accessed through computer clusters through Uppsala University Rackham, the computations were performed on resources provided by SNIC through Uppsala Multidisciplinary Center for Advanced Computational Science.  

Software was pre-installed on the cluster therefore there may resource heavy dependencies that could impact the choice of tools for individual re-analysis. All software was run by first loading the module that contained all software used here, then loading the necessary software within batch scripts.

    module load bioinfo-tools
    module load FastQC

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

### 1. Preprocessing: FastQC and trimming

#### 1.1 FastQC

[![FastQC](https://www.bioinformatics.babraham.ac.uk/projects/fastqc/)](https://www.bioinformatics.babraham.ac.uk/projects/fastqc/) is used as a quality control check to ensure that the quality of the raw data looks good and there are no problems or biases in your data which may affect how you can usefully use it. FastQC provides a QC report to help identify issues that originate from either the sequencer or in the starting library material. FastQC  can  run  as  a  stand  alone  interactive application for the immediate analysis of small numbers of FastQ files or in a non-interactive  mode  where  it  would  be  suitable  for  integrating  into  a  larger  analysis pipeline for the systematic processing of large numbers of files. The method used here was the non-interactive mode and report files were visualized through local software on University hardware due to the process results being located at remote clusters.

    $ fastqc -o ~/analysis/transcriptome/preproccessing/FASTQC/ $i 

###### Parameters specified as follows:

* `-o`:  Create all output files in the specified output directory. 
* `$i`: for looping through files in folder

#### 1.2 Read Trimming

After initial quality was assessed, trimming was done according to the parameters outlined in the [![Trimmomatic](http://www.usadellab.org/cms/uploads/supplementary/Trimmomatic/TrimmomaticManual_V0.32.pdf)](http://www.usadellab.org/cms/uploads/supplementary/Trimmomatic/TrimmomaticManual_V0.32.pdf) manual.

    $ trimmomatic PE -phred33 ~/path_to/untrimmed/ERR1797969_pass_1.fastq.gz ~/path_to/untrimmed/ERR1797969_pass_2.fastq.gz ERR1797969_1.paired.fq ERR1797969_1.unpaired.fq ERR1797969_2.paired.fq ERR1797969_2.unpaired.fq ILLUMINACLIP:/trimmomatic/0.36/adapters/TruSeq3-PE-2.fa:2:20:10 LEADING:3 TRAILING:3 SLIDINGWINDOW:4:20 MINLEN:36 

###### Parameters defined as follows:

* `PE`: specification for paired end reads
* `-phred33`: Specifying phred scores in +33 format
* `ILLUMINACLIP`: Cut adapter and other illumina Hi Seq specific sequences from Paired End reads[default].
* `LEADING`: Cut bases off the start of a read, if below this threshold quality[default].
* `TRAILING`: Cut bases off the end of a read, if below this threshold quality.
* `MINLEN`:  Removes reads that fall below the specified minimal length [default].

Results from the Quality Assesment pre and post trimming can be seen under the Interpretation page.

### 2. Assembly: Contig assembly and Quality Assessment

#### 2.1 Canu Assembly

The genomic assembly that was used in further analysis was assembled from PacBio(short reads) with Canu. By default, Canu corrects the reads, then trims the reads, then assembles the reads to unitigs.

    $ canu -p canu -d canu_outdir genomeSize=2.7m -pacbio-raw /home/path/to_raw_data/genomics_data/PacBio/*

###### Parameters for Canu defined as follows:

* `-p`: name output files using the ‘-p’ prefix.
* `-d`: specify the assembly output directory.
* `genomeSize`: approximate genome size to determine coverage in the input reads.
* `-pacbio-raw`: options describing how the reads were generated, the level of quality. Here reads were generated on a PacBio RS II instrument with no processing done to them.

Canu [![(2017, Koren S, Walenz BP, Berlin K, Miller JR, Phillippy AM)](https://canu.readthedocs.io/en/latest/index.html)](https://canu.readthedocs.io/en/latest/index.html) was branched from Celera Assembler in 2015, and specialized for single-molecule high-noise sequences. Efficient and accurate assembly of large repeats and closely related haplotypes are the challenges addressed with Canu, a complete reworking of Celera Assembler that is specifically designed for noisy single-molecule sequences. Canu can support nanopore sequencing, halves depth-of-coverage requirements, and improves assembly continuity while simultaneously reducing runtime by an order of magnitude on large genomes. These advances result from new overlapping and assembly algorithms, including an adaptive overlapping strategy based on tf-idf weighted MinHash and a sparse assembly graph construction that avoids collapsing diverged repeats and haplotypes. Celera is no longer maintained as of 2015, the original paper was likely in development when Celera was still the assembler of choice

#### 2.2 Spades Assembly

For an assembly comparison, Illumina[long reads] and Nanopore[short reads] sequencing files were assembled with 
[![SPAdes](http://spades.bioinf.spbau.ru/release3.11.1/manual.html)](http://spades.bioinf.spbau.ru/release3.11.1/manual.html). Comparison of the quality of assemblies allows correction for biases in particular sequencing and assembly technologies. 

    $ spades.py -t 4 -1 ~/raw_data/Illumina/E745-1.L500_SZAXPI015146-56_1_clean.fq.gz -2 ~/raw_data/Illumina/E745-1.L500_SZAXPI015146-56_2_clean.fq.gz --nanopore ~/raw_data/Nanopore/E745_all.fasta.gz --careful --cov-cutoff auto -o ~/analysis/genome/assembly/spades_outdir  

###### Parameters defined as follows:

* `-t`: number of threads, default is 16.
* `-1`: File with forward reads.
* `-2`: File with reverse reads.
* `--nanopore`: option specifying (nanopore) data for hybrid assembly. 
* `--careful`:  Tries to reduce the number of mismatches and short indels.
* `cov-cutoff`: Read coverage cutoff value. Must be a positive float value, or 'auto', or 'off'. 'auto' SPAdes automatically computes coverage threshold using conservative strategy. 
* `-o`: Create all output files in the specified output directory.

 SPAdes uses Oxford Nanopore reads for gap closure and repeat resolution. 

#### 2.3 Quast quality assessment

Assembly quality was assessed through [![Quast](http://quast.bioinf.spbau.ru/manual.html#sec3.1.2)](http://quast.bioinf.spbau.ru/manual.html#sec3.1.2) by comparing both assembly quality reports through comparison of the reference assembly from the original paper to our assemble contigs.

    $ python quast.py -r /home/raw_data/E745_assembled_genome.fasta /home/path_to/assembly/canu_outdir/canu.contigs.fasta

###### Parameters defined as follows:

* `r`: Reference genome file

### 3. Alignment: Assembly correction and RNA-seq Alignment

#### 3.1a Assembly to read mapping with BWA

Choice of aligning tool was made largely based on the tools most similarly used in the original paper. 

First, we had to index our assembled contig fasta file.

    $ bwa index -p canu_illumina_alignment canu.contigs.fasta
    
Then Canu contigs were mapped back to the raw Illumina reads with BWA.

    $  bwa mem -M canu.contigs.fasta ~/Paper1_raw_data/genomics_data/Illumina/E745-1.L500_SZAXPI015146-56_1_clean.fq.gz  ~/Paper1_raw_data/genomics_data/Illumina/E745-1.L500_SZAXPI015146-56_2_clean.fq.gz | samtools sort -O BAM -o canu_illumina_aln.bam

###### Parameters defined as follows:

* `mem`: Align query sequences with the BWA-MEM algorithm (seed alignments with maximal exact matches (MEMs), then extend seeds with Smith-Waterman algorithm (SW). 
* `-M`: Mark shorter split hits as secondary.
* `samtools sort`: Sort alignments by leftmost coordinates.
* `-O`: Write the final output as sam, bam, or cram. 
* `-o`: write the final sorted output to FILE, rather than to standard output.

#### 3.1b BCF tools and Samtools for Variant calling and Assembly quality

To calculate general assembly and alignement statistics, BCFtools was used for variant calling, coverage analysis and other quality measurements.

###### For generating SNPs:

    samtools faidx canu.contigs.fasta 
    samtools sort canu_illumina_aln.bam canu_illumina_sorted.bam
    samtools index canu_illumina_sorted.bam
    samtools mpileup -I -u -f canu.contigs.fasta canu_illumina_aln_sorted.bam > variant.bcf

###### For counting SNPs and INDELS:
    SNPs:
    awk '! /\#/' variants.bcf | awk '{if(length($4) == 1 && length($5) == 1) print}' | wc -l
    Indels:
    awk '! /\#/' variants.bcf | awk '{if(length($4) > 1 || length($5) > 1) print}' | wc -l`

###### For filtering SNPs based on QUAL score:

    bcftools filter -i "%QUAL>30" variant.bcf | awk '! /\#/' variant.bcf | awk '{if(length($4) == 1 && length($5) == 1) print}' | wc -l

###### For calculating coverage depth of alignment BAM file and other statistics:

    samtools depth canu_illumina_aln.bam > canu_illumina.coverage

#### 3.2 Assembly correction with Pilon 

The resulting SAM file was then used to correct the assembly with [![Pilon](https://journals.plos.org/plosone/article?id=10.1371/journal.pone.0112963)](https://journals.plos.org/plosone/article?id=10.1371/journal.pone.0112963). Pilon requires an input genome in FASTA format and one or more BAM files containing sequencing reads aligned to the input genome. The BAM files must be sorted in coordinate order and indexed. For Illumina data, these BAM files are usually produced by an aligner such as BWA or Bowtie 2. 

    $ pilon --genome canu.contigs.fasta --frags canu_illumina_aln.bam --tracks --outdir ~/analysis/genome/assembly/preproccessing/Pilon/ --output pilon2 


###### Parameters defined as follows:

* `--genome`: input genome we are improving, in FASTA format.
* `--frags`: BAM file containing sequencing reads aligned to the input genome.
* `--tracks`:  generates track files (*.bed, *.wig) suitable for viewing in a genome browser.
* `--outdir`:  Create all output files in the specified output directory.


#### 3.3 RNA map to Genome with BWA

First, the corrected assembly fasta file from pilon was indexed.

    bwa index -p rna_bh_map /home/alina0/analysis/transcriptome/alignment/BH/pilon2.fasta

Second, the trimmed RNA-seq data were mapped to the Genome Assembly with BWA to generate a BAM file to be used for further analysis.

    bwa mem -M rna_bh_map trim_paired_ERR1797972_pass_1.fastq.gz trim_paired_ERR1797972_pass_2.fastq.gz | samtools sort -O BAM -o rna_bh_map72.bam

###### Parameters defined as follows:

* `-p`: name indexfile using the ‘-p’ prefix.
* `mem`: Align query sequences with the BWA-MEM algorithm (seed alignments with maximal exact matches (MEMs), then extend seeds with Smith-Waterman algorithm (SW). 
* `-M`: Mark shorter split hits as secondary.
* `samtools sort`: Sort alignments by leftmost coordinates.
* `-O`: Write the final output as sam, bam, or cram. 
* `-o`: write the final sorted output to FILE, rather than to standard output.

### 4. Structural and Functional Annotation 

The assembly fasta generated from Pilon was then annotated using Prokka.

    $ prokka --outdir ~/analysis/genome/annotation/ --prefix E475_corrected_annotation pilon2.fasta

###### Parameters defined as follows:

* `-outdir`:  Create all output files in the specified output directory.
* `--prefix`: specify names of output files with this prefix.

### 5. Synteny comparison

#### 5.1 Blast 

In order to perform synteny comparison of our assembled genome against a against close relative, the closest relative was selected based on the phylogeny done by the Zhang et. al and the fna(fasta) file was collected from NCBI. The resulting file could then been visualized in Artemis/ACT.

    $ blastn -query pilon2.fasta -subject ~/analysis/genome/assembly/preproccessing/Pilon/pilon.fasta -outfmt 6 > ~/analysis/genome/assembly/alignment/blast_ouput.out

###### Parameters defined as follows:

* `-query`: the sequence that will be used to search for homology.
* `-subject`: the sequence to be 'searched'.
* `-outfmt`: File output format that is compatible with Artemis/ACT visualization.

#### 5.2 Synteny comparison

ACT was was a tool called locally from the terminal. Files were loaded first by going to File > Open then selecting the assembly fasta file as sequence 1, the relative reference fna file downloaded from NCBI as 

    $ act 

### 6. Expression analysis

#### 6.1 HTseq counts

    $ samtools view rna_bh_map72.bam | htseq-count -f bam -t CDS rna_bh_map72.bam /home/analysis/genome/annotation/E475_corrected_annotation.gtf > rna_bh_72_counts.txt


###### Parameters defined as follows:

* `samtools view`:  prints all alignments in the specified input alignment file to standard output in SAM format (with no header). 
* `-f`: Format of the input data( sam or bam ).
* `-t`: feature type (3rd column in GFF file) to be used, all features of other type are ignored.

#### 6.2 DESeq Differential Expression Analysis

    library("DESeq2")
    library("plyr")
    library("pheatmap")
    library("RColorBrewer")

    directory <- "~/Downloads/HTseq"
    sampleFiles<-c('rna_bh_72_counts.txt', 'rna_bh_73_counts.txt', 'rna_bh_74_counts.txt',  'rna_serum_69_counts.txt', 'rna_serum_70_counts.txt', 'rna_serum_71_counts.txt') 
    sampleCondition<- c('BH', 'BH', 'BH', 'Serum', 'Serum', 'Serum')

    sampleTable <- data.frame(sampleName = sampleFiles,
                          fileName = sampleFiles,
                          condition = sampleCondition)


    dds <- DESeqDataSetFromHTSeqCount(sampleTable = sampleTable,
                                       directory = directory,
                                       design= ~ condition)

    # Differential Expression analysis
    dds <- DESeq(dds)

    # Pre-filter
    keep <- rowSums(counts(dds)) >= 10
    dds <- dds[keep,]

    # Setting condition level to the control
    dds$condition <- relevel(dds$condition, ref = "BH")
    res <- results(dds)

    # Collecting genes withadjusted p value cutoff alpha set to .05:
    res01 <- results(dds, alpha=0.05)
    res <- results(dds, name=resultsNames(dds)[2])

    # Log fold change shrinkage for visualization and ranking
    resLFC <- lfcShrink(dds, coef="condition_Serum_vs_BH", type="apeglm")
    resOrdered <- res[order(res$pvalue),]

    # Top 200 genes, attempting to sort out hypotheticals
    n = 200
    topResults <- rbind( resOrdered[ abs(resOrdered[,'log2FoldChange']) > 2, ][1:n,])
    topResults[c(60:100), c('baseMean','log2FoldChange','padj')]

This is a snippet of the R script used to generate the differential analysis results, for the full code please refer to the Rmd under the Code section of my Genome Analysis Repository.