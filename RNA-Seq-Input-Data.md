### Reference genome
The nucleotide sequence of the chromosomes of a species. Genes are the functional units of a reference genome and gene annotations describe the structure of transcripts expressed from those gene loci.

#### How to obtain
 * [[MGHPCC shared server|http://wiki.umassrc.org/wiki/index.php/Reference_Genomes]] - Reference Genomes are maintained by the Bioinformatics core at UMASS Medical School. They are located under:

        /share/data/umw_biocore/genome_data/

 * Download from [UCSC Browser](http://hgdownload.cse.ucsc.edu/downloads.html)
 * 


### Gene/transcript annotations
Descriptions of gene/transcript models for a genome. A transcript model consists of the _coordinates_ of the exons of a transcript on a reference genome. Additional information such as the strand the transcript is generated from, gene name, coding portion of the transcript, alternate transcript start sites, and other information may be provided.

#### How to obtain gene annotation files formatted for TopHat/Cufflinks/Cuffdiff
There are many possible sources of .gtf gene/transcript annotation files. 
* Illumina igenomes-- Formatted specifically for use with TopHat Cuffinks. Based on UCSC, Refseq/NCBI, or Ensembl annotations. Available for many species. Bowtie indexed reference genome files are pre-computed for your convenience. Download here: http://cole-trapnell-lab.github.io/cufflinks//igenome_table/index.html 
* Ensembl ftp site: Based on Ensembl annotations only. Available for many species. http://useast.ensembl.org/info/data/ftp/index.html
* [UCSC Browser](http://genome.ucsc.edu/)

For more details, go to https://github.com/griffithlab/rnaseq_tutorial/wiki/Annotation#the-purpose-of-gene-annotations-gtf-file


### RNA-seq raw data

#### How to obtain:
The [Sequence Read Archive (SRA)](http://www.ncbi.nlm.nih.gov/sra) is an international public archival resource for next-generation sequence data established under the guidance of the International Nucleotide Sequence Database Collaboration (INSDC). The mission of INSDC is to preserve public-domain sequencing data and to provide free, unrestricted and permanent access to the data. 

Sequence Read Archive (SRA) files are a common format used by the NCBI, EBI, and others for storing reads and read alignments.  While the format provides good compression and data accessibility, some work is often needed to transform SRA-formatted files into a form suitable for visualization and other analytical processing needs.

#### Tools：
One of the most commonly used tools for SRA processing and conversion is SRAToolkit, which is available to users on MGHPCC.  
