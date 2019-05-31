## RNA-seq Quality Assessment

### Untrimmed RNA-seq Paired End data quality for reverse strand
<img src="https://github.com/AlinaO311/GenomeAnalysis/blob/master/analysis/preprocessing/ERR1797969_pass_2(1).png"  width="400" height="400">
<img src="https://github.com/AlinaO311/GenomeAnalysis/blob/master/analysis/preprocessing/ERR1797969_pass_2(2).png"  width="400" height="400">
<img src="https://github.com/AlinaO311/GenomeAnalysis/blob/master/analysis/preprocessing/ERR1797969_pass_2(3).png"  width="400" height="400">

This is an example of the quality of sequencing for the raw Illumina HiSeq RNA reads. The quality is not terrible before trimming, but adapters will need to be removed from untrimmed data. The majority of the data used was pre-trimmed, these sequence serve as an example of the improvement(or lack thereof) of sequence quality before and after trimming. 

* How many reads have been discarded after trimming?

Approximately 10% of reads were discarded after trimming.

* How can this affect your future analyses and results?

As we will see later in the analysis, this could be a contributing factor to missing some crucial genes and variability in findings including the removal of SNPs or other potentially ambiguous but low quality reads.

### Trimmed RNA-seq unpaired data quality 
<img src="https://github.com/AlinaO311/GenomeAnalysis/blob/master/analysis/preprocessing/ERR1797969_2.unpaired_fastqc(1).png"  width="400" height="400">
<img src="https://github.com/AlinaO311/GenomeAnalysis/blob/master/analysis/preprocessing/ERR1797969_2.unpaired_fastqc(2).png"  width="400" height="400">
<img src="https://github.com/AlinaO311/GenomeAnalysis/blob/master/analysis/preprocessing/ERR1797969_2.unpaired_fastqc(3).png"  width="400" height="400">


## Trimmed RNA-seq paired data quality 
<img src="https://github.com/AlinaO311/GenomeAnalysis/blob/master/analysis/preprocessing/ERR1797969_2.paired_fastqc(1).png"  width="400" height="400">
<img src="https://github.com/AlinaO311/GenomeAnalysis/blob/master/analysis/preprocessing/ERR1797969_2.paired_fastqc(2).png"  width="400" height="400">
<img src="https://github.com/AlinaO311/GenomeAnalysis/blob/master/analysis/preprocessing/ERR1797969_2.paired_fastqc(3).png"  width="400" height="400">

* How is the quality of your data after trimming?

Although we can see the adapters have been removed and quality has improved in that sense, there are still warnings for Per Base Sequence Content, Sequence Length Distribution and Sequence Duplication Levels. However, many of these warnings can be attributed to Ilulmina RNA-seq specific biases and we can see that the overall sequence quality passes the FastQC quality standards.

We can see that the Per Base Sequence Content is very bad at the beginning of the read and contributes to the difference  between  the bases at any position to being  greater than 10% but, this bias is the result of what should be a random priming step in library production yet in reality certain hexamers are favoured during the priming step which results in the biased composition over the region of the library primed by the random primers. 

https://sequencing.qcfail.com/articles/positional-sequence-bias-in-random-primed-libraries/
https://www.ncbi.nlm.nih.gov/pmc/articles/PMC2896536/

Next, if we examine the lack of improvement for the Sequence Duplication Levels we can see there is no improvement. Again, taking into account platform bias is crucial to understand the quality of data. We can choose to ignore this warning because in order to be able to observe lowly expressed transcripts in RNA-seq data, it is  common to over-sequence high expressed transcripts and so potentially create a large set of duplicates. This results in high overall duplication, however, an examination of the distribution of duplicates in a specific genomic region will allow the distinction between over-sequencing and general technical duplication.

Though there is the warning for Sequence Length Distribution, since there appears to be no warning or failure for poly A tails or other Over Represented Sequences and coupled with the overall good quality in the rest of the report, we can continue with the trimmed reads in our analysis.


## Assembly Quality Assessment

* What intermediate steps generate informative output about the assembly?

Log files are generated in the intermediate steps of the canu assembly which provide useful information on coverage, 

* How many contigs do you expect? How many do you obtain?

In the paper, they found contigs with 1 fully circularized genome and 5 plasmids. Here I found 8 contigs of which 1 is the circularized genome and the other 6 are individual plasmids.

### Canu

<img src="https://github.com/AlinaO311/GenomeAnalysis/blob/master/analysis/assembly/Quast_canu(1).png"  width="400" height="400">

<img src="https://github.com/AlinaO311/GenomeAnalysis/blob/master/analysis/assembly/Quast_canu(2).png"  width="400" height="400">

#### Mummerplot of Canu contigs aligned to Reference(E475)

<img src="https://github.com/AlinaO311/GenomeAnalysis/blob/master/analysis/assembly/Quast_canu(3).png"  width="400" height="400">

* What is the difference between a ‘contig’ and a ‘unitig’?

A contig is a maximal set of reads in a layout which in aggregate cover a contiguous interval. A unitig is uniquely assembleable subset of overlapping fragments. A unitig is an assembly of
fragments for which there are no competing choices in terms of internal overlaps. This
means that a unitig is either a correctly assembled portion of a

http://wgs-assembler.sourceforge.net/wiki/index.php/Celera_Assembler_Terminology

### Spades

<img src="https://github.com/AlinaO311/GenomeAnalysis/blob/master/analysis/assembly/Quast_spades(1).png"  width="400" height="400">

<img src="https://github.com/AlinaO311/GenomeAnalysis/blob/master/analysis/assembly/Quast_spades(2).png"  width="400" height="400">

#### Mummerplot of Spades contigs aligned to Reference(E475)

<img src="https://github.com/AlinaO311/GenomeAnalysis/blob/master/analysis/assembly/Quast_spades(3).png"  width="400" height="400">

* What is the difference between a ‘contig’ and a ‘scaffold’?



* What do measures like N50, N90, etc. mean? How can they help you evaluate the quality of your assembly? Which measure is the best to summarize the quality of the assembly (N50, number of ORFs, completeness, total size, longest contig ...)



* How does your assembly compare with the reference assembly? What can have caused the differences?

Comparable but, missing some crucial genes identified in the reference.

* Why do you think your assembly is better/worse than the public one?

Could be worse to to different assembler used. Could be parameters used in the assemblers used. Could be the parameters in any software used. Could be due to difference in alignment tools as well.

### BCFtools quality and Variants

* What is the structure of a SAM file, and how does it relate to a BAM file?

SAM stands for Sequence Alignment Map format and it is a tab-delimited text format that begins with a (optional) header section followed by alignment section. BAM files store the same data from a SAM file in a compressed binary representation.

* What is the structure of vcf and bcf files?

VCF is designed for SNPs, short INDELs, and for structural variations. VCF is a text file format containing meta-information lines, a header line, and followed by data lines each containing information about a position in the genome. BCF is the binary variant call format and keeps the same information in VCF, while much more efficient to process.

* How many SNPs and INDELs do you get?

491 SNPs and 1 INDEL

* How is the quality of the of those variants?



* What is the difference between the variant quality, the mapping quality and the fastq quality?

## Synteny Analysis

* What types of features are detected by the software? Which ones are more reliable a priori?

* How many features of each kind are detected in your contigs? Do you detect the same number of features than the authors? How do they differ?

* How many genes are annotated as ‘hypothetical protein’? Why is that so? How would you tackle that problem?

There were 1304 genes annotated as hypothetical, 

* How can you evaluate the quality of the obtained functional annotation?

* How relevant is the output format that you choose for BLAST?

<img src="https://github.com/AlinaO311/GenomeAnalysis/blob/master/analysis/annotation/Screenshot_20190527_203459.png"  width="400" height="400">

###### purD/purH 

<img src="https://github.com/AlinaO311/GenomeAnalysis/blob/master/analysis/annotation/purD.png"  width="400" height="400">

###### purF

<img src="https://github.com/AlinaO311/GenomeAnalysis/blob/master/analysis/annotation/pyrF.png"  width="400" height="400">

###### pyrk_2

<img src="https://github.com/AlinaO311/GenomeAnalysis/blob/master/analysis/annotation/pyrk_2.png"  width="400" height="400">
 

## Differential Expression

* What is the distribution of the counts per gene? Are most genes expressed? How many counts would indicate that a gene is expressed?

* If your expression results differ from those in the published article, why could it be?

* How do the different samples and replicates cluster together?

* What effect and implications has the p-value selection in the expression results?

* What is the q-value and how does it differ from the p-value? Which one should you use to determine if the result is statistically significant?

* Do you need any normalization step? What would you normalize against? Does DESeq do it?


## Antibiotic Resistance Potential

