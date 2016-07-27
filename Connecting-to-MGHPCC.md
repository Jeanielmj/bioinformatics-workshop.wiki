> Issue
* Haven't tried on Mac OS

UMass Medical School maintains a [UMass GHPCC User Wiki page](http://wiki.umassrc.org/wiki/index.php/Main_Page) containing many useful information on utilizing the cluster.

### Connecting to the Cluster
To connect to the cluster, you will need a computer with access to the internet, command line terminal application (eg. `Terminal` on a Mac, `putty` on Windows, etc.), and a MGHPCC account. 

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

The window above is called a *terminal*. A *terminal* is the common name for the program that does two main things. It allows you to type input to the computer (i.e. run programs, move/view files etc.) and it allows you to see output from those programs. All Unix machines will have a terminal program available.


| [[Previous Section|Introduction to High Performance Computing Cluster]] | [[This Section|Connecting to MGHPCC]] | [[Next Section|Computing Environment]] |
|:------------------------------------:|:--------------------------:|:--------------------------------------------:|
| [[Introduction to High Performance Computing Cluster]] | [[Connecting to MGHPCC]] | [[Computing Environment]]|
  