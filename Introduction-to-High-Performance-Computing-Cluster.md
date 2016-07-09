###### Computing Hardware Requirements:
Two types of computing hardware are ideally suited for Next-Generation Sequencing data analysis:
* High-end workstation, for example: 64-bit linux, 3.6 GHz quad-core processor,  32 GB RAM, 7200 rpm hard disk
* High Performance Computing (HPC) cluster where total execution time can be sped up – for example, split reads into small files and align them in parallel on dozens of nodes

**For this workshop, we will be using HPC, Massachusetts Green HPC cluster to be specific.**

## What is High-Performance Computing (HPC)? 
High Performance Computing most generally refers to the practice of aggregating computing power in a way that delivers much higher performance than one could get out of a typical desktop computer or workstation in order to solve large problems in science, engineering, or business. 

Source: [insidehpc.org](http://insidehpc.com/hpc-basic-training/what-is-hpc/)

>Note: HPC can either refer to “high performance computing” or “high performance computer.” It’s usually pretty clear from the context which sense is being used.

A high performance computer is built from many ordinary computers connected together with a network and centrally coordinated by some special software. Because the computers are usually physically very close together, the common term for a high performance computer today is a [_cluster_](http://insidehpc.com/hpc101/intro-to-hpc-whats-a-cluster/).

> A helpful way to understand what high performance computers are is to think about the what’s in them. You have all of the elements you’d find on your desktop — processors, memory, disk, operating system — just more of them. High performance computers of interest to small and medium-sized businesses today are really clusters of computers. Each individual computer in a commonly configured small cluster has between one and four processors, and today’s processors typically have from two to four cores. HPC people often refer to the individual computers in a cluster as nodes. A cluster of interest to a small business could have as few as four nodes, or 16 cores. A common cluster size in many businesses is between 16 and 64 nodes, or from 64 to 256 cores.
The point of having a high performance computer is so that the individual nodes can work together to solve a problem larger than any one computer can easily solve. And, just like people, the nodes need to be able to talk to one another in order to work meaningfully together. Of course computers talk to each other over networks, and there are a variety of computer network (or interconnect) options available for business cluster. 
Source: http://insidehpc.com/hpc-basic-training/what-is-hpc/

## Massachusetts Green High Performance Computing Cluster (MGHPCC)

MGHPCC is a shared high computing cluster housed at the MGHPCC facility in Holyoke. This computational infrastructure is an initiative by the University of Massachusetts, Boston University, Harvard University, MIT, Northeastern University and the Commonwealth of Massachusetts to deliver a world-class computational infrastructure to the research and academic community, indispensable in the increasingly data-rich environment of modern science.
    
To learn more about MGHPCC, visit [mghpcc.org](http://www.mghpcc.org/). 

| HPC Term | Definition|
|----------|:---------------------|
|Node | A single computer available to perform computing task|
|Cluster| A collection of computer "nodes" that are on the same network for inter-node communication, shared storage and to execute jobs|
|Head node | In a cluster, one or a few nodes can be designated as a head node where users typically are able to login and create/ monitor jobs|
|Computer node | Computer nodes in a cluster execute a job created by a head node. Users cannot login into a computer node|
|Process| A process is an instance of a computer program that is being executed. It contains the program code and its current activity|
|Thread | A thread is the smallest sequence of programmed instructions that can be managed independently by the scheduler of an OS|
|Job | A job is a linux command that is designated to be executed on a compute node rather than the head node|
|Job array | Identical jobs that have a different iterator variable |
| Parallel job | Jobs that break a complex computing task into smaller task, such that each task is executed on different nodes simultaneously |
|Queue | Designated “lanes” for submitting different types of jobs depending on priority, resources required or expected duration of execution |
| Scheduler | HPC software that allows for efficient utilization of cluster resources based on submitted job types|
| Research computing | One of the departments within Umass Medical School responsible for supporting the HPC infrastructure on campus. Not related to “IT” |
| Cloud computing | A variant of HPC infrastructure which is not limited to a particular organization, where computing resources are requested on demand |
| Distributed/ Parallel computing | Buzzword similar to High Performance Computing |

### What is a computing "job"?
A computing “job” is an instruction to the HPC system to execute a command or script. Simple linux commands that can be executed within miliseconds would probably not qualify to be submitted as a “job”. Any command that is expected to take up a big portion of CPU or memory for more than a few seconds on a node would qualify to be submitted as a “job”. 

#### How to submit a "job"
The basic syntax is 
    
      $ bsub <valid linux command>

`bsub` is a LSF command for submitting a job

> Platform Load Sharing Facility (LSF) is a workload management platform, job scheduler, for distributed HPC environments.
 
Job should be submitted with parameters such as queue name, estimated runtime, job name, memory required, output and error files, etc. for better job tracking and resource management. These can be passed on in the bsub command, for example:

     $ bsub -q short -W 1:00 –R rusage[mem=2048] -J "Myjob" -o hpc.out -e hpc.err wc –l reads.fq

Common Job Submission "options"

| Option flag | Description|
|----------|:---------------------| 
| -q | Name of queue to use. On our systems, possible values are “short” (<=4 hrs execution time), “long” and “interactive” |
| -W | Allocation of node time. Specify hours and minutes as HH:MM |
| -J | Job name. Eg “Myjob” |
| -o | Output file. Eg. “hpc.out” |
| -e | Error file. Eg. “hpc.err” |
| -R | Resources requested from assigned node. Eg. “-R rusage[mem=1024]”, “-R hosts[span=1]” for 1GB of memory per job slot; -R "rusage[mem=2048]" for 2GB; -R "rusage[mem=16000]" for 16GB; etc.  |
| -n | Number of cores to use on assigned node. Eg. "-n 8"|

### Submitting scripts to LSF 
You can include bsub options in a shell script at the top of the file by prefixing each line with #BSUB. 

Example:
Create a script "hello_job.sh"
```
#!/bin/bash

#BSUB -q short
#BSUB -W 00:10
#BSUB -n 1
#BSUB -R "rusage[mem=1024]"
#BSUB -J "myJob"
#BSUB -o lsf.out
#BSUB -e lsf.err

# Rest of script is a normal shell script
echo "Hello Job $LSB_JOBID. I was run on `hostname`"
```

To execute on shell, run

     $ bsub < hello_job.sh 

**However, to use HPC, we need to first learn the Linux command line.** 
Let's go to our next page.

### Reference and Resources for help
* This [tutorial slides](http://wiki.umassrc.org/wiki/images/1/1a/SN_Intro_to_High_Performance_Computing_using_LSF_%28120_mins%29.pptx) provides **comprehensive introduction to the use of MGHPCC** (Helpful!).

* For more information on MGHPCC, visit [MGHPCC wiki page](http://wiki.umassrc.org/wiki/index.php/Main_Page) 

---

| [[Previous Section|UNIX Introduction]] | [[This Section|Introduction to High Performance Computing Cluster]] | [[Next Section|The Unix Shell Bootcamp]] |
|:------------------------------------:|:--------------------------:|:--------------------------------------------:|
| [[UNIX Introduction|UNIX Introduction]]| [[Introduction to High Performance Computing Cluster|Introduction to High Performance Computing Cluster]]| [[The Unix Shell Bootcamp|The Unix Shell Bootcamp]]         |
 