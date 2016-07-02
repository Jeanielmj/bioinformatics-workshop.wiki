**Pre-processing Flowchart**

![Preprocessing Flowchart](https://github.com/Jeanielmj/bioinformatics-workshop/blob/master/Images/PreprocessingFlowchart2.jpg)

#### Before either alignment/mapping of RNA-seq reads to a reference, they must be preprocessed for a number of reasons:

##### 1. [Removing adapters](http://rnaseq.uoregon.edu/#analysis-removing-adapters)
If cDNA insert sizes are sufficiently small and sequencing read lengths sufficiently long, it is possible to generate sequencing reads that contain a portion of adapter sequence at the 3′-end. Therefore, depending on the library preparation method and range of cDNA insert sizes, it may be prudent to trim these artifacts away. Removing these artifacts should improve assembly and/or mapping of sequencing reads. Again, several pieces of software have been developed independently to address this issue, and a subset is referenced in Table 5.1.

##### 2. [Filtering/Trimming reads by quality](http://rnaseq.uoregon.edu/#analysis-trimming)
Many end users also elect to discard reads suspected to contain sequencing errors. Reads likely to contain multiple sequencing errors provide less biological information and are expected to hinder assembly and alignment. Some analyses are more tolerant of error than others. For example, de novo assembly requires much cleaner reads than alignment to a reference genome. A common filtering step along these lines is to discard or trim reads containing low quality bases. Reads generated on the Illumina platform are known to have a higher error rate as you move towards the 3′-end of the read, so if a drop in quality is detected within the read, it is normal to trim the rest of the read off. Absolute minimum, average, and sliding-window-average quality scores are commonly used as criteria for discarding and/or trimming reads.

Just how output from the sequencer is translated to base call quality (i.e. the probability of a correct call), depends on the sequencing platform and the version of base-calling software. The sequencing reads, along with the corresponding base call qualities are delivered to the user typically as a FASTQ file (which has the extension ".fastq" or ".fq"). These FASTQ files contain a four-line record for each read, including its nucleotide sequence, a "+" sign separator (optionally with the read identifier repeated), and a corresponding ASCII string of quality characters. Each ASCII character corresponds to an integer i ranging from -5 to 41 (depending on the version of Illumina software used for base-calling), and may be translated to p, the probability that a given base is incorrectly called, using either the "Phred" scale where i = -10*log10(p), or a modified scale where i = -10*log10[p/(1-p)], again, depending on the version of base-calling software used by the sequencer (Cock et al. 2010). 

#### Software
Use Trimmomatic to remove sequence adapter, trimming leading and trailing low quality, and filtering reads by average quality base from the FASTQ files. The output of this step will be trimmed FASTQ files.
* [Trimmomatic Manual: V0.32](http://www.usadellab.org/cms/uploads/supplementary/Trimmomatic/TrimmomaticManual_V0.32.pdf)
* [Trimmomatic Quick Starter Guide](http://www.usadellab.org/cms/?page=trimmomatic)


