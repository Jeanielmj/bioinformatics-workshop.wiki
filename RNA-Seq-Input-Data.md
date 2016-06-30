### Where and How to obtain:
#### 1. Reference genome
The nucleotide sequence of the chromosomes of a species. We need a genome against which to align our reads (fasta file).

 * Reference Genomes are maintained by the Bioinformatics core at UMASS Medical School -- [[MGHPCC wikipage on reference genome|http://wiki.umassrc.org/wiki/index.php/Reference_Genomes]]. They are located on the shared server under:

        /share/data/umw_biocore/genome_data/

 * Download from [UCSC Browser](http://hgdownload.cse.ucsc.edu/downloads.html)

 * Ensembl: http://ensembl.org/info/data/ftp/index.html

  ![ensembl screenshot](link)

#### 2. Gene/transcript annotations 
Descriptions of gene/transcript models for a genome. A transcript model consists of the _coordinates_ of the exons of a transcript on a reference genome. Additional information such as the strand the transcript is generated from, gene name, coding portion of the transcript, alternate transcript start sites, and other information may be provided.

* [illumina iGenomes](http://support.illumina.com/sequencing/sequencing_software/igenome.html)
 
  The iGenomes are a collection of *reference sequences and annotation files* for commonly analyzed organisms. The files have been downloaded from Ensembl, NCBI, or UCSC, and chromosome names have been changed to be simple and consistent with their download source. Each iGenome is available as a compressed file that contains sequences and annotation files for a single genomic build of an organism.

For more details on obtaining gene/transcript annotation files, go to https://github.com/griffithlab/rnaseq_tutorial/wiki/Annotation.

#### 3. RNA-seq raw data
The [Sequence Read Archive (SRA)](http://www.ncbi.nlm.nih.gov/sra) is an international public archival resource for next-generation sequence data established under the guidance of the International Nucleotide Sequence Database Collaboration (INSDC). The mission of INSDC is to preserve public-domain sequencing data and to provide free, unrestricted and permanent access to the data. 

Sequence Read Archive (SRA) files are a common format used by the NCBI, EBI, and others for storing reads and read alignments.  While the format provides good compression and data accessibility, some work is often needed to transform SRA-formatted files into a form suitable for visualization and other analytical processing needs.

One of the most commonly used tools for SRA processing and conversion is [SRAToolkit](http://www.ncbi.nlm.nih.gov/Traces/sra/?view=software), which is available to users on MGHPCC.  

#### 4. Bowtie2 Index
Reference index files for Bowtie2


Bowtie indexed reference genome files are pre-computed for your convenience. Download here: http://cole-trapnell-lab.github.io/cufflinks//igenome_table/index.html 