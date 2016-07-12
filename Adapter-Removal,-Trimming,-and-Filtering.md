> Progress
* Look thru given examples again 

Based on the results of our FastQC quality reports, one would then run appropriate trimming and filtering of the sequencing reads. In this tutorial we are going to show examples of raw sequence filtering and trimming using [Trimmomatic](http://www.usadellab.org/cms/?page=trimmomatic).

[Trimmomatic Manual: V0.32](http://www.usadellab.org/cms/uploads/supplementary/Trimmomatic/TrimmomaticManual_V0.32.pdf)

## Software/ Tools
Trimmomatic is a tool for trimming Illumina FASTQ data and removing sequence adapters.  When data is sequenced on Illumina, adapters are added for the fragments to attach to the beads.  If these adapters are not removed they can result in false assembly or other issues.  Additionally, the quality of the sequences varies across the length of the read, and poorer quality regions can be trimmed using Trimmomatic. The output of this step will be trimmed FASTQ files.

Trimmomatic Command Usage:

~~~{.bash}
java -jar <path to trimmomatic jar> [PE/SE] [-threads <threads>] [-phred33 | -phred64] [-trimlog
<logFile>]  [PATH/NAME OF THE INPUT FILE OR FILES] [PATH/NAME OF THE OUTPUT FILES] [OPTIONS OF READS PROCESSING]
~~~

Specification:
* `-phred33` or `-phred64` specifies the base quality encoding. If no quality encoding is specified,
it will be determined automatically (since version 0.32). The prior default was -phred64.
* `-threads` indicates the number of threads to use, which improves performance on multi-core
computers. If not specified, it will be chosen automatically.
* Specifying a `trimlog` file creates a log of all read trimmings, indicating the following details:
   * the read name
   * the surviving sequence length
   * the location of the first surviving base, aka. the amount trimmed from the start
   * the location of the last surviving base in the original read
   * the amount trimmed from the end


Most processing steps (`[OPTIONS OF READS PROCESSING]`) take one or more settings, delimited by ':' (a colon).
The current trimming steps (v0.32) are:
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

## Running Trimmomatic on MGHPCC
We will use Trimmomatic to remove adapters (ILLUMINACLIP) and use a sliding window (SLIDINGWINDOW) approach to remove lower quality bases at the end.

First, load the module file for FastQC:

    $ module load trimmomatic/0.32

then you will get information on how to run Trimmomatic

    To run Trimmomatic use 'java -jar $TRIM/trimmomatic'.

You can then run Trimmomatic with any of its given parameters (examples below).

Note:

The different processing steps occur in the order in which the steps are specified on the
command line. It is recommended in most cases that adapter clipping, if required, is done as
early as possible, since correctly identifying adapters using partial matches is more difficult.

### Adapter sequences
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
We will only be showing examples of paired-end data here. 

For paired-end data, two input files, and 4 output files are specified, 2 for the 'paired' output
where both reads survived the processing, and 2 for corresponding 'unpaired' output where a
read survived, but the partner read did not.

##### Adapter Trimming Example

An example of a Trimmomatic command that trims off adapter sequences from paired-end data would be
~~~{.bash}
java -jar $TRIM/trimmomatic PE seqfile_R1_001.fastq seqfile_R2_001.fastq s1_pe s1_se s2_pe s2_se ILLUMINACLIP:/share/research/trimmomatic/0.32/adapters/TruSeq3-PE.fa:2:30:10
~~~

Inputs:
* The 'seqfile's are the FASTQ paired-end files you got back from the sequencing center.  
* The s1_se, s1_se, s2_pe, and s2_se files are the output files.  

The `ILLUMINACLIP` component is the part that trims off the specified adapters.  We're using the adapter sequence files in /share/research/trimmomatic/0.32/adapters (see above list of adapter files).  The values in this example are the ones typically used, but if you have data where you have different expectation from sequencing, you can change the parameters.  

The ILLUMINACLIP format is:
~~~{.bash} 
ILLUMINACLIP:<fastaWithAdaptersEtc>:<seed mismatches>:<palindrome clip threshold>:<simple clip threshold>
~~~

Parameters:
`fastaWithAdaptersEtc`: specifies the path to a fasta file containing all the adapters, PCR sequences etc. 
`seedMismatches`: specifies the maximum mismatch count which will still allow a full match to be performed 
`palindromeClipThreshold`: specifies how accurate the match between the two 'adapter ligated' reads must be for PE palindrome read alignment 
`simpleClipThreshold`: specifies how accurate the match between any adapter etc. sequence must be against a read 

So, in this example,
* `fastaWithAdaptersEtc` = `/share/research/trimmomatic/0.32/adapters`
* `seedMismatches` = 2
* `palindromeClipThreshold` = 30
* `simpleClipThreshold` = 10

##### Adapter trimming plus quality trimming example
An example of a Trimmomatic command that trims off the adapter sequences and removes low quality base pairs from the beginning and end of the sequence (where low quality bases usually are) is

~~~{.bash}
java -jar $TRIM/trimmomatic PE seqfile_R1_001.fastq seqfile_R2_001.fastq s1_pe s1_se s2_pe s2_se ILLUMINACLIP:/share/research/trimmomatic/0.32/adapters/TruSeq3-PE.fa:2:30:10 LEADING:3 TRAILING:3
~~~

This is the same as above, but it specifies the minimum quality required to keep a base at the beginning (LEADING) and end (TRAILING) of the sequence.  Here 3 is used, because low quality segments are marked as '2' by Illumina.  You could also use the SLIDINGWINDOW parameter to trim off low quality regions.


##### Adapter trimming plus quality trimming example from Trimmomatic manual

~~~{.bash}
java -jar $TRIM/trimmomatic PE seqfile_R1_001.fastq seqfile_R2_001.fastq s1_pe s1_se s2_pe s2_se ILLUMINACLIP:/share/research/trimmomatic/0.32/adapters/TruSeq3-PE.fa:2:30:10 LEADING:3 TRAILING:3 SLIDINGWINDOW:4:15 MINLEN:36
~~~

This will perform the following in this order
Remove Illumina adapters provided in the TruSeq3-PE.fa file (provided). Initially Trimmomatic will look for seed matches (16 bases) allowing maximally 2 mismatches. These seeds will be extended and clipped if in the case of paired end reads a score of 30 is reached (about 50 bases), or in the case of single ended reads a score of 10, (about 17 bases).
Remove leading low quality or N bases (below quality 3).
Remove trailing low quality or N bases (below quality 3).
Scan the read with a 4-base wide sliding window, cutting when the average quality per base drops below 15.
Drop reads which are less than 36 bases long after these steps.


#### Example of Trimmomatic Report
```
Input Reads: 9619406 Surviving: 7443332 (77.38%) Dropped: 2176074 (22.62%) TrimmomaticSE: Completed successfully
```

To assess the quality of processed data you should run FastQC for the files with the index “paired”. You will see that there are no longer any red crosses in the FastQC report for these files, which suggests that our processing was successful.

Now we can use these reads for our downstream analysis.

## Reference
* http://www.usadellab.org/cms/uploads/supplementary/Trimmomatic/TrimmomaticManual_V0.32.pdf
* https://wiki.hpcc.msu.edu/display/Bioinfo/Trimmomatic
* https://www.biostars.org/p/191505/

---

| [[Previous Section|Analyzing FastQC Report]] | [[This Section|Adapter Removal, Trimming, and Filtering]] | [[Next Section|The Tuxedo Pipeline]] |
|:------------------------------------:|:--------------------------:|:--------------------------------------------:|
| [[Analyzing FastQC Report]]| [[Adapter Removal, Trimming, and Filtering]]| [[The Tuxedo Pipeline]]   
