## Read Alignment

To find junctions with TopHat, you'll first need to install a Bowtie index for the organism in your RNA-Seq experiment. The Bowtie site provides pre-built indices for human, mouse, fruit fly, and others. If there's no index for your organism, it's easy to build one yourself. If you have Bowtie 2 installed and want to use it with Tophat v2.0 or later, you must create Bowtie 2 indexes for your data (using bowtie2-build). 

### Preparing your reference and Bowtie index



#### Software/ Tool
TopHat2 is a fast splice junction mapper for RNA-Seq reads.
Use Tophat2 to aligns RNA-Seq reads to mammalian-sized genomes using the ultra high-throughput short read aligner [Bowtie2
](http://bowtie-bio.sourceforge.net/index.shtml), and then analyzes the mapping results to identify splice junctions between exons. 

* [Tophat Manual](https://ccb.jhu.edu/software/tophat/manual.shtml) 
* [Tophat Tutorial](https://ccb.jhu.edu/software/tophat/tutorial.shtml) 

TopHat2 usage:

`tophat2 [options]* <genome_index_base> <reads1_1[,...,readsN_1]> [reads1_2,...readsN_2]`

> When running TopHat with _paired reads_ it is _critical_ that the *_1 files and the *_2 files appear in separate comma-delimited lists, and that the order of the files in the two lists is the same. 

Map the reads for each sample to the reference genome:
```
$ tophat -p 8 -G genes.gtf -o C1_R1_thout genome C1_R1_1.fq C1_R1_2.fq 
$ tophat -p 8 -G genes.gtf -o C1_R2_thout genome C1_R2_1.fq C1_R2_2.fq 
$ tophat -p 8 -G genes.gtf -o C1_R3_thout genome C1_R3_1.fq C1_R3_2.fq 
$ tophat -p 8 -G genes.gtf -o C2_R1_thout genome C2_R1_1.fq C2_R1_2.fq 
$ tophat -p 8 -G genes.gtf -o C2_R2_thout genome C2_R2_1.fq C2_R2_2.fq
$ tophat -p 8 -G genes.gtf -o C2_R3_thout genome C2_R3_1.fq C2_R3_2.fq
```