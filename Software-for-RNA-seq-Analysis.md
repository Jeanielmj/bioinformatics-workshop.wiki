### We’ll be using a few different software: (To be filled in)

#### Pre-processing
1. FastQC, for raw sequence data QC and post-alignment QC
2. Flexbar, for read trimming

#### Analysis
RNA-seq analysis tools generally fall into three categories: 
i. those for read alignment (i.e. TopHat);

ii. those for transcript assembly or genome annotation (i.e. Cufflinks); and

iii. those for transcript and gene quantification (i.e. Cuffdiff).

### Preamble
These tools do not address all applications of RNA-seq nor are they the only tools for RNA-seq analysis. In particular, TopHat and Cufflinks require a sequenced genome (reference genome). This protocol also assumes that RNA-seq was performed with either Illumina or SOLiD sequencing machines. Other sequencing technologies such as 454 or the classic capillary electrophoresis approach can be used for large-scale cDNA sequencing, but analysis of such data is substantially different from the approach used here.TopHat and Cufflinks provide a complete RNA-seq workflow, but there are other RNA-seq analysis packages that may be used instead of or in combination with the tools in this protocol. Many alternative read-alignment programs now exist, and there are several alternative tools for transcriptome reconstruction, quantification, and differential expression analysis.

#### Tophat
[Tophat](http://tophat.cbcb.umd.edu/) is a fast splice junction mapper for RNA-Seq reads. It aligns RNA-Seq reads to mammalian-sized genomes using the ultra high-throughput short read aligner [Bowtie](http://bowtie-bio.sourceforge.net/index.shtml), and then analyzes the mapping results to identify splice junctions between exons. 

#### Cufflinks 
[Cufflinks](http://cufflinks.cbcb.umd.edu/) assembles transcripts, estimates their abundances, and tests for differential expression and regulation in RNA-Seq samples. It accepts aligned RNA-Seq reads and assembles the alignments into a parsimonious set of transcripts. Cufflinks then estimates the relative abundances of these transcripts based on how many reads support each one, taking into account biases in library preparation protocols.
* Cuffdiff, a part of the Cufflinks package, takes the aligned reads from two or more conditions and reports genes and transcripts that are differentially expressed using a rigorous statistical analysis.

#### CummeRbund

CummeRbund renders Cuffdiff output in publication-ready fig-ures and plots.

Reference
* Trapnell, C., Roberts, A., Goff, L., Pertea, G., Kim, D., Kelley, D. R., … Pachter, L. (2012). Differential gene and transcript expression analysis of RNA-seq experiments with TopHat and Cufflinks. Nature Protocols, 7(3), 562–78. doi:10.1038/nprot.2012.016

