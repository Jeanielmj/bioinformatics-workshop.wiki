> Issues
* `ln -s` command won't run at all to create softlink to Bowtie2Index 
* Step 6-10 have not been tested
* Step 1 and 2 might be obselete
* upload directory to tophat2 result
* work on explanation on how TopHat works

### Tophat2
TopHat2 is a fast splice junction mapper for RNA-Seq reads. Tophat2 does a transcriptome-aware alignment of the input sequences to a reference genome using the ultra high-throughput short read aligner [Bowtie2
](http://bowtie-bio.sourceforge.net/index.shtml), and then analyzes the mapping results to identify splice junctions between exons.

![HowTopHatWorks](https://github.com/Jeanielmj/bioinformatics-workshop/blob/master/Images/tophat.jpg)
Image source: http://genomebiology.com/2013/14/4/R36 

The raw sequences are aligned to the transcriptome for your reference genome, if you provided a GTF/GFF file. 
Sequences that align to the transcriptome are retained, and their coordinates are translated to genomic coordinates.
Sequences that do not align to the transcriptome are subjected to further analysis where remaining sequences are broken into sub-fragments of at least 25 bases, and these sub-fragments are aligned to the reference genome. If two adjacent sub-fragments align to non-adjacent genomic locations, they are "trans frags" that will be used to infer splice junctions

At the end of the Tophat process, you have a BAM file describing the alignment of the input data to genomic coordinates.  This file can be used as input for downstream applications like Cuffmerge-Cufflinks-Cuffdiff, which will be described in further sections. You will also have files describing the junctions found.

* [Tophat Manual](https://ccb.jhu.edu/software/tophat/manual.shtml) 
* [Tophat Tutorial](https://ccb.jhu.edu/software/tophat/tutorial.shtml) 

TopHat2 command usage:

`tophat2 [options]* <genome_index_base> <reads1_1[,...,readsN_1]> [reads1_2,...readsN_2]`

> When running TopHat with _paired reads_ it is _critical_ that the *_1 files and the *_2 files appear in separate comma-delimited lists, and that the order of the files in the two lists is the same. 

## Running on MGHPCC
### Step 1| Read Alignment with TopHat2
1.   Load the following modules.
     ```
     $ module load bowtie2/2-2.1.0
     $ module load tophat/2.1.1
     ```

2.   Create Bowtie2 index (this has already been done and the reference index can be found under    `./Drosophila_melanogaster/Ensembl/BDGP5.25/Sequence/Bowtie2Index)`.
     ```
     $ bowtie2-build ./Drosophila_melanogaster/Ensembl/BDGP5.25/Sequence/WholeGenomeFasta/genome.fa genome.fa
     ```

3. Create links to your annotation file (.gtf) and Bowtie2 index included with the iGenome package in your working directory (/home/username/rnaseq_workshop), to simplify the next command.
     ```
     $ ln –s ./Drosophila_melanogaster/Ensembl/BDGP5.25/Annotation/Genes/genes.gtf 
     $ ln –s ./Drosophila_melanogaster/Ensembl/ BDGP5.25/Sequence/BowtieIndex/genome.*.
     ```

    You should see filename `gene.gtf` and `genome` in your current directory.

4. Create a shell script, `tophat2_job.sh`, with all your tophat commands.

   ```
   #!/bin/bash

   #BSUB -q short
#BSUB -W 1:00
#BSUB -n 8
#BSUB -R "rusage[mem=2048]"
#BSUB -J "tophat2_job"
#BSUB -o tophat2.out
#BSUB -e tophat2.err

# only if you did not already load it through your command line
module load bowtie2/2-2.1.0
module load tophat/2.1.1

tophat -p 2 -r 200 -G genes.gtf -o C1_R1_thout genome.fa data/GSM794483_C1_R1_1.fq data/GSM794483_C1_R1_2.fq
tophat -p 2 -r 200 -G genes.gtf -o C1_R2_thout genome.fa data/GSM794484_C1_R2_1.fq data/GSM794484_C1_R2_2.fq
tophat -p 2 -r 200 -G genes.gtf -o C1_R3_thout genome.fa data/GSM794485_C1_R3_1.fq data/GSM794485_C1_R3_2.fq
tophat -p 2 -r 200 -G genes.gtf -o C2_R1_thout genome.fa data/GSM794486_C2_R1_1.fq data/GSM794486_C2_R1_2.fq
tophat -p 2 -r 200 -G genes.gtf -o C2_R2_thout genome.fa data/GSM794487_C2_R2_1.fq data/GSM794487_C2_R2_2.fq
tophat -p 2 -r 200 -G genes.gtf -o C2_R3_thout genome.fa data/GSM794488_C2_R3_1.fq data/GSM794488_C2_R3_2.fq
```

   Due to the size of the data and length of run time, the program has already been run for you. We will submit the job, but because we cannot wait for it to complete, we will be looking through already generated results.

5. Submit your tophat2_job.sh
   ```
   $ bsub < tophat2_job.s
   ```

6. Examine tophat2 results. Take a look at the output files produced by one tophat2 run.
   ```
   cd ../somewhere
   cd C1_R1_thout
   ls 
   ```
You will see all files as listed below:

   `accepted_hits.bam  deletions.bed  insertions.bed  junctions.bed  left_kept_reads.info  logs`

The mapping result is saved in BAM format in accepted_hits.bam. 
Splice junctions are saved in BED format in junctions.bed. 
Deletions and insertions are also in BED format in deletions.bed and insertions.bed. 
You can take a look at junctions.bed using “less” command. 
However, you cannot look at accepted_hits.bam because it is in binary format. 

##### Optional Exercises
7. Examine a BAM file
   ```
   $ head accepted_hits.bam
   $ samtools view accepted_hits.bam | head
   ```

8. Find a spliced alignment. 
   
   How is a spliced sequence represented in the BAM file?
   Which field in our file contains the cigar score?
   ```
   # Finding Cigar score field
   $ samtools view accepted_hits.sorted.bam | head  

   # Let's parse the bam file to pull out just spliced alignments.
   $ samtools view accepted_hits.sorted.bam | cut -f 1,6 | grep 'N'|head
   ```
  The CIGAR string "66M76N9M" represents a spliced sequence. The codes mean:
   * 66M - the first 66 bases match the reference
   * 76N - there are then 76 bases on the reference with no corresponding bases in the sequence (an intron)
   * 9M - the last 17 bases match the reference
 
9. Let's count spliced sequences
   
   How many spliced sequences are there in the C1_R1 alignment file?
   ```
   $ samtools view accepted_hits.sorted.bam | cut -f 6 | grep 'N' | wc -
   ```

10. Samtools flagstat
   ```
   # Lets run samtools flagstat on our tophat bam file:
   $ samtools flagstat accepted_hits.sorted.bam
   ```
   
Reference:
* http://genomebiology.biomedcentral.com/articles/10.1186/gb-2013-14-4-r36
* https://wikis.utexas.edu/display/bioiteam/Mapping+with+Tophat+Exercises