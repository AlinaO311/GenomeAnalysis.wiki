# Discussion

Though some of the genes that researchers identified as significant for the survival and growth of _E.faecium_ in Serum were identified in the annotation files here, the differential expression analysis did not confirm those hits as the most significantly different in the samples. A large amount of differentially expressed genes were identified as hypothetical proteins, and though these proteins may be investigated further for their potential contribution to the antibiotic resistance abilities of the bacteria, most of them seem to be conserved genes that while necessary for survival, may not specifically help this strain to persist. Listed here are some of the genes and the function that had the greatest differential expression.

    ID=EJMHCFKD_00831;product=putative ABC transporter ATP-binding protein

    gene=DNPH1;product=2'-deoxynucleoside 5'-phosphate N-hydrolase 1

    gene=purS;product=Phosphoribosylformylglycinamidine synthase subunit PurS

    gene=purD; product=Phosphoribosylamine--glycine ligase

    gene=manZ_5; product=PTS system mannose-specific EIID component

Clearly some may be involved in the functional pathways that were identified by the researcher but, again it would take deeper analysis and more trial to try to reproduce more similar results to the genes that are significant.

Some changes I would have made:

* Bowtie or STAR for RNA-seq mapping to genome assembly

After finishing alignment, further digging showed that BWA-mem may not be the most accurate mapping tool [![(Alignment tool comparison)](https://www.ecseq.com/support/ngs/best-RNA-seq-aligner-comparison-of-mapping-tools)]() but, time did not allow to remapping therefore the results were likely influenced by this outcome.

* Synteny comparison with bcf file

Again, the genes identified and specified as significant may have been influenced by not including the potential variants or indels that could influence the accuracy of the final assembly.

* Individual plasmid identification and analysis

# Future Work

Looking at gene interactions could reveal conditions under which hypothetical proteins become significant. As there are other antibiotic resistance isolates of _E.faecium_, it could be useful to compare the expression analysis of other antibiotic resistant genes identified in those species with those identified here as essential to growth and survival in Human Serum. Continuing with the Tn-seq data would likely have revealed much more information but, unfortunately time did not permit for further analysis.