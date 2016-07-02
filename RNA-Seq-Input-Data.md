#### 1. RNA-seq raw data (Fastq)

NCBI’s Short Read Archive (SRA) is a good source of datasets. Data can be download from: http://www.ncbi.nlm.nih.gov/sra

The SRA is an international public archival resource for next-generation sequence data established under the guidance of the International Nucleotide Sequence Database Collaboration (INSDC). The mission of INSDC is to preserve public-domain sequencing data and to provide free, unrestricted and permanent access to the data. 

Sequence Read Archive (SRA) files are a common format used by the NCBI, EBI, and others for storing reads and read alignments.  While the format provides good compression and data accessibility, some work is often needed to transform SRA-formatted files into a form suitable for visualization and other analytical processing needs.

One of the most commonly used tools for SRA processing and conversion is [SRAToolkit](http://www.ncbi.nlm.nih.gov/Traces/sra/?view=software), which is available to users on MGHPCC.  

#### 2. Reference genome (Fasta)
The nucleotide sequence of the chromosomes of a species. We need a genome against which to align our reads (fasta file).

 * Reference Genomes are maintained by the Bioinformatics core at UMASS Medical School -- [[MGHPCC wikipage on reference genome|http://wiki.umassrc.org/wiki/index.php/Reference_Genomes]]. They are located on the shared server under:

        /share/data/umw_biocore/genome_data/

 * Download from [UCSC Browser](http://hgdownload.cse.ucsc.edu/downloads.html) 
   This page contains links to sequence and annotation data downloads for the genome assemblies featured in the UCSC Genome Browser. For details on how to download 

 * Ensembl: http://ensembl.org/info/data/ftp/index.html

#### 3. Gene/transcript annotations (gtf)
Descriptions of gene/transcript models for a genome. A transcript model consists of the _coordinates_ of the exons of a transcript on a reference genome. Additional information such as the strand the transcript is generated from, gene name, coding portion of the transcript, alternate transcript start sites, and other information may be provided.

* [illumina iGenomes](http://support.illumina.com/sequencing/sequencing_software/igenome.html)
 
  The iGenomes are a collection of *reference sequences and annotation files* for commonly analyzed organisms. The files have been downloaded from Ensembl, NCBI, or UCSC, and chromosome names have been changed to be simple and consistent with their download source. Each iGenome is available as a compressed file that contains sequences and annotation files for a single genomic build of an organism.

For more details on obtaining gene/transcript annotation files, go to https://github.com/griffithlab/rnaseq_tutorial/wiki/Annotation.

#### 4. Bowtie Index 
[Bowtie2](http://bowtie-bio.sourceforge.net/bowtie2/manual.shtml) tries to match the millions of short reads specified against a pre-built index, constructed from some reference (usually the genome) and output a set of alignments in SAM format. Therefore, the first thing that is needed is to generate genome/transcriptome index file.

Bowtie can construct an index from some reference in order to be able to quickly
search the genome. This index is created by using a mathematical operation called the
”Burrows Wheller Transformation”. To instruct bowtie
to build an index from a fasta file, one can use the bowtie-build command, telling it which
fasta files to use to make the index. 

```
$ bowtie-build ./path/to/input_fasta_file  path/to/output_index_filename
```

Since this command can take several hours to complete, we will download pre-built Bowtie 2 indexes from Illumina's iGenomes collection.


>## VERY Important Notes
* On chromosome naming conventions:
In order for your TopHat/Cufflinks analysis to work, the chromosome names in you .gtf file must match those in your reference genome (i.e. your reference genome fasta file). If you get a Cufflinks result where all transcripts have an expression value of 0, you may have overlooked this. *Unfortunately, Ensembl, NCBI, and UCSC can not agree on how to name the chromosomes in many species, so this problem may come up often. You can avoid this by getting a complete reference genome and gene annotation package from the Illumina iGenomes project mentioned above.*
* On reference genome builds:
Your annotations must correspond to the same reference genome build as your reference genome fasta file. e.g. both correspond to UCSC human build 'hg18', NCBI human build '37', etc.. Even if both your reference genome and annotations are from UCSC or Ensembl they could still correspond to different versions of that genome. This would cause problems in any RNA-seq pipeline.

#### Reference:
* Malachi Griffith*, Jason R. Walker, Nicholas C. Spies, Benjamin J. Ainscough, Obi L. Griffith*. 2015. Informatics for RNA-seq: A web resource for analysis on the cloud. 11(8):e1004393.
* http://bioinf.wehi.edu.au/bioinfosummer2010/materials/RNAseq_Mapping_Tutorial.pdf
