**Pre-processing Flowchart**

![Preprocessing Flowchart](https://github.com/Jeanielmj/bioinformatics-workshop/blob/master/Images/PreprocessingFlowchart2.jpg)

### Purpose of pre-processing data quality control

(1) assess the quality of DNA sequencing data, and 

(2) filter out low quality sequences,

in order to achieve better results in the downstream analysis.

Because no sequencing technology is perfect, raw reads inevitably contain sequencing errors. As you now know, the FASTQ format is a next generation sequencing specific format for storing raw sequence reads. This file format contains the sequence as well as the sequencer's assessment of the probability of each base being correctly called (i.e. read quality score). Therefore, the very first step of fragment analysis is quality control and filtering. This step aims to remove low quality reads.
There are a number of tools for evaluating the quality of sequencing based on the FASTQ file itself, but a commonly used one is [[FastQC|http://www.bioinformatics.babraham.ac.uk/projects/fastqc/]]. 

## Software/ Tool
### What is FastQC? 
FastQC is an application which reads raw sequence data from high throughput sequencers and runs a set of quality checks to produce a report which allows you to quickly assess the overall quality of your run, and to spot any potential problems or biases.
This software can be run in one of two modes. It can either run as a stand alone interactive application (i.e. desktop application) for the immediate analysis of small numbers of FASTQ files, or it can be run in a non-interactive mode (i.e. linux command-line) where it would be suitable for integrating into a larger analysis pipeline for the systematic processing of large numbers of files. In either case, the result is a set of files, including an web report of the results. 
Watch [[this FastQC tutorial video|https://www.youtube.com/watch?v=bz93ReOv87Y]] which demonstrates the use of FastQC to analyse some sequence data and goes through the results to explain what a good dataset looks like, and what sort of problems you might encounter.

Try to run FastQC on your FASTQ files:
* Load FastQC module

          $ module load fastqc/0.10.1

FASTQC has many parameters, but in a simple case we only need to specify -o (path to output directory) and provide a list of FASTQ files on which we want to run quality control. In our example we should type the following:

* Perform QC 
          
          $  bsub -q short -W 1:00 -R rusage[mem=2048] -J "fastQC_job" -o fastQC_report fastqc -t 8 *.fq.gz
 
When the task is completed, the FastQC report, will be in the folder specified as the output location. Since it takes a while to run FastQC in our raw sequence data, it has been done a head of time for you. You can download the FastQC report at this [link]().

The graphic report, which is the most interesting output for us, is the .html file. 
Download it, and open it in any browser.

The FASTQC report is divided into several sections. For example, you can find general information about number and length of reads in the first section, called, “Basic statistics”. The list of potentially undeleted adapters will be in the section, titled, “overrepresented sequences”. Detailed explanation related to the meaning of, and potential problems with, each section of the FASTQC report can be found on this page.

Use the [[FastQC Documentation on Analysis Modules|http://www.bioinformatics.babraham.ac.uk/projects/fastqc/Help/]] to help interpret the results in the report.

[Link to discussion of our dataset quality](link)

These FastQC quality plots give valid and important insights into the read quality and might potentially raise awareness about library preparation problems that might have occurred. After potential problems have been identified and noted down, one would try to remove several errors by using trimming tools such as Trimmomatic to remove low quality bases from the sequence end and (potentially more importantly) to also remove remaining adapters from the reads. 

Reference:
* https://www.biostars.org/p/191504/ -- A tutorial on the basics of the Phred score concept and introduction of important quality metrics used in a majority of quality control bioinformatics tools such as FastQC 

---

| [[Previous Section|Getting Data for Workshop]] | [[This Section|Data Quality Assessment]] | [[Next Section|Adapter Removal, Trimming, and Filtering]] |
|:------------------------------------:|:--------------------------:|:--------------------------------------------:|
| [[Getting Data for Workshop|Getting Data for Workshop]]| [[Data Quality Assessment|Data Quality Assessment]]| [[Adapter Removal, Trimming, and Filtering|Adapter Removal, Trimming, and Filtering]]         |
 