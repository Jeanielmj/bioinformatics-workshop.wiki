* https://www.biostars.org/p/191504/
* https://en.wikibooks.org/wiki/Next_Generation_Sequencing_(NGS)/Pre-processing#Preprocessing_Steps
* https://insidedna.me/tutorials/view/fastqc-quality-control-and-filtering-of

When in doubt, use the [[FastQC Documentation on Analysis Modules|http://www.bioinformatics.babraham.ac.uk/projects/fastqc/Help/]] to help interpret the results in the report.

### Analysis

The FASTQC report is divided into several sections.
 
The left hand side of the HTML report show a summary of the modules which were run, and a quick evaluation of whether the results of the module seem entirely normal (green tick), slightly abnormal (orange triangle) or very unusual (red cross). 

![](https://github.com/Jeanielmj/bioinformatics-workshop/blob/master/Images/FASTQ_BasicSummary.png)

It is important to stress that although the analysis results appear to give a pass/fail result,
these evaluations must be taken in the context of what you expect from your library. A
'normal' sample as far as FastQC is concerned is random and diverse. Some experiments
may be expected to produce libraries which are biased in particular ways. You should
treat the summary evaluations therefore as pointers to where you should concentrate your
attention and understand why your library may not look random and diverse. 