####The contents from this page was adapted from [Informatics for RNA Sequencing: A Web Resource for Analysis on the Cloud](http://journals.plos.org/ploscompbiol/article?id=10.1371/journal.pcbi.1004393) [Supplementary Table 7](http://journals.plos.org/ploscompbiol/article/asset?unique&id=info:doi/10.1371/journal.pcbi.1004393.s009)
------------------------------------------------------------------------------------------------------------------------

The following is a summary list of commonly asked questions relating to RNA-seq analysis with links to [BioStar](https://www.biostars.org/) posts where these questions have been addressed by the community.

**Question: Where can I find a list of RNA-seq analysis review papers?**

* _https://www.biostars.org/p/52152/_ 
* _https://github.com/griffithlab/rnaseq_tutorial/wiki/Resources*_

**Question: General discussion of RNAseq analysis pipelines and best practices**
* _https://www.biostars.org/p/6615/_
* [General resources for RNA-seq analysis from Griffith et al.](http://journals.plos.org/ploscompbiol/article/asset?unique&id=info:doi/10.1371/journal.pcbi.1004393.s010)

**Question: Should I include biological replicates in my RNA-seq experimental design? If so, how many?**
* Yes. RNA-seq can be used to quantify transcript levels from
a sample. In order to perform useful statistics, one sample is
insufficient. Replicates must be used to appropriately power
such statistics. The RNA-seq method is an impressive
advancement with many applications for studying RNA
biology but it does not eliminate biological variability. If the
input samples are heavily degraded or have very low input
amounts it may also be advisable to include certain types of
technical replicates (e.g., making multiple libraries from each
sample). Some studies have shown that for differential
expression analysis, use of additional biological replicates
holds greater value than greater depth once you achieve 10M
reads per samples
* http://www.biostars.org/p/1161/
* http://www.biostars.org/p/68885/

**Question: How much RNA-seq data should I generate? How much total coverage do I need?**
* The question of how much coverage is necessary for an
experiment is very difficult to answer and depends on
experimental goals [Sims et al.](http://www.nature.com/nrg/journal/v15/n2/full/nrg3642.html). A common target used at our
center is that at least 10,000 transcripts have at least >20x coverage over at least 50% of their known exon-exon junctions. This is usually obtained by a 200-300 million read run of 1-2 lanes of Illumina HiSeq data (40-100 Gb). The
ENCODE consortium and other large-scale sequencing initiatives have also published guidelines on this question [(S3
Table)|(http://journals.plos.org/ploscompbiol/article/asset?unique&id=info:doi/10.1371/journal.pcbi.1004393.s005]. A more precise answer to this question depends on a number
of factors, but the most important of these is the analytical
question being asked of the data [278]. For example, the
experiment may call for gene expression estimates, de novo
transcriptome assembly, alternative expression analysis, or
fusion detection. Published reports have argued that as little
as 10 million reads are sufficient for gene expression
estimation for each sample [277]. While there are clear
statistical benefits to additional samples at the expense of
deeper data on each sample [53, 67], these estimates often
assume that gene expression estimates are the only desired
output of an RNA-seq experiment. Fusion detection,
alternative expression analysis and other analysis strategies
place higher demands on library depth for each sample. The
optimal target sequence depth may also depend on the tissue
type being profiled, method of RNA isolation, quality of input
RNA, library construction method, and other experimental
design factors (S3 Table). Furthermore, sequencing
parameters such as read length or choice of paired versus
unpaired read types influence read alignment efficiency and
therefore may influence the total amount of read data needed.
Given the number of factors involved, there is no single right
answer as to the amount of RNA-seq data needed. One
strategy for setting this experimental design parameter is to
base the decision on comparison to existing publications with
similar goals. A more reliable approach is to determine
analysis goals, identify metrics that measure the desired
output (genes detected, exon-exon junctions resolved, etc.)
and conduct a pilot experiment where a small subset of your
libraries is sequenced deeply. The resulting data can then be
analyzed, saturation curves produced and the amount of data
needed can be determined by a return on investment analysis
[269]. 
* https://www.biostars.org/p/65501/

**Question: How do I assess the quality of an RNA-seq library? What tools are available?**
* https://www.biostars.org/p/103090/
* 
