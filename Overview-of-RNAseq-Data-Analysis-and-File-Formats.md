There is no one optimal RNA-seq data analysis pipeline as the "best practices" in analysis techniques vary based on the overall experimental plans and research goals of the researchers. For example, in sequence alignment, the strategy to be adopted depends on the organism being studied. If the reference genome sequence is available for the organism under study, one would perform RNA-seq alignment which involves comparison of each read to the reference genome sequence. However, if no existing reference sequence is available, researchers would perform de novo RNA-seq assembly where reads are merged into larger contiguous sequence (contigs) based on sequence similarity and mapping these contigs onto the transciptome.  The following tutorials mostly assume the availability of reference genome and transcript annotations.

 [(Conesa et al.)](https://genomebiology.biomedcentral.com/articles/10.1186/s13059-016-0881-8)

####Attach pipeline diagram here

##File Formats

Four file formats are commonly used in sequencing analysis, namely:
* FASTA format for storing reference genome data,
* FASTQ format for storing raw sequence data,  
* Sequencing Alignment Mapping (SAM/BAM) format for read alignment data,
* Gene Transcript Format (GTF) format for storing transcript/ gene annotation.

Before attempting to perform any RNAseq data analysis, we must first develop an understanding of the file formats.


###FASTA format

Definition from [Wikipedia](http://en.wikipedia.org/wiki/FASTA_format):
> FASTA format is a text-based format for representing either nucleotide sequences or peptide sequences, in which nucleotides or amino acids are represented using single-letter codes. The format also allows for sequence names and comments to precede the sequences. 


A sequence in FASTA format begins with a single-line description, followed by lines of sequence data. The definition line (defline) is distinguished from the sequence data by a greater-than (>) symbol at the beginning. The word following the ">" symbol is the identifier of the sequence, and the rest of the line is the description (optional). Normally, identifiers are simply protein accession, name or Entrez gi's (e.g., Q5I7T1, AG10B_HUMAN, 129295), but a bar-separated NCBI sequence identifier (e.g., gi|129295) will also be accepted. 

An example sequence in FASTA format:
```
>gi|129295|sp|P01013|OVAX_CHICK GENE X PROTEIN (OVALBUMIN-RELATED)
QIKDLLVSSSTDLDTTLVLVNAIYFKGMWKTAFNAEDTREMPFHVTKQESKPVQMMCMNNSFNVATLPAE
KMKILELPFASGDLSMLVLLPDEVSDLERIEKTINFEKLTEWTNPNTMEKRRVKVYLPQMKIEEKYNLTS
VLMALGMTDLFIPSANLTGISSAESLKISQAVHGAFMELSEDGIEMAGSTGVIEDIKHSPESEQFRADHP
FLFLIKHNPTNTIVYFGRYWSP
```

###FASTQ Format 

Definition from [Wikipedia](http://en.wikipedia.org/wiki/FASTQ_format):

> FASTQ format is a text-based format for storing both a biological sequence (usually nucleotide sequence) and its corresponding quality scores. Both the sequence letter and quality score are encoded with a single ASCII character for brevity. 
It was originally developed at the Wellcome Trust Sanger Institute to bundle a FASTA sequence and its quality data, but has recently become the de facto standard for storing the output of high throughput sequencing instruments such as the Illumina Genome Analyzer.

A FASTQ file normally uses four lines per sequence:
- Line 1 begins with a '@' character and is followed by a sequence identifier and an optional description (like a FASTA title line).
- Line 2 is the raw sequence letters.
- Line 3 begins with a '+' character and is optionally followed by the same sequence identifier (and any description) again.
- Line 4 encodes the quality values for the sequence in Line 2, and must contain the same number of symbols as letters in the sequence.

Example of a FASTQ file containing multiple sequences:
```
@EAS54_6_R1_2_1_413_324
CCCTTCTTGTCTTCAGCGTTTCTCC
+
;;3;;;;;;;;;;;;7;;;;;;;88
@EAS54_6_R1_2_1_540_792
TTGGCAGGCCAAGGCCGATGGATCA
+
;;;;;;;;;;;7;;;;;-;;;3;83
@EAS54_6_R1_2_1_443_348
GTTGCTTCTGGCGTGGGTGGGGGGG
+EAS54_6_R1_2_1_443_348
;;;;;;;;;;;9;7;;.7;393333
```

### SAM/BAM format 
The standard data format produced by alignment softwares is the SAM/BAM formats. It is a TAB-delimited text format consisting of a header section, which is optional, and an alignment section. If present, the header must be prior to the alignments. Header lines start with "@", while alignment lines do not. Each alignment line has 11 mandatory fields for essential alignment information such as mapping position, and variable number of optional fields for flexible or aligner specific information. The binary representation of a SAM file is a BAM file, which is a compressed SAM file. SAM files can be analysed and edited with the software SAMtools.

The [SAM format specification](http://samtools.sourceforge.net/SAMv1.pdf) describes this format in great detail.  While there is no need to know this format in great detail, it is important to understand some of the basics of what is contained in the SAM format.

### Example SAM file

SAM and BAM files are usually handled with tools that are specifically designed to deal with the format.  For the following exercises, I have use the [samtools](http://samtools.sourceforge.net/samtools.shtml) package to manipulate and view a BAM file in SAM format.  I have extracted a small section of the header and the aligned reads themselves for you to examine.

#### The SAM header

Each header line begins with character "@" followed by a two-letter record type code. In the header, each line is TAB-delimited and except the "@CO" lines, each data field follows a format "TAG:VALUE" where TAG is a two-letter string that defines the content and the format of VALUE.

The SAM header is incredibly useful because it contains high-level information about what is contained in a SAM/BAM file and may even contain information about how the file was originally created or modified.

- **Exercise**: Use the [SAM format specification](http://samtools.sourceforge.net/SAMv1.pdf) to determine what is meant by the lines in the following SAM header.

```
@HD     VN:1.0  SO:sorted
@SQ     SN:chr1 LN:249250621
@SQ     SN:chr10        LN:135534747
@SQ     SN:chr11        LN:135006516
@SQ     SN:chr12        LN:133851895
...
@SQ     SN:chrY LN:59373566
@PG     ID:TopHat       VN:1.1.4        CL:/home/radon00/cole/bin/tophat -p 4 -a 5 -F 0.0 -r 100 --tmp-dir=/broad/shptmp/nmcabili/rnaseq/human/HBM_hg19/Alignments/adipose_50 -o /seq/rinnlab/Moran/HBM_hg19/Alignments/adipose_50 --no-novel-juncs -j /seq/rinnlab/Moran/HBM_hg19/Junctions/HBM+GencodeV4+RinnNov10.juncs /seq/rinnscratch/cole/bowtie_indexes/hg19/hg19-male /broad/shptmp/nmcabili/rnaseq/human/HBM/50bp/FCB/s_1_1_sequence.txt /broad/shptmp/nmcabili/rnaseq/human/HBM/50bp/FCB/s_1_2_sequence.txt
```

#### SAM Alignment Records

In the SAM format, each alignment line typically represents the linear alignment of a segment. Each line has 11 mandatory fields. These fields always appear in the same order and must be present, but their values can be "0" or "*" (depending on the field) if the corresponding information is unavailable.

Use the following few lines from a SAM file in the exercises that follow.  Note that the SAM lines wrap around, depending on your screen width.

```
HWI-BRUNOP16X_0001:1:66:7344:97026#0    16      chr1    14613   0       75M     *       0       0       GTCTGAGCAGCTTGTCCTGGCTGTGTCCATGTCAGAGCAATGGCCCAAGTCTGGGTCTGGGGGGGAAGGTGTCAT     gegegefghbgghgfgegghfggdgfgggdgfggggggggggggghgggggggggggffgggggggggggggggg     NM:i:1  NH:i:5

HWI-BRUNOP16X_0001:1:4:9718:13473#0     73      chr1    14615   0       50M     *       0       0       CTGAGCAGCTTGTCCTGGCTGTGTCCATGTCAGAGCAACGGCCCAAGTCT      gggbggggfggggggfegdggdggdffaffadgdgggfggggcgd^Y[Q]      NM:i:0  NH:i:5

HWI-BRUNOP16X_0001:1:1:1726:175569#0    163     chr1    18350   1       17M6371N33M     =       24747   0       GTCCGGCTCTGCTCTACCTGCTGAAGATGTCTCCAGAGACCTTCTGCAGG      gggggggggggggggggggggggggggggggggggggggggggghggggg      NM:i:1  XS:A:-  NH:i:3

HWI-BRUNOP16X_0001:1:61:19757:138797#0  153     chr1    18357   0       10M6371N40M     *       0       0       TCTACTCTACCTGCTGAAGATGTCTCCAGAGACCTTCTGCAGGTACTGCA      efecfSTTNTbccc`_c[b^gecggfdefe]`_cbee_eegggegggggg      NM:i:1  XS:A:-  NH:i:5
```

- **Exercise**: How many SAM records are present in the listing above?  What are the read lengths of the reads represented and how could you tell?

- **Exercise**: Use the [SAM format specification](http://samtools.sourceforge.net/SAMv1.pdf) to identify the mandatory fields and their values for each SAM record above.

- **Exercise**: Using the [SAM format specification](http://samtools.sourceforge.net/SAMv1.pdf), determine the meaning of the *CIGAR* string (column 6 in each SAM record) for each SAM record.  In particular, what does the "N" operator in the *CIGAR* string mean?

- **Exercise**: Using the ["Explain Flags" tool](http://broadinstitute.github.io/picard/explain-flags.html), determine what the *flag* column in each SAM record means.  The *flag* is in Column 2 of each SAM record, so cut-and-paste this value into the "Explain Flags" tool.

- **Exercise**: Using the [SAM format specification](http://samtools.sourceforge.net/SAMv1.pdf) again, determine the meaning of the optional tags, *NM*, *NH*, and *XS*.  For the last one, you may need to do a google search, as the *XS* tag is not defined explicitly by the SAM format.


###GTF format
GTF stands for [Gene Transfer Format](http://mblab.wustl.edu/GTF22.html). This format is used by many software packages for describing the structure of transcripts (introns, exons, start sites, UTRs, etc.) and how transcripts are related to the genes they encode.  GTF is a tab-delimited text format and the fields are:

```
<seqname> <source> <feature> <start> <end> <score> <strand> <frame> [attributes] [comments]
```

The first eight columns represent locations along the genome, information about how those regions were defined, and what they represent.  The [attributes] column contains information about the relationships between genes and their transcripts.  A small subset of a GTF file looks like:


```
20	protein_coding	exon	9873504	9874841	.	+	.	gene_id "ENSBTAG00000020601"; transcript_id "ENSBTAT00000027448"; gene_name "ZNF366";
20	protein_coding	CDS	9873504	9874841	.	+	0	gene_id "ENSBTAG00000020601"; transcript_id "ENSBTAT00000027448"; gene_name "ZNF366";
20	protein_coding	exon	9877488	9877679	.	+	.	gene_id "ENSBTAG00000020601"; transcript_id "ENSBTAT00000027448"; gene_name "ZNF366";
20	protein_coding	CDS	9877488	9877679	.	+	0	gene_id "ENSBTAG00000020601"; transcript_id "ENSBTAT00000027448"; gene_name "ZNF366";
20	protein_coding	exon	9888412	9888586	.	+	.	gene_id "ENSBTAG00000020601"; transcript_id "ENSBTAT00000027448"; gene_name "ZNF366";
20	protein_coding	CDS	9888412	9888586	.	+	0	gene_id "ENSBTAG00000020601"; transcript_id "ENSBTAT00000027448"; gene_name "ZNF366";
20	protein_coding	exon	9891475	9891998	.	+	.	gene_id "ENSBTAG00000020601"; transcript_id "ENSBTAT00000027448"; gene_name "ZNF366";
20	protein_coding	CDS	9891475	9891995	.	+	2	gene_id "ENSBTAG00000020601"; transcript_id "ENSBTAT00000027448"; gene_name "ZNF366";
```

In RNA-seq analysis, GTF files arise in two different contexts:

- The first is in describing the *known* transcriptome; alignment algorithms can take advantage of this information to achieve better alignments.
- The second is in describing the output of an algorithm meant to discover *new* transcripts.  When the algorithm has run, the output will often be a GTF file describing the results of the analysis.

