There is no one optimal RNA-seq data analysis pipeline as the "best practices" in analysis techniques vary based on the overall experimental plans and research goals of the researchers. For example, in sequence alignment, the strategy to be adopted depends on the organism being studied. If the reference genome sequence is available for the organism under study, one would perform RNA-seq alignment which involves comparison of each read to the reference genome sequence. However, if no existing reference sequence is available, researchers would perform de novo RNA-seq assembly where reads are merged into larger contiguous sequence (contigs) based on sequence similarity and mapping these contigs onto the transciptome.  The following tutorials mostly assume the availability of reference genome and transcript annotations.

#### [[Stereotypical RNA-seq Analysis Pipeline|http://rnaseq.uoregon.edu/#analysis]]

1.  Demultiplex, filter, and trim sequencing reads.
2. Normalize sequencing reads (if performing de novo assembly)
3. de novo assembly of transcripts (if a reference genome is not available)
4. Map (align) sequencing reads to reference genome or transcriptome
5. Annotate transcripts assembled or to which reads have been mapped
6. Count mapped reads to estimate transcript abundance
7. Perform statistical analysis to identify differential expression (or differential splicing) among samples or treatments
8. Perform multivariate statistical analysis/visualization to assess transcriptome-wide differences among samples

#### Summary workflow diagram

### References: 
* [[wikibooks|https://en.wikibooks.org/wiki/Next_Generation_Sequencing_(NGS)/RNA#Typical_workflow]]
* [[RNA-seqlopedia|http://rnaseq.uoregon.edu/#analysis]]
* [[bioinformatics UCDavis|http://bioinformatics.ucdavis.edu/docs/2014-september-workshop/_downloads/Thursday_MB_RNASeq_Intro.pdf]]
* [[Count-based differential expression analysis of RNA sequencing data using R and Bioconductor|http://www.nature.com/nprot/journal/v8/n9/full/nprot.2013.099.html]]
* Conesa et al. (2016) ["A survey of best practices for RNA-seq data analysis"](https://genomebiology.biomedcentral.com/articles/10.1186/s13059-016-0881-8)]


