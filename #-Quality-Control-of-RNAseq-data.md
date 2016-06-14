# Quality Control of RNA-seq data

## FastQ Quality Control

As you now know, the FastQ format represents the raw reads from the sequencer.  This file format contains the sequence as well as the sequencer's assessment of the probability of each base being correctly called.  There are a number of tools for evaluating the quality of sequencing based on the FastQ file itself, but a commonly-used one is [FastQC](http://www.bioinformatics.babraham.ac.uk/projects/fastqc/).  This software can be run on the linux command-line or as a desktop application.  In either case, the result is a set of files, including an web report of the results.  In this section, you will review results from a "good" sequencing run and from a "bad" one.

- **Exercise**: Consider viewing the [FastQC tutorial video](http://www.youtube.com/watch?v=bz93ReOv87Y) for an overview of FastQC use and results.

For the next two exercises, use the [FastQC documentation on each analysis module](http://www.bioinformatics.babraham.ac.uk/projects/fastqc/Help/3%20Analysis%20Modules/) to help interpret results.

- **Exercise**: Review the results from a [good illumina dataset](http://www.bioinformatics.babraham.ac.uk/projects/fastqc/good_sequence_short_fastqc.html).

- **Exercise**: Review the results from a [poor illumina dataset](http://www.bioinformatics.babraham.ac.uk/projects/fastqc/bad_sequence_fastqc.html).

- **Exercise**: Compare and contrast the good and poor datasets.  What do you think might have happened in the "poor" dataset?

## RNA-seq QC after alignment

After the reads have been aligned to the genome using a splice-aware alignment algorithm, the data are available in BAM (or SAM) format files.  We can begin to ask more RNA-seq specific questions about quality at this point in the analysis pipeline.  Again, a number of tools are available for RNA-seq quality control (many with very similar names).  In this little section of the tutorial, you will be reviewing RNASeqQC results from a small dataset consisting of four samples.

- **Exercise**: Using the [documentation in this pdf](http://www.broadinstitute.org/cancer/cga/sites/default/files/data/tools/rnaseqc/RNA-SeQC_Help_v1.1.2.pdf) (go to the section that starts with "index.html"), evaluate the quality of the four samples [given here](http://watson.nci.nih.gov/~sdavis/tutorials/rnaseqQCexample/index.html).  This is a fairly good RNA-seq dataset, so I just want you to get a sense of what "good" looks like.

- **Exercise**: Evaluate the RNASeqQC results [here](http://watson.nci.nih.gov/~sdavis/tutorials/rnaseqQCBadExample/index.html).  What differences do you see between the examples in the first exercise and those in this RNASeqQC analysis?  Is this simple a good RNA-seq sample?  If not, what is wrong with it?  

