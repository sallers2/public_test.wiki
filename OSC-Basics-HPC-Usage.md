Once connected to OSC, from the terminal one can perform basic operations, such as navigating to different directories, downloading or uploading files, and running jobs on OSC.

To do these requires some knowledge of shell commands. Therefore, first, we cover some shell basics. If you are already proficient at shell, you can move the to next step, [important OSC directories](#Directories).

The following guide relates to these operations. For more advanced operations, such as installing software, or for alternative ways to interact with OSC instead of using the shell, such as using OSC's On Demand service, please navigate to 'Other/Additional OSC guides'.


Shell
============
OSC is accessed typically by using a shell. The computers at OSC use 'bash', a type of a shell. Sometimes people may refer to this as a command line. Therefore, to use OSC, one should familiarize themselves with basic bash command syntax. The below steps describe some bash basic commands and terminology. There are some options to avoid using bash in some cases, for instance, some software can be run using OSC's on demand service and can skip using bash. For more information on this, navigate to 'Other/Additional OSC guides'.

OSC provides a quick tutorial for Linux found [here](https://www.osc.edu/content/batch-tutorial). There is also a lengthy [reference manual](http://www.gnu.org/savannah-checkouts/gnu/bash/manual/bash.html#Bash-Startup-Files) of bash commands and common syntax for shell scripting, as well as a helpful [blog post](https://blog.flowblok.id.au/2013-02/shell-startup-scripts.html) with documentation on modifying your shell environment.

There are also great lessons available through Software and Data Carpentries ([https://carpentries.org/](https://carpentries.org/)) that cover the basics of working with [command](https://datacarpentry.org/shell-genomics/)[ line for genomics](https://datacarpentry.org/shell-genomics/), and the [Unix shell](http://swcarpentry.github.io/shell-novice/) for beginners. It is recommended for new users to go through these tutorials and become familiar with using these resources. There is also a very helpful website [ExplainShell](https://explainshell.com/) that will explain the syntax of a given command. 

Below are some common bash commands to get you started.

<table>
  <tr>
    <td>Command</td>
    <td>Description</td>
  </tr>
  <tr>
    <td><code>pwd</code></td>
    <td>print working directory (current directory)</td>
  </tr>
  <tr>
    <td><code>ls</td>
    <td>list directories & files in current directory</td>
  </tr>
  <tr>
    <td><code>cd ..</td>
    <td>back up one directory</td>
  </tr>
  <tr>
    <td><code>cd</td>
    <td>back to your user home directory</td>
  </tr>
  <tr>
    <td><code>mkdir dir1</td>
    <td>makes a directory called dir1</td>
  </tr>
  <tr>
    <td><code>nano test1</td>
    <td>opens a file called test1 in editor</td>
  </tr>
  <tr>
    <td><code>rm test1</td>
    <td>removes test1 file from current directory</td>
  </tr>
  <tr>
    <td><code>rmdir dir1</td>
    <td>removes directory (dir1) only if empty</td>
  </tr>
  <tr>
    <td><code>rm -r dir1</td>
    <td>removes directory (dir1)  and all contents</td>
  </tr>
  <tr>
    <td><code>mv test1 dir2</td>
    <td>moves file (test1) into directory (dir2)</td>
  </tr>
  <tr>
    <td><code>cp test1 dir2</code></td>
    <td>copies file (test1) into directory (dir2)</td>
  </tr>
</table>

<br />



Directories
============

Navigating through directories is important when using OSC.

There are currently four main directories that you will need to know: 

![directories](https://github.com/umaine-research/OSC_Training/blob/main/images/OSC_directories.png)


1. **Home directory:** This directory has a quota of 500GB of storage. This directory is backed up regularly, and not purged. Additionally, home directories are shared across nodes and called by their environmental variable or username:

	```$HOME``` or ```~username```

    
2. **Project Directory:** This directories quota storage is set for each individual project. 

     ```fs/project/projectID```


3. **Scratch Directory**: This directory has no storage quota. This directory is a temporary storage space. Files that have not been accessed in 180 days are subject to purge. Deliberately modifying file access time (using any method, tool, or program) for the purpose of circumventing purge policies are prohibited.

3. **Compute**: This directory has storage quota of 1TB on Owens. This directory is a temporary storage space and purged when a job is complete.

Within these directories, it is a good idea to further organize your work by creating additional folders/directories for specific workflows. For instance, if you have a workflow containing protein folding, you might create a directory called 'protein_folding' (underscores can be useful to use instead of spaces, since spaces can sometimes introduce headaches when filenames are read in by different software). To create such a folder in your project directory, you would navigate to your project folder (replacing the X's):

`cd /fs/project/PUOMXXXX`

And then use a simple command like mkdir to make your folder.

`mkdir protein_folding`

Once folders are created and populated, one may also want to think about permissions, for sharing or making different folders or files private, as explained below.

<br />



File Permissions
============

Files within your primary directory should be private and not viewable to others unless modified by you, the user. These file permission settings are important to understand and implement when working within project directories with shared folder permissions in OSC. There are three different permission actions that can be set with a file and three different types of users: 


| Action        | User                |
| ------------- |:------------------- |
| Read ( r )    | Owner ( u )         |
| Write ( w )   | Group member ( g )  |
| Execute ( x ) | Everyone else ( o ) |



> NOTE: Each type of user can have one, or all of the permissions listed. Be sure to consider both the file permissions and the directory permissions.

 
<br />

If you want to make a file writable, you need to know who should be allowed to write the file. If you want ‘anyone or everyone’, then you can simply assign the ‘ x ‘ permission to all three types of users using the ```chmod``` command, which is the standard command for making changes to permissions of files. First you specify which users you want to modify, then use the plus (+) or minus (-) to add or take away permissions. 

1. For example, if you want a file to be only executable by you, the user, input the command as follows: ```chmod u+x testfile.sh```

2. Similarly, if you want the file to be executable by everyone, you would instead use the following command to give executable permissions to all ‘a’ (owner, group, others): ```chmod a+x testfile.sh```

3. To modify the permissions of a folder and all files within it to allow all group members to read, write, and execute contents, use the following command: ```chmod -R g+rwX testfolder```

    In order to view the file permissions for everything within a particular directory, you can check the current permissions by running the following command: ```ls -ltr```  The prompt will return information regarding permissions, number of files contained within a directory, and group assigned to a given folder as follows:

<br />

![Permissions](https://i.imgur.com/EoP5yIQ.png)

<br />

The ten permission flags are given in the highlighted box above. The first flag is designated with a ‘d’ to indicate a directory or ‘ - ‘ to indicate a file. The remaining nine flags, in groups of three, indicate:

![](https://i.imgur.com/R57oKU2.png)

<br />

All combinations of permissions are as follows:



| Permission              | rwx |
| ----------------------- | --- |
| read, write and execute | rwx |
| read and write          | rw- |
| read and execute        | r-x |
| read only               | r-- |
| write and execute       | -wx |
| write only              | -w- |
| execute only            | --x |
| none                    | --- |

<br />

Additional things to note regarding directory permissions:

1. Users who have write permission for a directory can delete files in the directory, without having write permission for those files. 

2. Subdirectories can have less restrictive permissions than their parent directories. However, if you change directory permissions recursively ($-R), you are changing the permissions for all files and subdirectories in that directory tree.

3. You can give a user read permission for a file, but the user won’t have access to it without also having permission to traverse the directory tree that contains the file.

<br />


Uploading and Downloading files
============

Users can upload and download files between OSC and other servers or personal computers in various ways. Below is one common way to upload or download files between OSC and a server/computer, using the terminal of one's PC and the scp command. Other ways to upload or download include using software such as: cyberduck, filezilla, or OnDemand. Some of these are very user friendly, or include useful tools and more information on them can be found in advanced tutorials section. For now, we will just tackle the most basic way to upload and download files.

Reminder: When uploading to OSC, remember that directories are important. Your home directory only has a small storage limit, and the scratch directory regularly has all uploaded content 'purged', or, deleted. Generally, you want to upload and store your files in your project directory, organized by folders. To do this you will need to know your project number.
 
## Uploading a single file to a personal/lab computer/server

To upload from a personal computer, you will need the file on your personal computer, and an already existing directory on OSC to upload to. For instance, let's say we have created a protein_folding folder, and wish to upload some file from our personal or lab computer, to this OSC directory. Let's say this file is called 'hello.txt'.

To upload such a file from a windows computer, one can use the following command in the command line prompt (command prompt can be accessed using the search feature of Windows). First specify the location on the local computer, here, it's in the documents folder of a drive named 'C:\'. Next, specify the location on OSC to upload it to.

`scp C:/Users/User_Name/Documents/hello.txt username@sftp.osc.edu:/users/PUOMXXXX/username/protein_folding/`

To do so in a mac, the process is similar. Instead of command prompt, use the terminal, which can be accessed from the launchpad. Similarly, if one had a text file, 'hello.txt', in the documents section to upload, the command would look like this: 

`scp ~/Documents/hello.txt username@sftp.osc.edu:/users/PUOMXXXX/username/protein_folding/`

Replacing the X's with your actual project ID, and the username with your actual OSC username. In both cases you will be prompted to input your login password, after which the uploading will be performed.

## Downloading a single file to a personal/lab computer/server

The process for this is similar as above, just the parameters are swapped. On your local computer, you use the SCP command, this time the first parameter will be the desired filed in the OSC directory you want to download, and the second parameter will be the existing directory on your local computer that you wish to download the file to, E.g; to download to some windows directory a file called 'results.txt' it might look like:

`scp username@sftp.osc.edu:/users/PUOMXXXX/username/protein_folding/results.txt C:/Users/User_Name/Documents/`

or to a mac directory, similarly; 

`scp username@sftp.osc.edu:/users/PUOMXXXX/username/protein_folding/results.txt ~/Documents/`

## Multiple Files to upload/download

To upload/download multiple files with SCP, one can either upload or download an entire folder, by including the -r flag and selecting a folder instead of a file; i.e., to download the entire protein_folding folder would be something like:

`scp -r username@sftp.osc.edu:/users/PUOMXXXX/username/protein_folding/ ~/Documents/`

Or one can use wildcard flags (*). for instance, one can download all files which end in .txt by the following:

`scp username@sftp.osc.edu:/users/PUOMXXXX/username/protein_folding/*.txt ~/Documents/`



Scheduling jobs
============

OSC uses a job manager called Slurm. 

When a user connects to OSC through command line, they are connecting to what is called a 'login' node. Computing jobs are not performed on this node, as it is not designed for processing, and trying to run programs on the head-node directly can sometimes result in account reprimanding. 

Instead, users send a job list through to a 'head' node, and the head node can then direct this job to be processed by nodes designed for processing. The way a user sends a job is through a Slurm script.

A Slurm script looks like this:

![slurm](https://github.com/user-attachments/assets/43fcc311-6e64-4ed6-a58a-f1a62ee71943)

A Slurm script will have the extension of '.sh', and will be sent to the head node with the command of: sbatch 'your_slurm_script_here.sh'

Inside the Slurm script, there is first a header which communicates meta information about the job, such as what account is running the job, how many processors to use, the time limit of the job, and so-on. 

Below the header, one writes the actual job itself, which is just the command line commands that the user wants to run.

In-depth documentation of Slurm flags that can be used in OSC can be found <a href="https://www.osc.edu/supercomputing/batch-processing-at-osc/slurm_migration/how_to_prepare_slurm_job_scripts">here</a>. 

However, at minimum, a slurm script must contain:    
`#SBATCH --account=PUOMXXXX    <----- your account, which is your project ID, e.g., PUOM(Some numbers here)`  
`#SBATCH --nodes=4             <----- the amount of 'nodes' to use. For more info, look at the OSC hardware section.`  
`#SBATCH --ntasks-per-node=28  <----- the amount of CPUs to use per node; this is limited by the node type`  
`#SBATCH --time=168:00:00      <----- A run time limit; after this time, the job will be interrupted and cancelled.`  
`#SBATCH --job-name=Job_Name_Here <-- The name you would like for your job label`  

And should contain:  
`#SBATCH --output=output.txt   <----- The name you would like for your terminal output`  
`#SBATCH --error=error_log.txt <----- The name you would like for an error log output`  


Also note that to use GPU, it must be specified in the Slurm header, bythe following attribute:   
`#SBATCH --gpus-per-node=1     <----- Where the amount of nodes is GPUs requested. Look at pricing and specs section for more info`  

Once you have your slurm script, say its name 'slurm_sript.sh', you can then send the job to the scheduler by using sbatch, pointing to its location. So:

sbatch path/to/slurmm_script.sh

Where, 'path/to/' is replaced by the actual directory path to your script file. After submitting, your job will also be given a job id.

Once the job is submitted, one can check on the progress of the job by typing:

scontrol show job job_id     (replacing job_id) with the jobs id)

squeue -u your_username     (replacing your_username with your username)

Interactive Dev Mode
============

OSC also provides an alternative to submitting batch scripts for running jobs called <code>srun</code>. This command is part of the Slurm workload manager and is useful for interactive jobs or for debugging scripts before submitting them via sbatch.

When a user connects to OSC via the command line, they are initially on a 'login' node. As previously mentioned, again, computational jobs should not be executed on the login node directly. As above, jobs can be scheduled to be run using a script. However, they may be times one wants to use a command line interactively, not through a script; for instance, in debugging, testing portions of a script, or installing certain software. In these cases, srun can be used.

An example of an srun request might look like this:

`srun --account=PUOMXXXX --nodes=1 --ntasks=1 --time=02:00:00 --job-name=InteractiveJob --pty bash`

Notice the parameters are similar to when scheduling a script.

Explanation of Flags:

--account=PUOMXXXX: Specifies your project account (replace with your actual project ID).
--nodes=1: Requests one compute node.
--ntasks=1: Specifies one task (essentially one CPU core in this case).
--time=02:00:00: Sets a time limit for the session (2 hours in this example).
--job-name=InteractiveJob: Assigns a name to the job.
--pty bash: Opens an interactive shell session on the compute node.

<img width="673" alt="osc2" src="https://github.com/user-attachments/assets/9649c254-966b-474f-b035-b9dc65d7942f" />

Notice one can tell one is in interactive development mode because the node the user is on has changed from @login, to @p.....


One can also directly run commands or programs without opening an interactive session. For example:

`srun --account=PUOMXXXX --nodes=1 --ntasks=4 --time=01:00:00 my_program`
Monitoring Jobs Started with srun
After starting a job with srun, you can monitor it using the same commands used for sbatch jobs:

`scontrol show job job_id`
`squeue -u your_username`



Help Tickets
============

One important basic usage of OSC is simply the ability to send requests for help through the OSC ticket system. The OSC staff can help with almost any technical or account question request.

If you need to access support from OSC, you can do so through the following options. OSC staff members are typically available Monday through Friday, 9AM to 5PM Eastern:

1. By email at <oschelp@osc.edu>

2. During virtual office hours by signing up for a scheduled slot on the [calendar](https://library.osu.edu/researchcommons/ohio-supercomputer-center).

3. By phone at Toll Free: (800)686-6472

4. Creating a [consulting ticket](https://www.osc.edu/contact/client_support_request) by completing the form shown here.

![OSC_help_ticket](https://github.com/user-attachments/assets/0aa1c963-32c2-4e90-bd07-e98e5196c735)


More advanced guides
============

In addition to navigating directories, downloading/uploading, and performing jobs, in the advanced guide section we provide more <a href="https://github.com/sallers2/public_test/wiki/Other---Advanced-OSC-guides">advanced or specific guides</a> for processes such as:

<p>Installation of software with Conda</p>
<p>Using R with Conda</p>
<p>Additional Misc. OSC Guides</p>
<p>and a Self-quiz to test OSC usage skills</p>