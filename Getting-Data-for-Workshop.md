## The data we’ll be looking at
This guide will use __ bp, singe/paired end reads generated using the Illumina Genome Analyzer.
The RNA sample used was a ______ _______ cell line, taken from this experiment [Link](link)

The data comes off the machine in “fastq” format. 

http://bioinf.wehi.edu.au/bioinfosummer2010/materials/RNAseq_Mapping_Tutorial.pdf

http://www.ncbi.nlm.nih.gov/geo/query/acc.cgi?acc=GSE32038


## Getting Data

1. Log in into **ghpcc06 massrc org**

   `$ ssh <username>@ghpcc06.umassrc.org` on Mac OS or through "PuTTY" for Windows

2. Check that you are in your home directory: `pwd` 

3. Create "rnaseq_workshop" directory
   ```
   $ mkdir rnaseq_workshop
   $ cd rnaseq_workshop
   ```
4. Create a new "refs" folder to put data into current folder file from the web
   ```
   $ mkdir refs
   $ cd ./refs
   $ wget ftp://igenome:G3nom3s4u@ftp.illumina.com/Drosophila_melanogaster/Ensembl/BDGP5.25/Drosophila_melanogaster_Ensembl_BDGP5.25.tar.gz
   ```

5. Unpack compacted files
   ```
   $ tar -xvzf Drosophila_melanogaster_Ensembl_BDGP5.25.tar.gz  
   ```

6. Assuming we stored the package at rnaseq_workshop/, the package expands to contain a folder Drosophila_melanogaster/Ensembl/BDGP5.25/, which has the following structure: Annotation/Sequence.
To check:
   ```
   $ ls Drosophila_melanogaster/Ensembl/BDGP5.25/ 
   Annotation Sequence
   ```
You can also have a look at the first few lines of the fastq file using the head command.
```
$ head -n 8 ../../Sample_reads.fastq
```   
7. The Annotation directory contains another directory called ‘Genes’, which
contains a file called ‘genes.gtf ’. For the time being, create a link to this file in your example working directory (to simplify the commands needed during the protocol). From your working directory (i.e. rnaseq_workshop/refs), type: 
```
$ ln –s ./Drosophila_melanogaster/Ensembl/BDGP5.25/Annotation/Genes/genes.gtf  
```

8. Similarly, create links to the Bowtie index included with the iGenome package: 
```
$ ln –s ./Drosophila_melanogaster/Ensembl/BDGP5.25/Sequence/BowtieIndex/genome.*
```

9. Downloading sequencing data (error: cannot find host name)
```
$ cd .
$ wget ftp://ftp.ncbi.nlm.nih.gov/geo/series/GSE32nnn/GSE32038/suppl/GSE32038_simulated_fastq_files.tar.gz
```

10. Unpack compacted raw sequence files
```
$ tar -xvzf GSE32038_simulated_fastq_files.tar.gz
```
