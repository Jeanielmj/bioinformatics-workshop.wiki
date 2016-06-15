## FASTQ Quality Control 

As you now know, the FASTQ format is a next generation sequencing specific format for storing raw sequence reads. This file format contains the sequence as well as the sequencer's assessment of the probability of each base being correctly called (i.e. read quality score). There are a number of tools for evaluating the quality of sequencing based on the FASTQ file itself, but a commonly used one is [[FastQC|http://www.bioinformatics.babraham.ac.uk/projects/fastqc/]]. 

### What is FastQC? 

FastQC is an application which reads raw sequence data from high throughput sequencers and runs a set of quality checks to produce a report which allows you to quickly assess the overall quality of your run, and to spot any potential problems or biases.

This software can be run in one of two modes. It can either run as a stand alone interactive application (i.e. desktop application) for the immediate analysis of small numbers of FASTQ files, or it can be run in a non-interactive mode (i.e. linux command-line) where it would be suitable for integrating into a larger analysis pipeline for the systematic processing of large numbers of files. In either case, the result is a set of files, including an web report of the results. 

Watch [[this FastQC tutorial video|https://www.youtube.com/watch?v=bz93ReOv87Y]] which demonstrates the use of FastQC to analyse some sequence data and goes through the results to explain what a good dataset looks like, and what sort of problems you might encounter.

Use the [[FastQC Documentation on Analysis Modules|http://www.bioinformatics.babraham.ac.uk/projects/fastqc/Help/]] to help interpret the results in the report.

Try to run FastQC on your FASTQ files:

    code chunk or link to download code or name of .Rmd