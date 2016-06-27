## Read Alignmnet with TopHat
Alignment of sequencing reads to a reference genome is a core step
in the analysis workflows for many high-throughput sequencing
assays, including RNA-seq.

One of the most popular and to
date most efficient read aligner is [Bowtie](http://bowtie-bio.sourceforge.net/
index.shtml), which uses an extremely economical data structure
called the FM index to store the reference genome sequence and
allows it to be searched rapidly. Bowtie uses the FM index to align
reads at a rate of tens of millions per CPU hour. However, Bowtie
is not suitable for all sequence alignment tasks. It does not allow
alignments between a read and the genome to contain large gaps;
hence, it cannot align reads that span introns. TopHat was created
to address this limitation.

TopHat uses Bowtie as an alignment ‘engine’ and breaks up reads
that Bowtie cannot align on its own into smaller pieces called segments.
Often, these pieces, when processed independently, will
align to the genome. When several of a read’s segments align to
the genome far apart (e.g., between 100 bp and several hundred
kilobases) from one another, TopHat infers that the read spans a
splice junction and estimates where that junction’s splice sites are.
By processing each ‘initially unmappable’ read, TopHat can build
up an index of splice sites in the transcriptome on the fly without
a priori gene or splice site annotations. This capability is crucial,
because, as numerous RNA-seq studies have now shown, our catalogs
of alternative splicing events remain woefully incomplete. Even
in the transcriptomes of often-studied model organisms, new splicing
events are discovered with each additional RNA-seq study.

Map the reads for each sample to the reference genome:
```
$ tophat -p 8 -G genes.gtf -o C1_R1_thout genome C1_R1_1.fq C1_R1_2.fq 
$ tophat -p 8 -G genes.gtf -o C1_R2_thout genome C1_R2_1.fq C1_R2_2.fq 
$ tophat -p 8 -G genes.gtf -o C1_R3_thout genome C1_R3_1.fq C1_R3_2.fq 
$ tophat -p 8 -G genes.gtf -o C2_R1_thout genome C2_R1_1.fq C2_R1_2.fq 
$ tophat -p 8 -G genes.gtf -o C2_R2_thout genome C2_R2_1.fq C2_R2_2.fq
$ tophat -p 8 -G genes.gtf -o C2_R3_thout genome C2_R3_1.fq C2_R3_2.fq
```