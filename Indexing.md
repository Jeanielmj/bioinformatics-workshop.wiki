## Indexing using Bowtie2

What is Bowtie 2?

Bowtie 2 is an ultrafast and memory-efficient tool for aligning sequencing reads to long reference sequences. It is particularly good at aligning reads of about 50 up to 100s or 1,000s of characters to relatively long (e.g. mammalian) genomes. Bowtie 2 indexes the genome with an FM Index (based on the Burrows-Wheeler Transform or BWT) to keep its memory footprint small: for the human genome, its memory footprint is typically around 3.2 gigabytes of RAM. Bowtie 2 supports gapped, local, and paired-end alignment modes. Bowtie 2 outputs alignments in SAM format, enabling interoperation with a large number of other tools (e.g. SAMtools, GATK) that use SAM. 

Bowtie 2 is often the first step in pipelines for comparative genomics, including for variation calling, ChIP-seq, RNA-seq, BS-seq. Bowtie 2 and Bowtie (also called "Bowtie 1" here) are also tightly integrated into some tools, including TopHat: a fast splice junction mapper for RNA-seq reads, Cufflinks: a tool for transcriptome assembly and isoform quantitiation from RNA-seq reads, Crossbow: a cloud-enabled software tool for analyzing reseuqncing data, and Myrna: a cloud-enabled software tool for aligning RNA-seq reads and measuring differential gene expression.

[Bowtie Manual Page](http://bowtie-bio.sourceforge.net/manual.shtml)

### Step1: Creating Bowtie2 genome index 
 
In this first step, bowtie2 will build an index from a set of DNA sequences in fasta format (the hg19 assembly).  
Bowtie2 is a fast and efficient short read aligner because it uses an econominal data structure (FM index) to store the reference genome sequence, which can be searched rapidly. 

Tophat2 requires the reference **.fa** file in the same directory of Bowtie2 indexes.  
Move **hg19_chr19.fa** to **index_chr19/**.  

```bash
mv ../hg19_chr19.fa ../index_chr19/.
bowtie2-build ../index_chr19/hg19_chr19.fa ../index_chr19/hg19_chr19  
# Bowtie2 will create six files, which constitute the index:  
# hg19_chr19.1.bt2  
# hg19_chr19.2.bt2  
# hg19_chr19.3.bt2  
# hg19_chr19.4.bt2  
# hg19_chr19.rev.1.bt2  
# hg19_chr19.rev.2.bt2  
```   

### Step2: Creating Bowtie2 transcriptome index   
 
In this step, we provide Tophat2 a reference file of known transcripts or junctions (**.gtf**, general transfer format).  
In order to align the reads to known transcripts, Bowtie2 creates an index (also with multiple files) to transcriptome sequences.  
In case multiple Tophat2 runs are planned with the same transcriptome, the first run must include **–G/--GTF** together with **–transcriptome-index** option to create transcriptome index files.  
**–G** is not necessary for subsequent runs.  
  
```bash
tophat2 -G ../gencode.v16.annotation_chr19.gtf --transcriptome-index=../gtf_index/gencode.v16.annotation_chr19 ../index_chr19/hg19_chr19