## RNA-seq Quality Assessment

### Untrimmed RNA-seq Paired End data quality for reverse strand
<img src="https://github.com/AlinaO311/GenomeAnalysis/blob/master/analysis/preprocessing/ERR1797969_pass_2(1).png"  width="800" height="600">
<img src="https://github.com/AlinaO311/GenomeAnalysis/blob/master/analysis/preprocessing/ERR1797969_pass_2(2).png"  width="600" height="500">
<img src="https://github.com/AlinaO311/GenomeAnalysis/blob/master/analysis/preprocessing/ERR1797969_pass_2(3).png"  width="600" height="500">

This is an example of the quality of sequencing for the raw Illumina HiSeq RNA reads. The quality is not terrible before trimming, but adapters will need to be removed from untrimmed data. The majority of the data used was pre-trimmed, these sequence serve as an example of the improvement(or lack thereof) of sequence quality before and after trimming. 

* How many reads have been discarded after trimming?

Approximately 10% of reads were discarded after trimming.

* How can this affect your future analyses and results?

As we will see later in the analysis, this could be a contributing factor to missing some crucial genes and variability in findings including the removal of SNPs or other potentially ambiguous but low quality reads.

### Trimmed RNA-seq unpaired data quality 
<img src="https://github.com/AlinaO311/GenomeAnalysis/blob/master/analysis/preprocessing/ERR1797969_2.unpaired_fastqc(1).png"  width="800" height="600">
<img src="https://github.com/AlinaO311/GenomeAnalysis/blob/master/analysis/preprocessing/ERR1797969_2.unpaired_fastqc(2).png"  width="600" height="500">
<img src="https://github.com/AlinaO311/GenomeAnalysis/blob/master/analysis/preprocessing/ERR1797969_2.unpaired_fastqc(3).png"  width="600" height="600">


## Trimmed RNA-seq paired data quality 
<img src="https://github.com/AlinaO311/GenomeAnalysis/blob/master/analysis/preprocessing/ERR1797969_2.paired_fastqc(1).png"  width="800" height="600">
<img src="https://github.com/AlinaO311/GenomeAnalysis/blob/master/analysis/preprocessing/ERR1797969_2.paired_fastqc(2).png"  width="600" height="500">
<img src="https://github.com/AlinaO311/GenomeAnalysis/blob/master/analysis/preprocessing/ERR1797969_2.paired_fastqc(3).png"  width="600" height="500">

* How is the quality of your data after trimming?

Although we can see the adapters have been removed and quality has improved in that sense, there are still warnings for Per Base Sequence Content, Sequence Length Distribution and Sequence Duplication Levels. However, many of these warnings can be attributed to Ilulmina RNA-seq specific biases and we can see that the overall sequence quality passes the FastQC quality standards.

We can see that the Per Base Sequence Content is very bad at the beginning of the read and contributes to the difference  between  the bases at any position to being  greater than 10% but, this bias is the result of what should be a random priming step in library production yet in reality certain hexamers are favored 
[![(Hansen,Kasper D. , Brenner, Steven E., Dudoit1,Sandrine, 2010) ](https://www.ncbi.nlm.nih.gov/pmc/articles/PMC2896536/)](https://www.ncbi.nlm.nih.gov/pmc/articles/PMC2896536/) during the priming step which results in the biased composition over the region of the library primed by the random primers
[![(DNAcore missouri)](https://dnacore.missouri.edu/PDF/FastQC_Manual.pdf)](https://dnacore.missouri.edu/PDF/FastQC_Manual.pdf).

Next, if we examine the lack of improvement for the Sequence Duplication Levels we can see there is no improvement. Again, taking into account platform bias is crucial to understand the quality of data. We can choose to ignore this warning because in order to be able to observe lowly expressed transcripts in RNA-seq data, it is  common to over-sequence high expressed transcripts and so potentially create a large set of duplicates. This results in high overall duplication, however, an examination of the distribution of duplicates in a specific genomic region will allow the distinction between over-sequencing and general technical duplication [![(Babraham Bioinformatics(](https://www.bioinformatics.babraham.ac.uk/projects/fastqc/Help/3%20Analysis%20Modules/8%20Duplicate%20Sequences.html)](https://www.bioinformatics.babraham.ac.uk/projects/fastqc/Help/3%20Analysis%20Modules/8%20Duplicate%20Sequences.html).

Though there is the warning for Sequence Length Distribution, since there appears to be no warning or failure for poly A tails or other Over Represented Sequences and coupled with the overall good quality in the rest of the report, we can continue with the trimmed reads in our analysis.


## Assembly Quality Assessment

* What intermediate steps generate informative output about the assembly?

Log files are generated in the intermediate steps of the canu assembly which provides useful information in the form of status messages, execution logs, and some analysis to the console. Most of the analysis is captured in the report file as well. Here is a snippet showing coverage and the report contains information on the number and length of reads trimmed.

<img src="https://github.com/AlinaO311/GenomeAnalysis/blob/master/analysis/assembly/Canu(1).png"  width="600" height="400">

* How many contigs do you expect? How many do you obtain?

[![Zhang et. al(2017) ](https://www.ncbi.nlm.nih.gov/pubmed/29162049)](https://www.ncbi.nlm.nih.gov/pubmed/29162049) found assembled 1 fully circularized chromosomal sequence of roughly equal size to the largest contig identified here as well as 6 plasmids. Here I found 8 contigs of which 1 is the circularized genome and the others plasmids are similar in number and size to those the researchers identified.

### Canu

<img src="https://github.com/AlinaO311/GenomeAnalysis/blob/master/analysis/assembly/Quast_canu(1).png"  width="600" height="600">

<img src="https://github.com/AlinaO311/GenomeAnalysis/blob/master/analysis/assembly/Quast_canu(2).png"  width="400" height="400">

#### Mummerplot of Canu contigs aligned to Reference(E475)

<img src="https://github.com/AlinaO311/GenomeAnalysis/blob/master/analysis/assembly/Quast_canu(3).png"  width="400" height="400">

* What is the difference between a ‘contig’ and a ‘unitig’?

Contigs consist of unitigs(one or more), that is a maximal set of reads in a layout that aggregate cover a contiguous interval. A unitig is uniquely assembleable subset of overlapping fragments. A unitig is a high confidence contig that is fully consistent with all the data including reads, overlaps, and mate constraints [![(Celera_Assembler_Terminology) ](http://wgs-assembler.sourceforge.net/wiki/index.php/Celera_Assembler_Terminology)](http://wgs-assembler.sourceforge.net/wiki/index.php/Celera_Assembler_Terminology).

### Spades

<img src="https://github.com/AlinaO311/GenomeAnalysis/blob/master/analysis/assembly/Quast_spades(1).png"  width="600" height="600">

<img src="https://github.com/AlinaO311/GenomeAnalysis/blob/master/analysis/assembly/Quast_spades(2).png"  width="400" height="400">

#### Mummerplot of Spades contigs aligned to Reference(E475)

<img src="https://github.com/AlinaO311/GenomeAnalysis/blob/master/analysis/assembly/Quast_spades(3).png"  width="400" height="400">

* What is the difference between a ‘contig’ and a ‘scaffold’?

A scaffold represents a single sequence that possibly includes gaps. A scaffold is an ordered and oriented set of one or more contigs with distances assigned to the gaps between contigs. Each gap distance is computed from mate pairs that are anchored in neighbor contigs and span the gap. A contig consists of a set of reads with a layout that includes all the reads and leaves no gaps. It is a multiple sequence alignment of the reads and a consensus sequence.


* What do measures like N50, N90, etc. mean? How can they help you evaluate the quality of your assembly? Which measure is the best to summarize the quality of the assembly (N50, number of ORFs, completeness, total size, longest contig ...)

The N50 is defined as the minimum contig length needed to cover 50% of the genome such the sum of the lengths of all contigs of size N50 or longer contain at least 50% of the total genome sequence. Therfore the N90 is the minimum contig length to cover 90 percent of the genome.I would not select one best measure to summarize the quality of the assembly but, rather look at total of the measures including N50, the largest contig, the  total size, the number of contigs and GC content. Each parameter could suggest a poor or good assembly on its own, but using all of them together provides a more accurate prediction. Though, the most important statistic will vary depending on the stringency of the research question.

As for our research aim, although the Spades assembly appears to provide a better mummerplot for the contigs against the reference, the Canu report had more similar findings to that from the paper including the number of contigs and the size of the largest contig. Both reports showed a very similar GC content of the assemblies to the reference assembly but, to conduct the analysis as similarly to the researchers as possible it is best to proceed with data that is more similar to that from the research. 


* How does your assembly compare with the reference assembly? What can have caused the differences?

The assembly with the Canu assembler is the most similar to the reference assembly, but this can be verified with further homology and synteny comparison. Any differences could be attributed to the choice of parameters used in assemblers as well as intermediate processing steps.

* Why do you think your assembly is better/worse than the public one?

The assembly is slightly worse, as later on we'll see that only some of the researcher identified genes are found in this assembly and additionally differences in the genes with the most differential expression. Could be worse to a different assembler being used. Could be parameters used in the assemblers used. Could be the parameters in any software used. Could be due to difference in alignment tools as well. 

### BCFtools quality and Variants

* What is the structure of a SAM file, and how does it relate to a BAM file?

SAM stands for Sequence Alignment Map format and it is a tab-delimited text format that begins with a (optional) header section followed by alignment section. BAM files store the same data from a SAM file in a compressed binary representation.

* What is the structure of vcf and bcf files?

VCF is designed for SNPs, short INDELs, and for structural variations. VCF is a text file format containing meta-information lines, a header line, and followed by data lines each containing information about a position in the genome. BCF is the binary variant call format and keeps the same information in VCF, while much more efficient to process.

* How many SNPs and INDELs do you get?

491 SNPs and 1 INDEL

* How is the quality of the of those variants?

Out of the SNPs in the file, 491 had a quality higher than 30.

* What is the difference between the variant quality, the mapping quality and the fastq quality?

VAriant qualities, labeled as QUAL, is a scaled probability measure the single base was called incorrectly. The call in the VCF file is derived from potentially thousands of reads. Mapping quality in BWA, labeled as MAPQ, is not so clearly interpreted but, is similar to a Phred score in a fastq file in that it’s a simple transformation of the probability that the mapped position is wrong. FastQ quality is measured by Phredd(33 or 64) scores based on a single read that the amino acid at a sequencing position is wrong based on the sequencing technology. 

## Synteny Analysis

* What types of features are detected by the software? Which ones are more reliable a priori?

Prokka finds and annotates features such as protein coding regions, RNA genes( tRNA, rRNA, etc.) present on on a sequence. First, protein coding regions on the genome are identified then the function of the encoded protein is predicted by similarity to proteins in one of many protein or protein domain databases. As the CDS are directed first, those already labeled with functional annotation are likely to be more reliable for future purposes.

* How many features of each kind are detected in your contigs? Do you detect the same number of features than the authors? How do they differ?

<img src="https://github.com/AlinaO311/GenomeAnalysis/blob/master/analysis/expression_analysis/BCF(1).png"  width="900" height="600">

Here are some of the features detected in my annotation file. While the paper does not provide specifics on the features identified in their annotation, I can conclude that 4 out of 5 annotated features have been identified. Although, further analysis revealed what researchers may have identified as manY_2

    tig00000001_pilon	Prodigal:2.6	CDS	285829	286260	.	-	0	ID=EJMHCFKD_00267;    eC_number=2.7.1.197;Name=cmtB_1;gene=cmtB_1;inference=ab initio prediction:Prodigal:2.6,similar to AA sequence:UniProtKB:P69824;locus_tag=EJMHCFKD_00267;product=Mannitol-specific cryptic phosphotransferase enzyme IIA component


* How many genes are annotated as ‘hypothetical protein’? Why is that so? How would you tackle that problem?

There were 1304 genes annotated as hypothetical,this is because the function of a considerable number of coding sequences still cannot be predicted. However, these proteins are believed to play an important role in the cell and their annotation can lead to knowledge about new structures, functions and pathways. One way to tackle proteins with unknown function is to assign by homology-based gene annotation based on correlation with known proteins [![(da Costa WLO, Araújo CLdA, Dias LM, Pereira LCdS, Alves JTC, Araújo FA, et al., 2018)]( https://journals.plos.org/plosone/article?id=10.1371/journal.pone.0198965)]( https://journals.plos.org/plosone/article?id=10.1371/journal.pone.0198965). 

* How can you evaluate the quality of the obtained functional annotation?

A good way to evaluate the quality is by comparing your sequence to that of a close relative and comparing the functional annotation of the genes found in common between the species. BLAST in combination with a gene comparison visualization tool, such as ACT/Artemis or IGV, are the usual tools for these quality analyses.

* How relevant is the output format that you choose for BLAST?

The output format from BLAST was chosen to be compatible with ACT/Artemis, this tool takes in tabular blast files for comparison.

<img src="https://github.com/AlinaO311/GenomeAnalysis/blob/master/analysis/annotation/Screenshot_20190527_203459.png"  width="400" height="400">

This is an overall comparison of the my assembled genome with that of the reference and we can see that there is a good overlap of genes that are found to be similar between the two, meaning that our assembly overall is of comparable quality to other assembled genomes.

###### purD/purH 

<img src="https://github.com/AlinaO311/GenomeAnalysis/blob/master/analysis/annotation/purD.png"  width="400" height="400">

This image shows the comparison of the assembled genome(top sequence) with a close relative E1162 strain of _E.faecium_ (bottom sequence), highlighting the coding sequence area where the annotated gene purD/purH were found. This is significant because it shows the presence of one of the genes identified as contributing to _E.faecium_ growth in serum can be seen to be conserved between the two species. These genes are reportedly involved in de novo nucleotide biosynthesis.

###### pyrF

<img src="https://github.com/AlinaO311/GenomeAnalysis/blob/master/analysis/annotation/pyrF.png"  width="400" height="400">

This image shows another coding sequence area where the annotated gene pyrF(another gene involved involved in de novo nucleotide biosynthesis) was found to be conserved between E1162 and E475. 

###### pyrk_2

<img src="https://github.com/AlinaO311/GenomeAnalysis/blob/master/analysis/annotation/pyrk_2.png"  width="400" height="400">
 
This image shows the coding sequence area where the annotated gene pyrk_2(one of the genes involved involved in de novo nucleotide biosynthesis) was found to be conserved between E1162 and E475.

## Differential Expression

* What is the distribution of the counts per gene? Are most genes expressed? How many counts would indicate that a gene is expressed?

<img src="https://github.com/AlinaO311/GenomeAnalysis/blob/master/analysis/expression_analysis/CountsPerGene.png"  width="400" height="400">

The distribution of counts per gene appears to fit a normal distribution with a log-transformed expression where proportional chances rather than additive changes are modeled.

Out of all labeled genes in the annotation file, DESeq analysis showed around 92% of genes from the HTseq counts file as differentially expressed. Genes with low counts across all samples provide little evidence for differential expression and they interfere with some of the statistical approximations that are used later in the pipeline. They also add to the multiple testing burden when estimating false discovery rates, reducing power to detect differentially expressed genes. These genes should be filtered out prior to further analysis. Therefore the number of counts of expressed is less informative that determining statistically significant differential expression between two populations. The more important issues are that there are biological replicates, as any statistical significance will only be possible with replication. 

* If your expression results differ from those in the published article, why could it be?

It was not specified in the paper, but hypothetical proteins could have been removed or the thresholds they may have used for identifying significant expression was likely something that was determined based on other data or specifications the original researchers had.

* How do the different samples and replicates cluster together?

<img src="https://github.com/AlinaO311/GenomeAnalysis/blob/master/analysis/expression_analysis/PCA.png"  width="400" height="400">

As we can see with the  PCA plot, almost 100% of the variation in expression can be explained by the condition, BH or Serum. We can see Serum treated samples are closely clutered together, likely because the more restrictive condition for these samples mean that only specific genes can be expressed to ensure survival of the bacteria. 

* What effect and implications has the p-value selection in the expression results?

The p-value measures the likelihood of observing our data if no real difference existed by taking into account the mean difference, the variance and the sample size. A difference in expression between groups could signify the genes that may be involved in the antibiotic resistance ability of the bacterium. However, there will always be some difference in expression between groups due to chance therefore it is the size of this difference in comparison to the variance that signifies if the expression difference is significant or not. If the difference is large but the variance is also large, then the difference may not be significant but, a small difference coupled with a very small variance could be significant.

* What is the q-value and how does it differ from the p-value? Which one should you use to determine if the result is statistically significant?

The q-value is an adjusted p-value that taking in to account the false discovery rate (FDR). It becomes necessary to use the q-value when analyzing thousands of variables, in our case gene expression levels, from a small number of samples. With a p-value of 0.05, we would accept that 5% of all tests would be false positives whereas with an FDR-adjusted p-value (the q-value) 0.05 we would accept that 5% of the tests found to be statistically significant will be false positives. Therefore the results would include less false positive and be more significant using the q-value.

* Do you need any normalization step? What would you normalize against? Does DESeq do it?

DESeq2 performs an internal normalization where geometric mean is calculated for each gene across all samples. This corrects for library size and RNA composition bias, which can arise for example when only a small number of genes are very highly expressed in one experiment condition but not in the other. Nonetheles, the resulting data was normalized in a number of ways to better explore and visualize the data.

###### Example of the MA plot with results from DESeq normalization

<img src="https://github.com/AlinaO311/GenomeAnalysis/blob/master/analysis/expression_analysis/Res_MAplot.png"  width="400" height="400">

###### MA plots with results from shrinkage factors using "apeglm", "normal", "ashr"
<img src="https://github.com/AlinaO311/GenomeAnalysis/blob/master/analysis/expression_analysis/Various_MAplots.png"  width="400" height="400">

The plotMA function highlights differentially expressed genes (as determined by the adjusted p-value). We can see the clear dispersion of the difference in gene expression of those from BH(grey) versus the samples from Serum(red) treatment.

###### Heatmap of Top 60-100 Expressed Genes

<img src="https://github.com/AlinaO311/GenomeAnalysis/blob/master/analysis/expression_analysis/top_60-100_genes.png"  width="600" height="600">

###### Heatmap of Top(and least) Expressed Genes

<img src="https://github.com/AlinaO311/GenomeAnalysis/blob/master/analysis/expression_analysis/top_genes_heatmap.png"  width="1200" height="1200">

Further analysis of the top expressed genes could reveal more overlap antibiotic resistant genes as well as the manY_2 phosphotransferase subunit gene. The top expressed genes for the heatmaps did not match those genes that were identified by researchers to be significant for growth and survival of _E.faecium_ in Serum. It is likely that somewhere along the mapping or differential analysis, something was not quite right as the genes purD,purH,pyrF,pyrK_2 are present in the samples but were not identified as the top expressed genes. Perhaps there is more filtering that should be done or a different technique the researchers used to identify the significant proteins.

## Antibiotic Resistance Potential

This is the list of identified Antibiotic resistant potential genes identified in ResFinder from the annotation file. There are the same VanA and msrC resistant genes identified by the original researchers.

<img src="https://github.com/AlinaO311/GenomeAnalysis/blob/master/analysis/annotation/ResFinder.png"  width="600" height="600">