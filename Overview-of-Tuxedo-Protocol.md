### Preamble
These tools do not address all applications of RNA-seq nor are they the only tools for RNA-seq analysis. In particular, TopHat and Cufflinks require a sequenced genome (reference genome). This protocol also assumes that RNA-seq was performed with either Illumina or SOLiD sequencing machines. Other sequencing technologies such as 454 or the classic capillary electrophoresis approach can be used for large-scale cDNA sequencing, but analysis of such data is substantially different from the approach used here.TopHat and Cufflinks provide a complete RNA-seq workflow, but there are other RNA-seq analysis packages that may be used instead of or in combination with the tools in this protocol. Many alternative read-alignment programs now exist, and there are several alternative tools for transcriptome reconstruction, quantification, and differential expression analysis.

## Read Alignmnet with Bowtie2/ TopHat2 
Alignment of sequencing reads to a reference genome is a core step
in the analysis workflows for many high-throughput sequencing
assays, including RNA-seq.

One of the most popular and to
date most efficient read aligner is [Bowtie2](http://bowtie-bio.sourceforge.net/
index.shtml), which uses an extremely economical data structure
called the FM index to store the reference genome sequence and
allows it to be searched rapidly. Bowtie2 uses the FM index to align
reads at a rate of tens of millions per CPU hour. However, Bowtie2
is not suitable for all sequence alignment tasks. It does not allow
alignments between a read and the genome to contain large gaps;
hence, it cannot align reads that span introns. TopHat was created
to address this limitation.

[TopHat2](http://tophat.cbcb.umd.edu/) uses Bowtie2 as an alignment ‘engine’ and breaks up reads
that Bowtie2 cannot align on its own into smaller pieces called segments.
Often, these pieces, when processed independently, will
align to the genome. When several of a read’s segments align to
the genome far apart (e.g., between 100 bp and several hundred
kilobases) from one another, TopHat2 infers that the read spans a
splice junction and estimates where that junction’s splice sites are.
By processing each ‘initially unmappable’ read, TopHat2 can build
up an index of splice sites in the transcriptome on the fly without
a priori gene or splice site annotations. This capability is crucial,
because, as numerous RNA-seq studies have now shown, our catalogs
of alternative splicing events remain woefully incomplete. Even
in the transcriptomes of often-studied model organisms, new splicing
events are discovered with each additional RNA-seq study.


#### Cufflinks 
[Cufflinks](http://cufflinks.cbcb.umd.edu/) assembles transcripts, estimates their abundances, and tests for differential expression and regulation in RNA-Seq samples. It accepts aligned RNA-Seq reads and assembles the alignments into a parsimonious set of transcripts. Cufflinks then estimates the relative abundances of these transcripts based on how many reads support each one, taking into account biases in library preparation protocols.
* Cuffdiff, a part of the Cufflinks package, takes the aligned reads from two or more conditions and reports genes and transcripts that are differentially expressed using a rigorous statistical analysis.

#### CummeRbund

CummeRbund renders Cuffdiff output in publication-ready fig-ures and plots.

Reference
* Trapnell, C., Roberts, A., Goff, L., Pertea, G., Kim, D., Kelley, D. R., … Pachter, L. (2012). Differential gene and transcript expression analysis of RNA-seq experiments with TopHat and Cufflinks. Nature Protocols, 7(3), 562–78. doi:10.1038/nprot.2012.016
