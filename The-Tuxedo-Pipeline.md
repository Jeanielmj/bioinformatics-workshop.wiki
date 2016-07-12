#### The Tuxedo Pipeline is a suite of tools for RNA-seq analysis, also known as the Tophat/Cufflinks 

![Tuxedo Protocol](https://github.com/Jeanielmj/bioinformatics-workshop/blob/master/Images/tuxedo_workflow.png)

In this module, you will explore a fairly typical RNA-seq analysis workflow using the Tuxedo pipeline based on the original [RNA-seq analysis protocol using Tuxedo in Nature Protocol by Trapnell et al. 2012](http://www.nature.com/nprot/journal/v7/n3/full/nprot.2012.016.html).

### Tuxedo data requirements
* Raw sequence data (fastq)
  * Simulated RNA-seq data are provided to you; the data contains 75 bp paired-end reads that have been generated in silico to replicate real gene count data from Drosophila. 
The data simulates two biological groups with three biological replicates per group (6 samples total). 

      12 raw data files have been provided for all our further RNA-seq analysis:  
      * c1_r1, c1_r2, c1_r3 from the first biological condition 
      * c2_r1, c2_r2, and c2_r3 from the second biological condition

* A reference genome, indexed for the Bowtie or Bowtie2 aligner 
* Optionally, a set of known splice variants in the form of a GTF (gene transfer format) or GFF (gene feature format) file

### Workflow
1. map reads against the Drosophila genome (tophat)
2. assemble the transcripts (cufflinks)
3. merge the assemblies (cuffmerge)
4. compute differential expression (cuffdiff)
5. examine the differential expression results (using Linux, IGV and cummeRbund)

Due to the size of the data and length of run time, most of the programs have already been run for this module. The commands run are in different *.sh files. We will spend some time looking through these commands to understand them. You will then be parsing the output, finding answers, and visualizing results.


Resources:
* [Differential gene and transcript expression analysis of RNA-seq experiments with TopHat and Cufflinks](http://www.nature.com/nprot/journal/v7/n3/full/nprot.2012.016.html) -- The original RNA-seq analysis protocol using Tuxedo in Nature Protocol by Trapnell et al. 2012
* [Cufflinks project webpage and link to source code](http://cole-trapnell-lab.github.io/cufflinks/)
* [Link to example data we will be using in this tutorial](http://www.ncbi.nlm.nih.gov/geo/query/acc.cgi?acc=GSE32038)

---

| [[Previous Section|Adapter Removal, Trimming, and Filtering]] | [[This Section|The Tuxedo Pipeline]] | [[Next Section|Read Alignment with TopHat2]] |
|:------------------------------------:|:--------------------------:|:--------------------------------------------:|
| [[Adapter Removal, Trimming, and Filtering]]| [[The Tuxedo Pipeline]]| [[Read Alignment with TopHat2]]   
