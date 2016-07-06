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

### Running on MGHPCC
```
cd to cufflinks_job.sh
```

Examine cufflinks results
```
bla bla bla
```


### Step 3| Create a file called assemblies.txt that lists the assembly file for each sample. The file should contain the following lines: 
```
./C1_R1_clout/transcripts.gtf 
./C2_R2_clout/transcripts.gtf 
./C1_R2_clout/transcripts.gtf 
./C2_R1_clout/transcripts.gtf 
./C1_R3_clout/transcripts.gtf 
./C2_R3_clout/transcripts.gtf
```

#### Step 4| Run Cuffmerge on all your assemblies to create a single merged transcriptome annotation: 
```
cuffmerge -g genes.gtf -s genome.fa -p 8 assemblies.txt
```





