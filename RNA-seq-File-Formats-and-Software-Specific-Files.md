> Progress
* Add in Bowtie Index

##File Formats
Before attempting to perform any RNA-seq data analysis, we must first develop an understanding of the input file formats used in most RNA-seq analysis workflows and several file formats specific to the analysis tools used in this workshop. 

Input file formats commonly used in sequencing analysis:
* [[FASTQ|RNA-seq-File-Formats-and-Software-Specific-Files#fastq]]
* [[FASTA|RNA-seq-File-Formats-and-Software-Specific-Files#fasta]]
* [[GTF|RNA-seq-File-Formats-and-Software-Specific-Files#gtf]]
* Bowtie Index 

File types specific to analysis tools:
* [[SAM/BAM|RNA-seq-File-Formats-and-Software-Specific-Files#sambam]] 
* [[BED|RNA-seq-File-Formats-and-Software-Specific-Files#bed]] 
* [[junctions.bed|RNA-seq-File-Formats-and-Software-Specific-Files#junctionsbed]] 
* [[Cufflinks output files|RNA-seq-File-Formats-and-Software-Specific-Files#cufflinks-output-files]]

---

### FASTQ
[[FASTQ|http://maq.sourceforge.net/fastq.shtml]]  format is a next generation sequencing specific format for storing
read sequence data. It includes a read quality score along with FASTA-like
sequence information. This format is used to describe each RNA-seq read
individually and is an accepted input to most sequence aligners. 

A FASTQ file normally uses four lines per sequence:
- Line 1 begins with a '@' character and is followed by a sequence identifier and an optional description (like a FASTA title line).
- Line 2 is the raw sequence letters.
- Line 3 begins with a '+' character and is optionally followed by the same sequence identifier (and any description) again.
- Line 4 encodes the quality values encoded in ASCII space for the sequence in Line 2

As such the 2nd and 4th line must have the same length.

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
**On quality encodings**: The quality scores are “Q scores”, which differ depending on the sequencer
and even the version number of the base calling software, but typically are something like
Q = −10log10(p), where p is the probability that the corresponding base call is incorrect.
In order to keep the size of the fastq files down, this Q score is rounded to the nearest
integer and then converted to the ascii character corresponding to that integer. It is this
string of ascii characters that appears on the fourth line for each read in a fastq file

For example, if the probability of an error p equals 0.01, then the corresponding quality score will be -10log10(0.01)=20; if p = 0.001, then Q=-10log10(0.001)=30. But, as we can see in the fourth line of the example, the FASTQ file does not contain any double-digit numbers and instead has only some odd characters. These are special ASCII characters that are used to encode quality values with a single symbol, rather than a double or triple digit. Such single character encoding is necessary because we want to have one-to-one correspondence between each nucleotide on line 2 and each score on line 4. This is only achievable with the use of a single character on both lines.

The first 32 items in the ASCII table are non-printing characters. Therefore, to assign a printing symbol to a quality value, we should start from the 33rd item. It means that the quality value of 1 will correspond to the symbol “!”, a quality value of 10 to “*”, and so on. This type of quality encoding is called Phred33 and is the most common way of storing sequence quality information. For example, Phred33 is used in the output files of Illumina sequencing platforms.

---

###FASTA
A sequence in [[FASTA|http://www.ncbi.nlm.nih.gov/BLAST/blastcgihelp.shtml]] format begins with a single-line description, followed by lines of sequence data. The description line (defline) is distinguished from the sequence data by a greater-than (">") symbol at the beginning. It is recommended that all lines of text be shorter than 80 characters in length. An example sequence in FASTA format is:

		>gi|129295|sp|P01013|OVAX_CHICK GENE X PROTEIN (OVALBUMIN-RELATED)
		QIKDLLVSSSTDLDTTLVLVNAIYFKGMWKTAFNAEDTREMPFHVTKQESKPVQMMCMNNSFNVATLPAE
		KMKILELPFASGDLSMLVLLPDEVSDLERIEKTINFEKLTEWTNPNTMEKRRVKVYLPQMKIEEKYNLTS
		VLMALGMTDLFIPSANLTGISSAESLKISQAVHGAFMELSEDGIEMAGSTGVIEDIKHSPESEQFRADHP
		FLFLIKHNPTNTIVYFGRYWSP
		
Blank lines are not allowed in the middle of FASTA input.

Sequences are expected to be represented in the standard IUB/IUPAC amino acid and nucleic acid codes, with these exceptions: lower-case letters are accepted and are mapped into upper-case; a single hyphen or dash can be used to represent a gap of indeterminate length; and in amino acid sequences, U and * are acceptable letters (see below). Before submitting a request, any numerical digits in the query sequence should either be removed or replaced by appropriate letter codes (e.g., N for unknown nucleic acid residue or X for unknown amino acid residue). The nucleic acid codes supported are:

		A  adenosine          C  cytidine             G  guanine
		T  thymidine          N  A/G/C/T (any)        U  uridine 
		K  G/T (keto)         S  G/C (strong)         Y  T/C (pyrimidine) 
		M  A/C (amino)        W  A/T (weak)           R  G/A (purine)        
		B  G/T/C              D  G/A/T                H  A/C/T      
		V  G/C/A              -  gap of indeterminate length
		
For those programs that use amino acid query sequences (BLASTP and TBLASTN), the accepted amino acid codes are:

		A  alanine               P  proline       
		B  aspartate/asparagine  Q  glutamine      
		C  cystine               R  arginine      
		D  aspartate             S  serine      
		E  glutamate             T  threonine      
		F  phenylalanine         U  selenocysteine      
		G  glycine               V  valine        
		H  histidine             W  tryptophan        
		I  isoleucine            Y  tyrosine
		K  lysine                Z  glutamate/glutamine
		L  leucine               X  any
		M  methionine            *  translation stop
		N  asparagine            -  gap of indeterminate length


---------------

### GTF
[[GTF |http://useast.ensembl.org/info/website/upload/gff.html]] (a constrained version of GFF) stands for Gene Transfer Format. This format is used by many software packages for describing the structure of transcripts (introns, exons, start sites, UTRs, etc.) and how transcripts are related to the genes they encode. 

####[[GTF Field Definitions|http://mblab.wustl.edu/GTF22.html]]

GTF is a **tab-delimited** text format and the fields are:

```
<seqname> <source> <feature> <start> <end> <score> <strand> <frame> [attributes] [comments]
```
Also, all but the final field in each feature line must contain a value; "empty" columns should be denoted with a '.'

`<seqname>` - name of the chromosome or scaffold; chromosome names can be given with or without the 'chr' prefix. 

`<source>` - name of the program that generated this feature, or the data source (database or project name)

`<feature>` - feature type name, e.g. Gene, Variation, Similarity

`<start>` - Start position of the feature, with sequence numbering starting at 1.

`<end>` - End position of the feature, with sequence numbering starting at 1.

`<score>` - A floating point value.

`<strand>` - defined as + (forward) or - (reverse).

`<frame>` - One of '0', '1' or '2'. '0' indicates that the first base of the feature is the first base of a codon, '1' that the second base is the first base of a codon, and so on..

`[attribute]` - A semicolon-separated list of tag-value pairs, providing additional information about each feature.
**Note** that where the attributes contain identifiers that link the features together into a larger structure, these will be used by Ensembl to display the features as joined blocks.

`[Comments]` - Comments begin with a hash ('#') and continue to the end of the line. Nothing beyond a hash will be parsed. These may occur anywhere in the file, including at the end of a feature line.

 A small subset of a GTF file looks like:
```
20  protein_coding  exon    9873504 9874841 .   +   .   gene_id "ENSBTAG00000020601"; transcript_id "ENSBTAT00000027448"; gene_name "ZNF366";
20  protein_coding  CDS 9873504 9874841 .   +   0   gene_id "ENSBTAG00000020601"; transcript_id "ENSBTAT00000027448"; gene_name "ZNF366";
20  protein_coding  exon    9877488 9877679 .   +   .   gene_id "ENSBTAG00000020601"; transcript_id "ENSBTAT00000027448"; gene_name "ZNF366";
20  protein_coding  CDS 9877488 9877679 .   +   0   gene_id "ENSBTAG00000020601"; transcript_id "ENSBTAT00000027448"; gene_name "ZNF366";
20  protein_coding  exon    9888412 9888586 .   +   .   gene_id "ENSBTAG00000020601"; transcript_id "ENSBTAT00000027448"; gene_name "ZNF366";
20  protein_coding  CDS 9888412 9888586 .   +   0   gene_id "ENSBTAG00000020601"; transcript_id "ENSBTAT00000027448"; gene_name "ZNF366";
20  protein_coding  exon    9891475 9891998 .   +   .   gene_id "ENSBTAG00000020601"; transcript_id "ENSBTAT00000027448"; gene_name "ZNF366";
20  protein_coding  CDS 9891475 9891995 .   +   2   gene_id "ENSBTAG00000020601"; transcript_id "ENSBTAT00000027448"; gene_name "ZNF366";
```

You can learn more about this format here:
http://genome.ucsc.edu/FAQ/FAQformat#format4
http://genome.ucsc.edu/FAQ/FAQformat#format3


<br><br><br>


### SAM/BAM
The standard data format produced by alignment softwares is the [[SAM/BAM|http://samtools.sourceforge.net/SAMv1.pdf]] formats. It is a **tab-delimited** text format consisting of a header section, which is optional, and an alignment section. If present, the header must be prior to the alignments. Header lines start with "@", while alignment lines do not. Each alignment line has 11 mandatory fields for essential alignment information such as mapping position, and variable number of optional fields for flexible or aligner specific information. The binary representation of a SAM file is a BAM file, which is a compressed SAM file. SAM files can be analysed and edited with the software SAMtools.

The [SAM format specification](http://samtools.sourceforge.net/SAMv1.pdf) describes this format in great detail.  While there is no need to know this format in great detail, it is important to understand some of the basics of what is contained in the SAM format.

### Example SAM file

#### The SAM header

Each header line begins with character "@" followed by a two-letter record type code. In the header, each line is TAB-delimited and except the "@CO" lines, each data field follows a format "TAG:VALUE" where TAG is a two-letter string that defines the content and the format of VALUE.

The SAM header is incredibly useful because it contains high-level information about what is contained in a SAM/BAM file and may even contain information about how the file was originally created or modified.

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

 A small subset from a SAM file looks like:

```
HWI-BRUNOP16X_0001:1:66:7344:97026#0    16      chr1    14613   0       75M     *       0       0       GTCTGAGCAGCTTGTCCTGGCTGTGTCCATGTCAGAGCAATGGCCCAAGTCTGGGTCTGGGGGGGAAGGTGTCAT     gegegefghbgghgfgegghfggdgfgggdgfggggggggggggghgggggggggggffgggggggggggggggg     NM:i:1  NH:i:5

HWI-BRUNOP16X_0001:1:4:9718:13473#0     73      chr1    14615   0       50M     *       0       0       CTGAGCAGCTTGTCCTGGCTGTGTCCATGTCAGAGCAACGGCCCAAGTCT      gggbggggfggggggfegdggdggdffaffadgdgggfggggcgd^Y[Q]      NM:i:0  NH:i:5

HWI-BRUNOP16X_0001:1:1:1726:175569#0    163     chr1    18350   1       17M6371N33M     =       24747   0       GTCCGGCTCTGCTCTACCTGCTGAAGATGTCTCCAGAGACCTTCTGCAGG      gggggggggggggggggggggggggggggggggggggggggggghggggg      NM:i:1  XS:A:-  NH:i:3

HWI-BRUNOP16X_0001:1:61:19757:138797#0  153     chr1    18357   0       10M6371N40M     *       0       0       TCTACTCTACCTGCTGAAGATGTCTCCAGAGACCTTCTGCAGGTACTGCA      efecfSTTNTbccc`_c[b^gecggfdefe]`_cbee_eegggegggggg      NM:i:1  XS:A:-  NH:i:5
```

--------

### BED
[[BED| http://www.ensembl.org/info/website/upload/bed.html]] (Browser Extensible Data) is a file format that is used to store location-annotation genome coordinate pairs to be displayed in a genome browser.

### junctions.bed
This file format is somewhat specific to the TopHat tool though it follows the
general convention of BED files as described above. The junctions.bed file
is produced by running TopHat on a set of read sequences. It contains
exon-exon junction (and exon boundary) information and counts for all reads
spanning two exons across an intron. 

### Cufflinks output files
[[Cufflinks|http://cole-trapnell-lab.github.io/cufflinks/cufflinks/index.html#cufflinks-outputfiles]] 
produces two main output files. (1) A transcripts.gtf file, an
annotated file of the transcript sequences/structures predicted by Cufflinks
by examining RNA-seq read alignments. (2) fpkm_tracking files, that are
used to summarize expression values at both the gene and the transcript
level. The format of both of these files is somewhat specific to the Cufflinks
tool, though the transcripts.gtf file follows the general convention of GTF files
as described above.

## Resources 
* [[Supplementary Table 6|https://github.com/griffithlab/rnaseq_tutorial/blob/master/manuscript/supplementary_tables/supplementary_table_6.md]] on Standard file formats and tool-specific files used in RNA-seq analysis from [[Informatics for RNA-seq: A web resource for analysis on the cloud|http://journals.plos.org/ploscompbiol/article?id=10.1371/journal.pcbi.1004393]]

---
| [[Previous Section|Software for RNA-seq Analysis]] | [[This Section|RNA-seq File Formats and Software-Specific Files]] | [[Next Section|RNA-Seq Input Data]] |
|:------------------------------------:|:--------------------------:|:--------------------------------------------:|
| [[Software for RNA-seq Analysis|Software for RNA-seq Analysis]]| [[RNA-seq File Formats and Software-Specific Files|RNA-seq File Formats and Software-Specific Files]]| [[RNA-Seq Input Data|RNA-Seq Input Data]]         |
 



