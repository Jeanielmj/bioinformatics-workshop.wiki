**WIP**

##What is UNIX? 
UNIX is a command line operating system (OS). Operating systems such as Windows and MacOS are GUISs which are programs to let us instinctively interact with computer. 
* UNIX is the backbone of popular graphical OS's like Apple's OS X and Linux 

Unix is built on a simple modular philosophy
* UNIX is based on files and processes. In other words, all the OS 'sees' are files and processes even though there are directories and other types, they are all viewed by the OS as a file. This is useful as it makes it easier to pass files around the system.
* The OS provides a unified filesystem to facilitate communication between programs
* The OS operates on a set of simple programs that each provide a single well defined function.

##The Kernel

The kernel is the hub of the OS. It does all of the work behind the scenes.
* The kernel executes programs
* Allocates time and memory to programs


##The shell

The shell is the interface between the kernel and the user.
* Is a command line interpreter -- It has a defined syntax to execute processes
* Can be customized to user preferences
* Provides shortcuts for usability (tab completion)
* Stores a history of all commands run. Try `history` or press the up arrow in the terminal


Why UNIX?
* designed for lots of small programs 
* can link programs together 
* doesn’t waste computer resources on graphics 
* gives the user much more power 


#Environment 

##Introduction to High Performance Computing Cluster (HPCC) 

A high performance computer is built from many ordinary computers connected together with a network and centrally coordinated by some special software. Because the computers are usually physically very close together, the common term for a high performance computer today is a _cluster_. --- [citation](http://insidehpc.com/hpc101/intro-to-hpc-whats-a-cluster/)

##Massachusetts Green High Performance Computing Center

MGHPCC is a shared high computing cluster housed at the MGHPCC facility in Holyoke. This computational infrastructure is an initiative by the University of Massachusetts, Boston University, Harvard University, MIT, Northeastern University and the Commonwealth of Massachusetts to deliver a world-class computational infrastructure to the research and academic community, indispensable in the increasingly data-rich environment of modern science.
    
To learn more about MGHPCC, look at [mghpcc.org](http://www.mghpcc.org/)

###Obtaining Access and Logging into your MGHPCC account 

###Connecting to the Cluster 
Use an SSH client to connect to **ghpcc06.umassrc.org**. If needed, accept the host key. Enter your username and password as provided by GHPCC staff.
    
* Linux or MAC OS X 
    
  * **OpenSSH** is provided by default. Open a terminal window and type:
    
          $ ssh username@ghpcc06.umassrc.org

![PuTTy Configuration window ](Images/PuTTy Configuration window.png)

* Windows 

  * Download [PuTTy](http://www.chiark.greenend.org.uk/~sgtatham/putty/) and run PuTTy Configuration window 

![PuTTy Configuration window ](Images/PuTTy Configuration window.png)

![PuTTy_ssh ](Images/PuTTy_ssh)

![PuTTy username_password ](Images/PuTTy username_password)


![PuTTy initial_window ](Images/PuTTy initial_window) 

###Transferring Data into MGHPCC [see link](http://wiki.umassrc.org/wiki/index.php/Transferring_Data)

###Submitting Cluster Jobs

###Checking Job Status

###Example Cluster Jobs

###Provided Software

###Reference Genomes

###Installing Software and Modules

For more information, visit [MGHPCC wiki page](http://wiki.umassrc.org/wiki/index.php/Main_Page)  
