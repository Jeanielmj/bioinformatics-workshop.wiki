This pipeline uses an annotated genome to identify differential expressed genes/ transcript.

![RNA-Seq Pipeline](https://github.com/Jeanielmj/bioinformatics-workshop/blob/master/Images/RNA-SeqPipeline.png)

### 1. Quality Assessment (with FastQC)
Quality of raw sequence (reads) data assessed by FastQC. 
FastQC generates quality summaries of data (e.g. Per base sequence quality report, sequence duplication levels, overrepresented sequences) which will be evaluated in order to detect sequencing errors, PCR artifacts, or contaminations prior to downstream analysis.

### 2. FASTQ Pre-processing (with Trimmomatic)
Quality assessment process will determine if any preprocessing of the raw data is required, and if so, preprocessing is performed using Trimmomatic to filter low-quality reads, trim adaptor sequences, and/ or eliminate poor-quality.

### _The Tuxedo protocol will take users from the raw fastq files to biological insights (on differential gene/ transcript expression) through the use of TopHat2 and Cufflinks._

### 3. Read Alignment/ Mapping with Tophat2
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

### 4. Transcript Assembly with Cufflink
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

### 5. Differential Analysis with Cuffdiff
Cuffdiff, a part of the Cufflinks package, takes the aligned reads from two or more conditions and reports genes and transcripts that are differentially expressed using a rigorous statistical analysis.

Cufflinks includes a separate program, Cuffdiff, which calculates
expression in two or more samples and tests the statistical significance
of each observed change in expression between them. The
statistical model used to evaluate changes assumes that the number
of reads produced by each transcript is proportional to its abundance
but fluctuates because of technical variability during library
preparation and sequencing and because of biological variability
between replicates of the same experiment. Despite its exceptional
overall accuracy, RNA-seq, like all other assays for gene expression,
has sources of bias. These biases have been shown to depend
greatly on library preparation protocol. Cufflinks and Cuffdiff 
can automatically model and subtract a large fraction of the bias in
RNA-seq read distribution across each transcript, thereby improving
abundance estimates.

Although RNA-seq is often noted to have substantially less
technical variability than other gene expression assays (e.g., microarrays),
biological variability will persist40. Cuffdiff allows you to
supply multiple technical or biological replicate sequencing libraries
per condition. With multiple replicates, Cuffdiff learns how read
counts vary for each gene across the replicates and uses these variance
estimates to calculate the significance of observed changes in
expression. We strongly recommend that RNA-seq experiments
be designed in replicate to control for batch effects such as variation
in culture conditions. Advances in multiplexing techniques during
sequencing now make it possible to divide sequencing output
among replicates without increasing total sequencing depth
(and thus cost of sequencing).

Cuffdiff reports numerous output files containing the results of
its differential analysis of the samples. Gene and transcript expression
level changes are reported in simple tabular output files that
can be viewed with any spreadsheet application (such as Microsoft
Excel). These files contain familiar statistics such as fold change (in
log2 scale), P values (both raw and corrected for multiple testing)
and gene- and transcript-related attributes such as common name
and location in the genome.
Cuffdiff also reports additional differential analysis results
beyond simple changes in gene expression. The program can identify
genes that are differentially spliced or differentially regulated
via promoter switching. The software groups together isoforms of a
gene that have the same TSS. These TSS groups represent isoforms
that are all derived from the same pre-mRNA; accordingly, changes
in abundance relative to one another reflect differential splicing of
their common pre-mRNA. Cuffdiff also calculates the total expression
level of a TSS group by adding up the expression levels of the
isoforms within it. When a gene has multiple TSSs, Cuffdiff looks
for changes in relative abundance between them, which reflect
changes in TSS (and thus promoter) preference between conditions.
The statistics used to evaluate significance of changes within
and between TSS groupings are somewhat different from those
used to assess simple expression level changes of a given transcript
or gene. Readers interested in further statistical detail should see
the supplemental material of Trapnell _et al_.

### 6. Visualization with CummeRbund
CummeRbund renders Cuffdiff output in publication-ready fig-ures and plots.

Cuffdiff provides analyses of differential expression and regulation
at the gene and transcript level. These results are reported in a
set of tab-delimited text files that can be opened with spreadsheet
and charting programs such as Microsoft Excel. The Cuffdiff file
formats are designed to simplify use by other downstream programs.
However, browsing these files by eye is not especially easy,
and working with data across multiple files can be quite difficult.
For example, extracting the list of differentially expressed genes is
fairly straightforward, but plotting the expression levels for each
isoform of those genes requires a nontrivial script.
We have recently created a user-friendly tool, called
CummeRbund, to help manage, visualize and integrate all of the
data produced by a Cuffdiff analysis. CummeRbund drastically
simplifies common data exploration tasks, such as plotting and
cluster analysis of expression data (Fig. 5). Furthermore, you can
create publication-ready plots with a single command. Scripted
plotting also lets you automate plot generation, allowing you to
reuse analyses from previous experiments. Finally, CummeRbund
handles the transformation of Cuffdiff data into the R statistical
computing environment, making RNA-seq expression analysis
with Cuffdiff more compatible with many other advanced statistical
analysis and plotting packages.

## Software/ Tools on HPC
MGHPCC servers have many bioinformatics programs/ softwares installed already.

The biocluster uses 'modules' to systematically organize, version control, and load software and libraries.

Try the command ` module ` to see all of your available options with the tool.

Try the command ` module avail ` to see all of the loaded modules on the server.

## Reference
* Trapnell, C., Roberts, A., Goff, L., Pertea, G., Kim, D., Kelley, D. R., … Pachter, L. (2012). Differential gene and transcript expression analysis of RNA-seq experiments with TopHat and Cufflinks. Nature Protocols, 7(3), 562–78. doi:10.1038/nprot.2012.016
* http://studylib.net/doc/10128759/rnaseq-analysis

---

| [[Previous Section| Overview of RNA-seq Experiment]] | [[This Section|RNA Seq Analysis Pipeline]] | [[Next Section|RNA-Seq Input Data]] | 
|:------------------------------------:|:--------------------------:|:--------------------------------------------:|
| [[Overview of RNA-seq Experiment]] | [[RNA Seq Analysis Pipeline]] | [[RNA-Seq Input Data]]|
  