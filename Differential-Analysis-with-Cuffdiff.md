## Differential analysis with Cuffdiff


Identify differentially expressed genes and transcripts ● TIMING ~6 h 5| Run Cuffdiff by using the merged transcriptome assembly along with the BAM files from TopHat for each replicate:
$ cuffdiff -o diff_out -b genome.fa -p 8 –L C1,C2 -u merged_asm/merged.gtf \
./C1_R1_thout/accepted_hits.bam,./C1_R2_thout/accepted_hits.bam,./C1_R3_thout/ accepted_hits.bam \
./C2_R1_thout/accepted_hits.bam,./C2_R3_thout/accepted_hits.bam,./C2_R2_thout/ accepted_hits.bam