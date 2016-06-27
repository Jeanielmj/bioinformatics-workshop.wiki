#### Pre-processing
1. FastQC, for raw sequence data QC and post-alignment QC
2. Flexbar, for read trimming

#### Analysis
RNA-seq analysis tools generally fall into three categories: 
i. those for read alignment (i.e. Bowtie, TopHat, STAR, etc.);

ii. those for transcript assembly or genome annotation (i.e. Cufflinks); and

iii. those for transcript and gene quantification (i.e. Cuffdiff).


MGHPCCC servers have many bioinformatics programs installed already.

The biocluster uses 'modules' to systematically organize, version control, and load software and libraries.

Try the command ` module ` to see all of your available options with the tool.

Try the command ` module avail ` to see all of the loaded modules on the server. Before we can run the correct version of blast, we need to specify the version of blast or blast+ with the correct module.