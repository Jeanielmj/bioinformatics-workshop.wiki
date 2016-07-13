* https://www.biostars.org/p/191504/
* https://en.wikibooks.org/wiki/Next_Generation_Sequencing_(NGS)/Pre-processing#Preprocessing_Steps
* https://insidedna.me/tutorials/view/fastqc-quality-control-and-filtering-of

When in doubt, use the [[FastQC Documentation on Analysis Modules|http://www.bioinformatics.babraham.ac.uk/projects/fastqc/Help/]] to help interpret the results in the report.

### Analysis

The FASTQC report is divided into several sections. 

The left hand side of the HTML report show a summary of the modules which were run, and a quick evaluation of whether the results of the module seem entirely normal (green tick), slightly abnormal (orange triangle) or very unusual (red cross).
As you can guess, the red crosses are of the greatest interest for us. To improve the quality of our sequencing data, we need to fix the parameters that are marked by red crosses. 


Let’s explore what is wrong with the data in our example. We have the first red cross in the section titled, “Per base sequence quality”. We can see that the quality of the reads is very low near the end of reads. After 100 nucleotides, the average quality of reads drops to a Phred score of 20 and even lower. This means — if we recall the definition of quality — that the probability of an error in at the end of reads is 1% or higher, which is considered to be unacceptable. So, we should cut the end of reads, starting from the 100th nucleotide, in order to discard data of questionable quality.

The second problem is low per-tile sequence quality. This means that reads originating from some tiles of sequencer have much worse quality than the rest. The reason for this could be the bubbles formed in these tiles, or other issues with the sequencing platform. We should discard reads originating from such problem tiles.

The next problem is unusual per-base sequence content. Much higher occurrence of certain nucleotides at the beginning of the reads might result from the remnants of adapters and other auxiliary sequences introduced by researchers. To deal with this problem we should screen the data for these kind of sequences.

Our data also contain questionable length distribution and k-mer content, and corresponding sections are marked with an orange exclamation mark. FASTQC raises a warning if not all read sequences have the same length, although for some sequencing platforms this is entirely normal — in which case a warning about read length could be ignored. The last warning about k-mers shows us a picture similar to the per-base sequence count, which means that in the beginnings of reads some 7-nucleotide sequences are much more common than others.