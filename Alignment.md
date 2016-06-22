## Principles of Alignment/ Mapping	

Assuming it is possible to obtain the reference (genome or transcriptome) for the organism of interest, we can either map the short reads to the genome or to the transcriptome.	

![Genome Alignment](https://github.com/Jeanielmj/bioinformatics-workshop/blob/master/Images/GenomeAlignment.PNG)
 * Allows	for	identification	of novel genes/isoforms
 * Must	allow	for	gaps	(really	hard)	

![Transcriptome Alignment](https://github.com/Jeanielmj/bioinformatics-workshop/blob/master/Images/TranscriptomeAlignment.PNG)
 * Fast(er)	
 * No	need	for	spliced	alignments	
 * Can’t	find	novel	genes/isoforms

### Step3: Perform alignment with Tophat2  

>https://ccb.jhu.edu/software/tophat/tutorial.shtml#ref   
>TopHat map reads firstly by running Bowtie, which identifies places where reads map end to end.
Bowtie will identify “islands” in your reference genome where reads piled up. Many of these islands will be exons. 
TopHat will then find splice junctions using the reads that did not get mapped to an island.  
  
By providing the **--transcriptome-index** option, it will use Bowtie2 to align reads to the virtual transcriptome first (generated in Step2). Reads that do not fully map to the transcriptome will then be mapped on the reference genome and merged with the novel mappings and junctions in the final output.  
  
```bash
tophat2 -p 3 --no-coverage-search --transcriptome-index=../gtf_index/gencode.v16.annotation_chr19 -o ../brain ../index_chr19/hg19_chr19 ../fastq_chr19/brain_end1.fastq.gz ../fastq_chr19/brain_end2.fastq.gz   
```  
> Look for parameters explanation with **tophat2 –-help**.   

TopHat will output a **.bam** file in the output directory **brain/**.  