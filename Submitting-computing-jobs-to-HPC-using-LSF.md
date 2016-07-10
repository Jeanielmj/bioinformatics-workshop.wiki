### What is a computing "job"?
A computing “job” is an instruction to the HPC system to execute a command or script. Simple linux commands that can be executed within miliseconds would probably not qualify to be submitted as a “job”. Any command that is expected to take up a big portion of CPU or memory for more than a few seconds on a node would qualify to be submitted as a “job”. 

#### How to submit a "job"
The basic syntax is 
    
      $ bsub [options]* <valid linux command>

`bsub` is a LSF command for submitting a job

> Platform Load Sharing Facility (LSF) is a workload management platform, job scheduler, for distributed HPC environments.
 
Job should be submitted with options such as queue name, estimated runtime, job name, memory required, output and error files, etc. for better job tracking and resource management. These can be passed on in the bsub command, for example:

     $ bsub -q short -W 1:00 –R rusage[mem=2048] -J "Myjob" -o hpc.out -e hpc.err wc –l reads.fq

Common Job Submission "options"

| Option flag | Description|
|----------|:---------------------| 
| -q | Name of queue to use. On our systems, possible values are “short” (<=4 hrs execution time), “long” and “interactive”. See all availability by running `bqueues`|
| -W | Allocation of node time. Specify hours and minutes as HH:MM |
| -J | Job name. Eg “Myjob” |
| -o | Output file. Eg. “hpc.out” |
| -e | Error file. Eg. “hpc.err” |
| -R | Resources requested from assigned node. Eg. “-R rusage[mem=1024]”, “-R hosts[span=1]” |
| -n | Number of cores to use on assigned node. Eg. "-n 8"|

### Submitting scripts to LSF 
You can include bsub options in a shell script at the top of the file by prefixing each line with `#BSUB`. 

Example:
Create a script "hello_job.sh"
```
#!/bin/bash

#BSUB -q short   #specify which  queue you want to run in using -q <Queue name> 
#BSUB -W 00:10   #specify how much time your job need using -W H:M resource request 
#BSUB -n 1
#BSUB -R "rusage[mem=1024]"   # specify the memory requirement using -R "<rusage>" resource request. Eg. -R "rusage[mem=1024]" for 1GB of memory per job slot; -R "rusage[mem=2048]" for 2GB; -R "rusage[mem=16000]" for 16GB; etc.
#BSUB -J "myJob"
#BSUB -o lsf.out
#BSUB -e lsf.err

# Rest of script is a normal shell script
# print the statement in " " and output it to the file "output.txt"
echo "Hello Job $LSB_JOBID. I was run on `hostname`" >> output.txt
```

To execute on shell, run

     $ bsub < hello_job.sh 

This will generate `output.txt` in your current directory that has the line "Hello Job $LSB_JOBID. I was run on `hostname`" printed. View by running `cat output.txt`. 
      
#### Why manage resources/ specify options in job submission? 
We manage resources because accurately listing requirements means that jobs can get dispatched faster.  

##### Parallel versus single job
|          | Description|
|----------|:---------------------|
| Single job | Uses one core/slot and runs in a single namespace|
| Paralle job | Uses more than one core/slot and runs in a single or multiple namespace context|
| Threaded job | A parallel job which runs in a single namespace |
| MPI job | A parallel job which runs in multiple namespaces |

Example:

1. Non-threaded job requiring 4 cores, a run time of 50 minutes, and 1GB of memory per job slot:
   
        $ bsub -q short -n 4 -W 0:50 –R "rusage[mem=1024]" -R "span[hosts=1]" ./myparalleljob.sh 

2. Threaded jobs requiring 4 cores, a run time of 50 minutes, and 1GB of memory per job slot: 
   
        $ bsub -q parallel -n 4 -W 0:50 -R "span[hosts=1]" -R "rusage[mem=1024]" ./mythreadedjob.sh

   To run a threaded application, we need to make sure that all cores/slots are on the same host and all memory is in the same name space. We use the `-R "span[hosts=1]"` resource request to make sure we have all cores on 1 host.

3. Job requiring 15GB of available RAM, and 4 slots/CPUs to run"
    
        $ bsub -R "rusage[mem=15360]" –n 4 ./myjob.sh

Upon submission, we get the job id, Eg. `Job <3483897> is submitted to queue <short>`

### Useful MGHPCC command: Job submission and monitoring

 You can type man <command_name> in the command line to learn to use these commands.

| Command | Description|
|----------|:---------------------| 
|`bjobs` | To look up a job.|
| `bjobs –a` | To show all jobs |
| `bkill <JOBID>` | To kill a specific running job using JOBID |
| `bkill 0` | To kill all running jobs |
| `bkill -q 0` | To kill stop all jobs in long queue | 
| `bpeek <JOBID>` | To view output (stderr/out) of a running job |
| `bstop <JOBID>` | To suspend a job |
| `bresume <JOBID>` | To resume a job |
| `bqueues <JOBID>` | To list available queue resources |
| `bhosts`| To show hosts and their status |

Eg.
```
$ bjobs
JOBID   USER    STAT  QUEUE      FROM_HOST   EXEC_HOST   JOB_NAME   SUBMIT_TIME
3483897 sn34w   PEND  short      ghpcc06                 myJob      Jun 15 11:35

$ bjobs –a		# Show all jobs
JOBID   USER    STAT  QUEUE      FROM_HOST   EXEC_HOST   JOB_NAME   SUBMIT_TIME
3483893 sn34w   DONE  short      ghpcc06     ghpcc-sgi   -o         Jun 15 11:29
3483896 sn34w   DONE  long       ghpcc06     c11b02      myJob      Jun 15 11:33
3483897 sn34w   DONE  short      ghpcc06     ghpcc-sgi   myJob      Jun 15 11:35
```
 STAT:
* PEND- wainting in the queue
* RUN: dispatched to a host and running
* DONE: terminated normally

** To use HPC, we need to first learn the Linux command line.** 
Let's go to our next page.

### Reference
* http://wiki.umassrc.org/wiki/images/1/1a/SN_Intro_to_High_Performance_Computing_using_LSF_%28120_mins%29.pptx
* http://wiki.umassrc.org/wiki/index.php/Submitting_Cluster_Jobs