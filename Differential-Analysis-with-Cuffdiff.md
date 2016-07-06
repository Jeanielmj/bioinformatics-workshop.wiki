### Cuffdiff

Cuffdiff identifies differentially expressed transcripts.

Basic cudddiff command:
`cuffdiff <transcripts.combined.gtf> <sample1_replicate1.sam[GSAF:,...,sample1_replicateM]> <sample2_replicate1.sam[GSAF:,...,sample2_replicateM.sam]>... [sampleN.sam_replicate1.sam[GSAF:,...,sample2_replicateM.sam]] &>cuffdiff.log &`

Input:
* transcripts.combined.gtf : Combined gtf for all samples output by cuffcompare

sam files :  Alignment files for each replicate of sample1 (seperated by commas) followed by Alignment files for each replicate of sample2 (seperated by commas)

Identify differentially expressed genes and transcripts  
5| Run Cuffdiff by using the merged transcriptome assembly along with the BAM files from TopHat for each replicate:
```
$ cuffdiff -o diff_out -b genome.fa -p 8 –L C1,C2 -u merged_asm/merged.gtf \
./C1_R1_thout/accepted_hits.bam,./C1_R2_thout/accepted_hits.bam,./C1_R3_thout/ accepted_hits.bam \
./C2_R1_thout/accepted_hits.bam,./C2_R3_thout/accepted_hits.bam,./C2_R2_thout/ accepted_hits.bam
```