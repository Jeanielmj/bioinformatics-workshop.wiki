> Progress 
* populate this page accordingly https://wikis.utexas.edu/display/bioiteam/Differential+expression+with+splice+variant+analysis+aug2012#Differentialexpressionwithsplicevariantanalysisaug2012-Step2:Runcufflinks 
* more on exercises https://wikis.utexas.edu/display/bioiteam/Tuxedo+Suite+For+Splice+Variant+Analysis+and+Identifying+Novel+Transcripts+II
* examining output file https://wikis.utexas.edu/display/bioiteam/Introduction+to+RNA+Seq+Short+Course+Commands

### Cufflinks
Basic cufflinks command:

`cufflinks accepted_hits.bam -G <gtffile> -o <outputdirectory> &>cufflinks.log &`

Input:
* accepted_hits.bam : bam file produced by tophat
* gtffile : gtf file with transcript information 
* outputdirectory: Directory to place output files in

Output:
* transcript.gtf file

## Running on MGHPCC
Step 1. Read alignment with tophat2 which we did in previous section. 

### Step 2. Transcript Assembly with cufflinks

To assemble transcripts for each sample, first create a script, `cufflinks_job.sh` in the current directory where we have the Tophat2 outputs.

```
#!/bin/bash

#BSUB -q short
#BSUB -W 1:00
#BSUB -n 8
#BSUB -R "rusage[mem=2048]"
#BSUB -J "cufflinks_job"
#BSUB -o cufflinks.out
#BSUB -e cufflinks.err

module load cufflinks

cufflinks -p 8 -o C1_R1_clout C1_R1_thout/accepted_hits.bam
cufflinks -p 8 -o C1_R2_clout C1_R2_thout/accepted_hits.bam
cufflinks -p 8 -o C1_R3_clout C1_R3_thout/accepted_hits.bam
cufflinks -p 8 -o C2_R1_clout C2_R1_thout/accepted_hits.bam
cufflinks -p 8 -o C2_R2_clout C2_R2_thout/accepted_hits.bam
cufflinks -p 8 -o C2_R3_clout C2_R3_thout/accepted_hits.bam
```

Submit the job: `bsub < cufflinks_job.sh`

When the job is done, go to one of the output directory, say `C1_R1_clout`
````
cd ./C1_R1_clout
ls 
# You should see all the files as listed below:
genes.fpkm_tracking  isoforms.fpkm_tracking  transcripts.gtf
```

### Step 3. Merging assemblies using cuffmerge 
Create a file listing the paths of all per-sample transcripts.gtf files, then pass that to cuffmerge:

`nano assemblies.txt`

Write in the file the following lines and save it.
```
./C1_R1_clout/transcripts.gtf 
./C2_R2_clout/transcripts.gtf 
./C1_R2_clout/transcripts.gtf 
./C2_R1_clout/transcripts.gtf 
./C1_R3_clout/transcripts.gtf 
./C2_R3_clout/transcripts.gtf
```

Then, run Cuffmerge on all your assemblies to create a single merged transcriptome annotation: 
```
cuffmerge -g genes.gtf -s genome.fa -p 8 assemblies.txt
```

Take a look at the output files produced by cuffmerge in `./merged_sam`
```
ls ./merged_sam
# You should see all the files as listed below:
genes.fpkm_tracking
isoforms.fpkm_tracking
logs 
merged.gtf
skipped.gtf
tmp
transcripts.gtf
```

The most important file is merged.gif, which contains the consensus transcriptome annotations cuffmerge has calculated.

Next up, we will identify differentially expressed genes and isoforms using cuffdiff.






