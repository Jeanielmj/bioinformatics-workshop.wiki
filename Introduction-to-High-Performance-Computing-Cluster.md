###Massachusetts Green High Performance Computing Center

MGHPCC is a shared high computing cluster housed at the MGHPCC facility in Holyoke. This computational infrastructure is an initiative by the University of Massachusetts, Boston University, Harvard University, MIT, Northeastern University and the Commonwealth of Massachusetts to deliver a world-class computational infrastructure to the research and academic community, indispensable in the increasingly data-rich environment of modern science.
    
To learn more about MGHPCC, visit [mghpcc.org](http://www.mghpcc.org/)

###Introduction to High Performance Computing Cluster (HPCC) 

A high performance computer is built from many ordinary computers connected together with a network and centrally coordinated by some special software. Because the computers are usually physically very close together, the common term for a high performance computer today is a [_cluster_](http://insidehpc.com/hpc101/intro-to-hpc-whats-a-cluster/).

[Computer cluster at ____ : The cluster is a stack of "rack mount" servers a bit like pizza boxes](https://github.com/Jeanielmj/bioinformatics-workshop/blob/master/Images/ComputerCluster.jpg)

####Add more on computer cluster???? Structure of a cluster


###Connecting to the Cluster
To connect to the cluster, you will need a computer with access to the internet, command line terminal application (eg. `Terminal` on a Mac, `putty` on Windows, etc.), and a MGHPCC account. A MGHPCC account has been set up for you, with username and password ___. 

The computer you are working on may be running on Windows, Mac OSX, or Linux. However, the computer cluster at MGHPCC are Linux machines. You are going to remotely log into the compute cluster from the command line using the terminal application on your computer.

#####Using an SSH client to connect to `ghpcc06.umassrc.org`.
    
* For Linux or MAC OS X user
    
  * **OpenSSH** is provided by default. Open a terminal window and type:
    
          $ ssh username@ghpcc06.umassrc.org

* For Windows user [Source](https://mediatemple.net/community/products/dv/204404604/using-ssh-in-putty-)

1. Download the installer: [PuTTy for Windows](http://www.chiark.greenend.org.uk/~sgtatham/putty/download.html) (this link will send you to external site for latest version) The "putty.exe" download is good.
2. Save the download to your C:\WINDOWS folder. 
3. If you want to make a link to PuTTY on your desktop:
     * Open the C:\WINDOWS folder in Windows Explorer.
     * Right click on the putty.exe file and select Send To > Desktop
4. Double-click on the putty.exe program or the desktop shortcut to launch the application.
5. Enter your connection settings:

     ![PuTTY Configuration Windows](https://github.com/Jeanielmj/bioinformatics-workshop/blob/master/Images/PuTTYConfiguration.PNG)
      * Host Name: ghpcc06.umassrc.org
      * Port: 22 (leave as default)
      * Connection Type: SSH (leave as default)
6. Click Open to start the SSH session.
7. If this is your first time connecting to the server from this computer, you will see the following output. Accept the connection by clicking Yes.

     ![PuTTY Security Alert Windows](https://github.com/Jeanielmj/bioinformatics-workshop/blob/master/Images/PuttySecurityAlert.png)

8. Once the SSH Connection is open, you should see a terminal prompt asking for your username:
   
   `login as:`
    
   Key in the username provided.

9. Next, enter your password. Please note that you will NOT see your cursor moving, or any characters typed (such as ******), when typing your password. This is a standard PuTTY security feature. Hit enter.

   `
    Using keyboard-interactive authentication.
    Password:
   `

10. You are now logged into your server with SSH. You should see output like this:

    ![PuTTY Login Windows](https://github.com/Jeanielmj/bioinformatics-workshop/blob/master/Images/PuTTYLoginWindow.PNG)

You can begin typing commands at the prompt.


##Download and Install SSH Secure Shell: Secure File Transfer Client for Windows

The SSH Secure Shell: Secure File Transfer software provides:

* Protection for all passwords and data
* Fully integrated secure file transfer and file copying
* A windows-like graphical user interface

1. Download SSH Secure Shell: [SSHSecureShellClient-3.2.9.exe](http://ce.uml.edu/SSH3.2.9.exe) [Source](http://ce.uml.edu/ssh.htm)
2. Save the installer to your computer's hard drive (make sure you know which directory you put the installation file in)
(Recommendation: Save the installer to your C:\WINDOWS folder).
3. Go to the directory where you saved the installation file (the filename is: SSHSecureShellClient-3.2.9.exe)
4. Double-click on the installation file to begin the installation process
5. Follow the prompts to complete the installation
6. The installation process adds a new program group called "SSH Secure Shell" to your Windows "Start > Programs" menu. There are 2 different programs included with the SSH Secure Shell client. You will use **only** the "Secure File Transfer Client".

[Source 1](http://www.ohlone.edu/org/webcenter/sftptutorial/windowssftp-using.html#launch)
[Source 2](https://sils.unc.edu/it-services/servers/using-ssh)
###Login Information

###Transferring Files to/from the cluster: Cygwin for Windoes?

###Disconnecting

###Trouble-shooting and resources for help




For more information, visit [MGHPCC wiki page](http://wiki.umassrc.org/wiki/index.php/Main_Page)  