**Pre-processing Flowchart**

![Preprocessing Flowchart](https://github.com/Jeanielmj/bioinformatics-workshop/blob/master/Images/PreprocessingFlowchart2.jpg)


> Data Quality Assessment :
* Identify poor/ bad sample and contaminates
* **Trimming: remove bad bases from read**
* **Filtering: remove bad reads from library** 

## FASTQ Quality Control 
As you now know, the FASTQ format is a next generation sequencing specific format for storing raw sequence reads. This file format contains the sequence as well as the sequencer's assessment of the probability of each base being correctly called (i.e. read quality score). There are a number of tools for evaluating the quality of sequencing based on the FASTQ file itself, but a commonly used one is [[FastQC|http://www.bioinformatics.babraham.ac.uk/projects/fastqc/]]. 

### What is FastQC? 
FastQC is an application which reads raw sequence data from high throughput sequencers and runs a set of quality checks to produce a report which allows you to quickly assess the overall quality of your run, and to spot any potential problems or biases.
This software can be run in one of two modes. It can either run as a stand alone interactive application (i.e. desktop application) for the immediate analysis of small numbers of FASTQ files, or it can be run in a non-interactive mode (i.e. linux command-line) where it would be suitable for integrating into a larger analysis pipeline for the systematic processing of large numbers of files. In either case, the result is a set of files, including an web report of the results. 
Watch [[this FastQC tutorial video|https://www.youtube.com/watch?v=bz93ReOv87Y]] which demonstrates the use of FastQC to analyse some sequence data and goes through the results to explain what a good dataset looks like, and what sort of problems you might encounter.

Try to run FastQC on your FASTQ files:

* Load FastQC module

          $ module load fastqc/0.10.1

* Perform QC 
          
          $ fastqc –t 8 filename.fastq

This creates 2 directories with output in HTML format for visual inspection in a browser, key statistics and tests are in text file.

Use the [[FastQC Documentation on Analysis Modules|http://www.bioinformatics.babraham.ac.uk/projects/fastqc/Help/]] to help interpret the results in the report.

## [Removing adapters](http://rnaseq.uoregon.edu/#analysis-removing-adapters)

If cDNA insert sizes are sufficiently small and sequencing read lengths sufficiently long, it is possible to generate sequencing reads that contain a portion of adapter sequence at the 3′-end. Therefore, depending on the library preparation method and range of cDNA insert sizes, it may be prudent to trim these artifacts away. Removing these artifacts should improve assembly and/or mapping of sequencing reads. Again, several pieces of software have been developed independently to address this issue, and a subset is referenced in Table 5.1.

## [Filtering/Trimming reads by quality](http://rnaseq.uoregon.edu/#analysis-trimming)

Many end users also elect to discard reads suspected to contain sequencing errors. Reads likely to contain multiple sequencing errors provide less biological information and are expected to hinder assembly and alignment. Some analyses are more tolerant of error than others. For example, de novo assembly requires much cleaner reads than alignment to a reference genome. A common filtering step along these lines is to discard or trim reads containing low quality bases. Reads generated on the Illumina platform are known to have a higher error rate as you move towards the 3′-end of the read, so if a drop in quality is detected within the read, it is normal to trim the rest of the read off. Absolute minimum, average, and sliding-window-average quality scores are commonly used as criteria for discarding and/or trimming reads.

Just how output from the sequencer is translated to base call quality (i.e. the probability of a correct call), depends on the sequencing platform and the version of base-calling software. The sequencing reads, along with the corresponding base call qualities are delivered to the user typically as a FASTQ file (which has the extension ".fastq" or ".fq"). These FASTQ files contain a four-line record for each read, including its nucleotide sequence, a "+" sign separator (optionally with the read identifier repeated), and a corresponding ASCII string of quality characters. Each ASCII character corresponds to an integer i ranging from -5 to 41 (depending on the version of Illumina software used for base-calling), and may be translated to p, the probability that a given base is incorrectly called, using either the "Phred" scale where i = -10*log10(p), or a modified scale where i = -10*log10[p/(1-p)], again, depending on the version of base-calling software used by the sequencer (Cock et al. 2010). 
