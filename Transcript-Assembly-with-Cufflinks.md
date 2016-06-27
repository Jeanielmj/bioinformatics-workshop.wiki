## Transcript Assembly with Cufflinks
Accurately quantifying the expression level of a gene from RNAseq
reads requires accurately identifying which isoform of a given
gene produced each read. This, of course, depends on knowing all
of the splice variants (isoforms) of that gene. Attempting to quantify
gene and transcript expression by using an incomplete or incorrect
transcriptome annotation leads to inaccurate expression values.
Cufflinks assembles individual transcripts from RNA-seq reads that
have been aligned to the genome. Because a sample may contain
reads from multiple splice variants for a given gene, Cufflinks must
be able to infer the splicing structure of each gene. However, genes
sometimes have multiple alternative splicing events, and there may
be many possible
reconstructions of the gene model that explain
the sequencing data. In fact, it is often not obvious how many splice
variants
of the gene may be present. Thus, Cufflinks reports a parsimonious
transcriptome assembly of the data. The algorithm reports
as few full-length transcript fragments or ‘transfrags’ as are needed to
‘explain’ all the splicing event outcomes in the input data.

After the assembly phase, Cufflinks quantifies the expression level
of each transfrag in the sample. This calculation is made using a
rigorous statistical model of RNA-seq and is used to filter out background
or artifactual transfrags. Given a
sample, Cufflinks can also quantify transcript abundances by using
a reference annotation rather than assembling the reads. However,
for multiple samples, we recommend that the user quantify genes
and transcripts using Cuffdiff, as described below.

When you are working with several RNA-seq samples, it becomes
necessary to pool the data and assemble it into a comprehensive set
of transcripts before proceeding to differential analysis. A natural
approach to this problem would be to simply pool aligned reads
from all samples and run Cufflinks once on this combined set of
alignments. However, we do not usually recommend this tactic for
two reasons. First, because assembly becomes more computationally
expensive as read depth increases, assembling the pooled alignments
may not be feasible with the machines available in your laboratory.
Second, with a pooled set of reads, Cufflinks will be faced with
a more complex mixture of splice isoforms for many genes than
would be seen when assembling the samples individually, and this
increases the probability that it will assemble the transcripts incorrectly
(associating the wrong outcomes of different splicing events in
some transcripts). A better strategy is to assemble the samples individually
and then merge the resulting assemblies together. There is a
recently developed utility program, Cuffmerge, which handles this
task using many of the same concepts and algorithms as Cufflinks
does when assembling transcripts from individual reads.

Cuffmerge is essentially a ‘meta-assembler’—it treats the assembled
transfrags the way Cufflinks treats reads, merging them together
parsimoniously. Furthermore, when a reference genome annotation
is available, Cuffmerge can integrate reference transcripts into
the merged assembly. It performs a reference annotation-based
transcript (RABT) assembly to merge reference transcripts with
sample transfrags and produces a single annotation file for use in
downstream differential analysis. 

Once each sample has been assembled and all samples have been
merged, the final assembly can be screened for genes and transcripts
that are differentially expressed or regulated between samples.

#### Step 2| Assemble transcripts for each sample:
```
$ cufflinks -p 8 -o C1_R1_clout C1_R1_thout/accepted_hits.bam 
$ cufflinks -p 8 -o C1_R2_clout C1_R2_thout/accepted_hits.bam 
$ cufflinks -p 8 -o C1_R3_clout C1_R3_thout/accepted_hits.bam 
$ cufflinks -p 8 -o C2_R1_clout C2_R1_thout/accepted_hits.bam 
$ cufflinks -p 8 -o C2_R2_clout C2_R2_thout/accepted_hits.bam
$ cufflinks -p 8 -o C2_R3_clout C2_R3_thout/accepted_hits.bam 
```

#### Step 3| Create a file called assemblies.txt that lists the assembly file for each sample. The file should contain the following lines: 
```
./C1_R1_clout/transcripts.gtf 
./C2_R2_clout/transcripts.gtf 
./C1_R2_clout/transcripts.gtf 
./C2_R1_clout/transcripts.gtf 
./C1_R3_clout/transcripts.gtf 
./C2_R3_clout/transcripts.gtf
```

#### Step 4| Run Cuffmerge on all your assemblies to create a single merged transcriptome annotation: 
```
cuffmerge -g genes.gtf -s genome.fa -p 8 assemblies.txt
```





