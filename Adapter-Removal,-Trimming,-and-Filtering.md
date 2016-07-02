#### Before either alignment/mapping of RNA-seq reads to a reference, they must be pre-processed for a number of reasons:
##### 1. [Removing adapters](http://rnaseq.uoregon.edu/#analysis-removing-adapters)
##### 2. [Filtering/Trimming reads by quality](http://rnaseq.uoregon.edu/#analysis-trimming)
##### 3. K-mer filtering/correction 
##### 4. Digital Normalization and Partitioning
##### 5. Paired end merging
##### 6. Removal of other undesirable sequences

Based on the results of the FastQC quality reports, we will now do the cleaning and filtering of the sequencing reads. In this tutorial we are going to filter and trim sequences using Trimmomatic.

#### Software/ Tools
Use Trimmomatic to remove sequence adapter, trimming leading and trailing low quality, and filtering reads by average quality base from the FASTQ files. The output of this step will be trimmed FASTQ files.
* [Trimmomatic Manual: V0.32](http://www.usadellab.org/cms/uploads/supplementary/Trimmomatic/TrimmomaticManual_V0.32.pdf)
* [Trimmomatic Quick Starter Guide](http://www.usadellab.org/cms/?page=trimmomatic)

We will use Trimmomatic to remove adapters and use a sliding window approach to remove lower quality bases at the end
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
