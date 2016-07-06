## Read Alignment with TopHat2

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

6. Examine tophat2 results. Take a minute to look at the output files produced by one tophat run.
   ```
   cd ../somewhere
cd C1_R1_thout
ls -l
 
-rw-rw---- 1 daras G-801020 331M May 16 23:35 accepted_hits.bam
-rw------- 1 daras G-801020  563 May 16 23:35 align_summary.txt
-rw------- 1 daras G-801020   52 May 16 23:35 deletions.bed
-rw------- 1 daras G-801020   54 May 16 23:35 insertions.bed
-rw------- 1 daras G-801020 2.9M May 16 23:35 junctions.bed
drwx------ 2 daras G-801020  32K May 16 23:35 logs
-rw------- 1 daras G-801020  184 May 16 23:35 prep_reads.info
-rw------- 1 daras G-801020  442 May 16 23:35 unmapped.bam
```

Reference:
* http://genomebiology.biomedcentral.com/articles/10.1186/gb-2013-14-4-r36