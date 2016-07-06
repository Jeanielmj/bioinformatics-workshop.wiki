> In progress (July 6th)

* https://wiki.hpcc.msu.edu/display/Bioinfo/Trimmomatic
* http://www.usadellab.org/cms/uploads/supplementary/Trimmomatic/TrimmomaticManual_V0.32.pdf
* https://www.biostars.org/p/191505/

Based on the results of our FastQC quality reports, we will then run appropriate trimming and filtering of the sequencing reads. In this tutorial we are going to filter and trim sequences using [Trimmomatic](http://www.usadellab.org/cms/?page=trimmomatic).

[Trimmomatic Manual: V0.32](http://www.usadellab.org/cms/uploads/supplementary/Trimmomatic/TrimmomaticManual_V0.32.pdf)

#### Software/ Tools
Trimmomatic is a tool for trimming Illumina FASTQ data and removing sequence adapters.  When data is sequenced on Illumina, adapters are added for the fragments to attach to the beads.  If these adapters are not removed they can result in false assembly or other issues.  Additionally, the quality of the sequences varies across the length of the read, and poorer quality regions can be trimmed using Trimmomatic. The output of this step will be trimmed FASTQ files.

>### Trimmomatic Quick Reference
The selection of trimming steps and their associated parameters are supplied on the command line. The current trimming steps are:
* ILLUMINACLIP: Cut adapter and other illumina-specific sequences from the read.
* SLIDINGWINDOW: Performs a sliding window trimming approach. It starts scanning at the 5‟ end and clips the read once the average quality within the window falls below a threshold.
* MAXINFO: An adaptive quality trimmer which balances read length and error rate to maximise the value of each read
* LEADING: Cut bases off the start of a read, if below a threshold quality
* TRAILING: Cut bases off the end of a read, if below a threshold quality
* CROP: Cut the read to a specified length by removing bases from the end
* HEADCROP: Cut the specified number of bases from the start of the read
* MINLEN: Drop the read if it is below a specified length
* AVGQUAL: Drop the read if the average quality is below the specified level
* TOPHRED33: Convert quality scores to Phred-33
* TOPHRED64: Convert quality scores to Phred-64

### Running Trimmomatic on MGHPCC
We will use Trimmomatic to remove adapters (ILLUMINACLIP) and use a sliding window (SLIDINGWINDOW) approach to remove lower quality bases at the end.

First, load the module file for FastQC:

    $ module load trimmomatic/0.32

then you will get information on how to run Trimmomatic

    To run Trimmomatic use 'java -jar $TRIM/trimmomatic'.

You can then run Trimmomatic with any of its given parameters (examples below)

##### Adapter sequences
The MGHPCC has many of the typical adapter sequences already available.  Those files are in
`/share/pkg/trimmomatic/0.32/adapters`

A current list (2016-07-026):
* NexteraPE-PE.fa
* TruSeq2-PE.fa  
* TruSeq2-SE.fa  
* TruSeq3-PE-2.fa  
* TruSeq3-PE.fa  
* TruSeq3-SE.fa

#### Examples
Adapter Trimming Example

An example of a Trimmomatic command that trims off adapter sequences from paired-end data would be
```
java -jar $TRIM/trimmomatic PE seqfile_R1_001.fastq seqfile_R2_001.fastq s1_pe s1_se s2_pe s2_se ILLUMINACLIP:/mnt/research/common-data/Bio/Trimmomatic/adapters/TruSeq3-PE.fa:2:30:10
```







```
java -jar trimmomatic-0.30.jar SE -phred33 SRR074262.fastq aclippedtrim.fq.gz ILLUMINACLIP:TruSeq2-SE.fa:2:30:10 LEADING:3 TRAILING:3 SLIDINGWINDOW:4:15 MINLEN:25
```
This tells trimmomatic that the quality encoding is phred 33 (modern Illumina) and it will store the results in the compressed file adapter_clipped.fq.gz. Finally it will use TruSeq3 adapters provided by trimmomatic.

Trimmomatic report
```
Input Reads: 9619406 Surviving: 7443332 (77.38%) Dropped: 2176074 (22.62%) TrimmomaticSE: Completed successfully
```

To assess the quality of processed data you should run FastQC for the files with the index “paired”. You will see that there are no longer any red crosses in the FastQC report for these files, which suggests that our processing was successful.

Now we can use these reads for our downstream analysis.

---

| [[Previous Section|Data Quality Assessment]] | [[This Section|Adapter Removal, Trimming, and Filtering]] | [[Next Section|Overview of Tuxedo Protocol]] |
|:------------------------------------:|:--------------------------:|:--------------------------------------------:|
| [[Data Quality Assessment|Data Quality Assessment]]| [[Adapter Removal, Trimming, and Filtering|Adapter Removal, Trimming, and Filtering]]| [[Overview of Tuxedo Protocol|Overview of Tuxedo Protocol]]   
