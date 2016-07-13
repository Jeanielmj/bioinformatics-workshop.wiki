> Issues
* work on explanation on how TopHat works
* Work on "exercises" section, prepare sample answer
* Refer to https://github.com/griffithlab/rnaseq_tutorial/wiki/ZIA-Answers

## Tophat2
TopHat2 is a fast splice junction mapper for RNA-Seq reads. Tophat2 does a transcriptome-aware alignment of the input sequences to a reference genome using the ultra high-throughput short read aligner [Bowtie2
](http://bowtie-bio.sourceforge.net/index.shtml), and then analyzes the mapping results to identify splice junctions between exons.

![HowTopHatWorks](https://github.com/Jeanielmj/bioinformatics-workshop/blob/master/Images/tophat.jpg)
Image source: http://genomebiology.com/2013/14/4/R36 

The raw sequences are aligned to the transcriptome for your reference genome, if you provided a GTF/GFF file. 
Sequences that align to the transcriptome are retained, and their coordinates are translated to genomic coordinates.
Sequences that do not align to the transcriptome are subjected to further analysis where remaining sequences are broken into sub-fragments of at least 25 bases, and these sub-fragments are aligned to the reference genome. If two adjacent sub-fragments align to non-adjacent genomic locations, they are "trans frags" that will be used to infer splice junctions

At the end of the Tophat process, you have a BAM file describing the alignment of the input data to genomic coordinates.  This file can be used as input for downstream applications like Cuffmerge-Cufflinks-Cuffdiff, which will be described in further sections. You will also have files describing the junctions found.

* [Tophat Manual](https://ccb.jhu.edu/software/tophat/manual.shtml) 
* [Tophat Quick Tutorial](https://ccb.jhu.edu/software/tophat/tutorial.shtml) 

## Running TopHat2 
TopHat2 command usage:

`tophat2 [options]* <genome_index_base> <reads1_1[,...,readsN_1]> [reads1_2,...readsN_2]` 

Input:
* `genome_index_base` : the basename of the genome index to be searched
* `reads1_1[,...,readsN_1]` : a comma-separated list of files containing reads in FASTQ format. When running TopHat with paired-end reads, this should be the *_1 ("left") set of files.
* `[reads1_2,...readsN_2]` : A comma-separated list of files containing reads in FASTQ or FASTA format. Only used when running TopHat with paired end reads, and contains the "_2" ("right") set of files. The "_2" files **MUST** appear in the same order as the *_1 files.

Output:

The tophat script produces a number of files in the directory in which it was invoked. Most of these files are internal, intermediate files that are generated for use within the pipeline. The output files you will likely want to look at are:
* `accepted_hits.bam`. A list of read alignments in [SAM](http://samtools.sourceforge.net/) format. SAM is a compact short read alignment format that is increasingly being adopted. The formal specification is [here](http://samtools.github.io/hts-specs/SAMv1.pdf).
* `junctions.bed`. A [UCSC BED](http://genome.ucsc.edu/FAQ/FAQformat.html#format1) track of junctions reported by TopHat. Each junction consists of two connected BED blocks, where each block is as long as the maximal overhang of any read spanning the junction. The score is the number of alignments spanning the junction.
* `insertions.bed` and `deletions.bed`. [UCSC BED](http://genome.ucsc.edu/FAQ/FAQformat.html#format1) tracks of insertions and deletions reported by TopHat. 
    * `Insertions.bed` - chromLeft refers to the last genomic base before the insertion. 
    * `Deletions.bed` - chromLeft refers to the first genomic base of the deletion.

## Running on MGHPCC
### Step 1| Read Alignment with TopHat2
1. Create links to your annotation file (.gtf) and Bowtie2 index (.bt2) included with the iGenome package in your working directory (/home/username/rnaseq_workshop), to simplify following commands.
     ```
     # Note the full-stop at the end of each command and the space before them
     $ ln –s ./Drosophila_melanogaster/Ensembl/BDGP5.25/Annotation/Genes/genes.gtf . 
     $ ln –s ./Drosophila_melanogaster/Ensembl/ BDGP5.25/Sequence/Bowtie2Index/genome.* .  
     ```

    You should see filename `gene.gtf` and 7 `genome.*` filenames: `genome.1.bt2   genome.2.bt2   genome.3.bt2   genome.4.bt2   genome.rev.1.bt2 genome.rev.2.bt2  genome.fa` in your current directory. These are simply _[soft link](http://www.unixtutorial.org/commands/ln/)_ (also referred to as symlink – short for symbolic link) to the Bowtie Index files embedded in the iGenome folder we downloaded.

2. Create a shell script, `tophat2_job.sh`, with all your tophat commands. **This has been provided to you.**
   ~~~{.bash}
   nano tophat2_job.sh
   ~~~
    
   ~~~{.bash}
   #!/bin/bash

   #BSUB -q long
   #BSUB -W 8:00
   #BSUB -R "rusage[mem=16384]"
   #BSUB -J "tophat2_job"
   #BSUB -o tophat2.out
   #BSUB -e tophat2.err

# Load modules 
module load python/2.6.9   # Tophat2 requires Python version 2.6 or higher
module load samtools/1.3   # Required because Tophat outputs and handles alignment in BAM formats 
module load bowtie2/2-2.1.0 
module load tophat/2.1.1

tophat2 -p 2 -G genes.gtf -o C1_R1_thout ./genome data/GSM794483_C1_R1_1.fq data/GSM794483_C1_R1_2.fq
tophat2 -p 2 -G genes.gtf -o C1_R2_thout ./genome data/GSM794484_C1_R2_1.fq data/GSM794484_C1_R2_2.fq
tophat2 -p 2 -G genes.gtf -o C1_R3_thout ./genome data/GSM794485_C1_R3_1.fq data/GSM794485_C1_R3_2.fq
tophat2 -p 2 -G genes.gtf -o C2_R1_thout ./genome data/GSM794486_C2_R1_1.fq data/GSM794486_C2_R1_2.fq
tophat2 -p 2 -G genes.gtf -o C2_R2_thout ./genome data/GSM794487_C2_R2_1.fq data/GSM794487_C2_R2_2.fq
tophat2 -p 2 -G genes.gtf -o C2_R3_thout ./genome data/GSM794488_C2_R3_1.fq data/GSM794488_C2_R3_2.fq
~~~

   Due to the size of the data and length of run time, the program has already been run for you and the outputs are under the `./rnaseq_workshop` directory. **We will NOT be submitting the job to the cluster** as it takes approximately 20 hours to complete each job but we will be looking through already generated results.

3. Submit your tophat2_job.sh
   ```
   $ bsub < tophat2_job.sh
   ```

4. Examine tophat2 results. Take a look at the output files produced by one of the tophat2 run.
   ```
   # current directory should be `/home/username/rnaseq_workshop/`
   cd C1_R1_thout/
   ls 
   ```
You will see all files as listed below:

   `accepted_hits.bam  deletions.bed  insertions.bed  junctions.bed  prep_reads.info align_summary.txt unmapped.bam logs `

* The mapping result is saved in BAM format in `accepted_hits.bam`. 
* Splice junctions are saved in BED format in `junctions.bed`. 
* Deletions and insertions are also in BED format in `deletions.bed` and `insertions.bed`. 

You can take a look at `junctions.bed` using “less” command. 
However, you cannot look at `accepted_hits.bam` because it is in binary format. 

##### Exercises
5. Examine a BAM file
   ```
   $ head accepted_hits.bam
   $ samtools view accepted_hits.bam | head
   ```

6. Find a spliced alignment. 
   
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
 
7. Let's count spliced sequences
   
   How many spliced sequences are there in the C1_R1 alignment file?
   ```
   $ samtools view accepted_hits.sorted.bam | cut -f 6 | grep 'N' | wc -
   ```

8. Samtools flagstat
   ```
   # Lets run samtools flagstat on our tophat bam file:
   $ samtools flagstat accepted_hits.sorted.bam
   ```
   
Reference:
* http://genomebiology.biomedcentral.com/articles/10.1186/gb-2013-14-4-r36
* https://wikis.utexas.edu/display/bioiteam/Mapping+with+Tophat+Exercises

---

| [[Previous Section| The Tuxedo Pipeline]] | [[This Section|Read Alignment with TopHat2]] | [[Next Section|Transcript Assembly with Cufflinks]] | 
|:------------------------------------:|:--------------------------:|:--------------------------------------------:|
| [[The Tuxedo Pipeline]] | [[Read Alignment with TopHat2]] | [[Transcript Assembly with Cufflinks]]|
  