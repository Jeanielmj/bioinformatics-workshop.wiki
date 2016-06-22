![TuxedoProtocol](https://github.com/Jeanielmj/bioinformatics-workshop/blob/master/Images/TuxedoProtocol.jpg)
([Source](http://www.rna-seqblog.com/the-best-rna-seq-analysis-interface-depends-on-your-persective/))


We’ll be using a few different software:
1. Tophat to align spliced reads to a genome
2. Cuffdiff for differential expression of transcripts/genes from tophat alignments
3. htseq-count/___ to generate raw counts tables for…
4. edgeR, which can also handle more complex experimental designs

XXX 5. bwa to align reads to a transcriptome reference

XXX 6. sam2counts.py to extract raw counts from bwa alignment

