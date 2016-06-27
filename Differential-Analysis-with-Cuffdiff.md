## Differential analysis with Cuffdiff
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


## Visualization with CummeRbund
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

Step 5| Run Cuffdiff by using the merged transcriptome assembly along with the BAM files from TopHat for each replicate:
```
$ cuffdiff -o diff_out -b genome.fa -p 8 –L C1,C2 -u merged_asm/merged.gtf \
./C1_R1_thout/accepted_hits.bam,./C1_R2_thout/accepted_hits.bam,./C1_R3_thout/ accepted_hits.bam \
./C2_R1_thout/accepted_hits.bam,./C2_R3_thout/accepted_hits.bam,./C2_R2_thout/ accepted_hits.bam
```