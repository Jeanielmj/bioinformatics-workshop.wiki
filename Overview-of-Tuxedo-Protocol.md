![](Tuxedo Flowchart)

http://studylib.net/doc/10128759/rnaseq-analysis

### Read Alignmnet with Bowtie2/ TopHat2 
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

[TopHat2](http://tophat.cbcb.umd.edu/) uses Bowtie2 as an alignment
‘engine’ and breaks up reads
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

### Cufflinks
[Cufflinks](http://cufflinks.cbcb.umd.edu/) assembles transcripts, 
estimates their abundances, and tests for differential expression 
and regulation in RNA-Seq samples. It accepts aligned RNA-Seq reads 
and assembles the alignments into a parsimonious set of transcripts. 
Cufflinks then estimates the relative abundances of these transcripts 
based on how many reads support each one, taking into account biases 
in library preparation protocols.


#### Transcript Assembly with Cufflinks 

Accurately quantifying the expression level of a gene from RNAseq
reads requires accurately identifying which isoform of a given
gene produced each read. This, of course, depends on knowing all
of the splice variants (isoforms) of that gene. Attempting to quantify
gene and transcript expression by using an incomplete or incorrect
transcriptome annotation leads to inaccurate expression values.
Cufflinks assembles individual transcripts from RNA-seq reads that
have been aligned to the genome. Because a sample may contain
reads from multiple splice variants for a given gene, Cufflinks must
be able to infer the splicing structure of each gene. However, genes
sometimes have multiple alternative splicing events, and there may
be many possible
reconstructions of the gene model that explain
the sequencing data. In fact, it is often not obvious how many splice
variants
of the gene may be present. Thus, Cufflinks reports a parsimonious
transcriptome assembly of the data. The algorithm reports
as few full-length transcript fragments or ‘transfrags’ as are needed to
‘explain’ all the splicing event outcomes in the input data.

After the assembly phase, Cufflinks quantifies the expression level
of each transfrag in the sample. This calculation is made using a
rigorous statistical model of RNA-seq and is used to filter out background
or artifactual transfrags. Given a
sample, Cufflinks can also quantify transcript abundances by using
a reference annotation rather than assembling the reads. However,
for multiple samples, we recommend that the user quantify genes
and transcripts using Cuffdiff, as described below.

When you are working with several RNA-seq samples, it becomes
necessary to pool the data and assemble it into a comprehensive set
of transcripts before proceeding to differential analysis. A natural
approach to this problem would be to simply pool aligned reads
from all samples and run Cufflinks once on this combined set of
alignments. However, we do not usually recommend this tactic for
two reasons. First, because assembly becomes more computationally
expensive as read depth increases, assembling the pooled alignments
may not be feasible with the machines available in your laboratory.
Second, with a pooled set of reads, Cufflinks will be faced with
a more complex mixture of splice isoforms for many genes than
would be seen when assembling the samples individually, and this
increases the probability that it will assemble the transcripts incorrectly
(associating the wrong outcomes of different splicing events in
some transcripts). A better strategy is to assemble the samples individually
and then merge the resulting assemblies together. There is a
recently developed utility program, Cuffmerge, which handles this
task using many of the same concepts and algorithms as Cufflinks
does when assembling transcripts from individual reads.

Cuffmerge is essentially a ‘meta-assembler’—it treats the assembled
transfrags the way Cufflinks treats reads, merging them together
parsimoniously. Furthermore, when a reference genome annotation
is available, Cuffmerge can integrate reference transcripts into
the merged assembly. It performs a reference annotation-based
transcript (RABT) assembly to merge reference transcripts with
sample transfrags and produces a single annotation file for use in
downstream differential analysis. 

Once each sample has been assembled and all samples have been
merged, the final assembly can be screened for genes and transcripts
that are differentially expressed or regulated between samples.


#### Differential Analysis with Cuffdiff
Cuffdiff, a part of the Cufflinks package, takes the aligned reads from two or more conditions and reports genes and transcripts that are differentially expressed using a rigorous statistical analysis.


### Visualization with CummeRbund

CummeRbund renders Cuffdiff output in publication-ready fig-ures and plots.

Reference
* Trapnell, C., Roberts, A., Goff, L., Pertea, G., Kim, D., Kelley, D. R., … Pachter, L. (2012). Differential gene and transcript expression analysis of RNA-seq experiments with TopHat and Cufflinks. Nature Protocols, 7(3), 562–78. doi:10.1038/nprot.2012.016
