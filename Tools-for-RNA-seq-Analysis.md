### We’ll be using a few different software: (To be filled in)
#### Pre-processing:
1. FastQC, for raw sequence data QC and post-alignment QC
2. Flexbar, for read trimming

#### Analysis: 
1. Tophat, to align spliced reads to a genome
2. Cufflinks, 
3. Cuffmerge, 
2. Cuffdiff, for differential expression of transcripts/genes from tophat alignments
3. htseq-count/___ to generate raw counts tables for…
4. edgeR, which can also handle more complex experimental designs

XXX 5. bwa to align reads to a transcriptome reference

XXX 6. sam2counts.py to extract raw counts from bwa alignment

