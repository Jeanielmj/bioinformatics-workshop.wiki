**Pre-processing Flowchart**

![Preprocessing Flowchart](https://github.com/Jeanielmj/bioinformatics-workshop/blob/master/Images/PreprocessingFlowchart2.jpg)

> Purpose of Data Quality Assessment:
* **Identify poor/ bad sample and contaminates**  (e.g. problems during library preparation, sequencing that might have occurred)
* Trimming: remove bad bases from read
* Filtering: remove bad reads from library 

## FASTQ Quality Control 
As you now know, the FASTQ format is a next generation sequencing specific format for storing raw sequence reads. This file format contains the sequence as well as the sequencer's assessment of the probability of each base being correctly called (i.e. read quality score). There are a number of tools for evaluating the quality of sequencing based on the FASTQ file itself, but a commonly used one is [[FastQC|http://www.bioinformatics.babraham.ac.uk/projects/fastqc/]]. 

## Software/ Tool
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

These FastQC quality plots give valid and important insights into the read quality and might potentially raise awareness about library preparation problems that might have occurred. After potential problems have been identified and noted down, one would try to remove several errors by using trimming tools such as Trimmomatic to remove low quality bases from the sequence end and (potentially more importantly) to also remove remaining adapters from the reads. 

Reference:
* https://www.biostars.org/p/191504/ -- A tutorial on the basics of the Phred score concept and introduction of important quality metrics used in a majority of quality control bioinformatics tools such as FastQC 
* 

---

| [[Previous Section|Getting Data for Workshop]] | [[This Section|Data Quality Assessment ]] | [[Next Section|Adapter Removal, Trimming, and Filtering]] |
|:------------------------------------:|:--------------------------:|:--------------------------------------------:|
| [[Getting Data for Workshop|Getting Data for Workshop]]| [Data Quality Assessment|Data Quality Assessment]]| [[Adapter Removal, Trimming, and Filtering|Adapter Removal, Trimming, and Filtering]]         |
 