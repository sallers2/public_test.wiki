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

Users can upload and download files between OSC and other servers or personal computers in various ways. Below is one common way to upload or download files between OSC and a server/computer, once the user is logged into the OSC SSH of a cluster. 

Reminder: When uploading to OSC, remember that directories are important. Your home directory only has a small storage limit, and the scratch directory regularly has all uploaded content 'purged', or, deleted. Generally, you want to upload and store your files in your project directory. To do this you will need to know your project number.
 
Once you're logged into OSC via SSH, you might need to upload files to or download files from your project directory. Below, we’ll walk through how to navigate to your project directory, upload files from your local machine to OSC, and download files from OSC to your local machine.

For this example, we will be uploading and downloading to a project directory:

First, we need to know the project ID e.g., (PUOM0003). If unsure, this information can be found in your OSC user dashboard or by contacting your project PI.

Next, use this ID to change directory to the location within the project directory wherein you want to upload or download files. E.g navigating to the parent directory for your project would be;

`cd /fs/project/PUOMXXXX`
(Replace XXXX with your actual project number)

You can verify that you’re in the correct directory by typing:

`pwd`
This should return the path of the current directory, e.g., /fs/project/PUOM0003.

If you had created a folder in your project directory that you wanted to download or upload to, you would navigate to that folder.
e.g., 

`cd /fs/project/PUOMXXXX/Fastq_Files/`

Once in the right directory, one can upload files by using the 'scp' command. Here, the first parameter is the local file to be uploaded, and the second directory is the directory to upload the file to, prefixed by your username. Note; that one can put the absolute directory here, or, if one is already in the desired directory, one can replace the second parameter with username@osc.edu:./

`scp /path/to/local/file username@osc.edu:/fs/project/PUOMXXXX/destination_folder/`
Replace /path/to/local/file with the path to the file on your local machine.
Replace username with your OSC username.
Replace XXXX with your project number.
Replace destination_folder with the folder in your project directory where you'd like to place the file.
Example:

If you want to upload a file called data.csv to your PUOM0003 project folder, the command would be:

bash
Copy code
scp /Users/myusername/Documents/data.csv myusername@osc.edu:/fs/project/PUOM0003/
2. Upload a Directory
To upload an entire folder from your local machine to OSC, use the -r option to copy the folder recursively:

bash
Copy code
scp -r /path/to/local/folder username@osc.edu:/fs/project/PUOMXXXX/destination_folder/
For example, to upload a folder called experiment_data:

bash
Copy code
scp -r /Users/myusername/Documents/experiment_data myusername@osc.edu:/fs/project/PUOM0003/
Downloading Files from OSC
Similarly, to download files from OSC to your local machine, you'll also use the scp command.

1. Download a Single File
In a terminal on your local machine, use the following format:

bash
Copy code
scp username@osc.edu:/fs/project/PUOMXXXX/path/to/file /path/to/local/destination/
Replace username with your OSC username.
Replace XXXX with your project number.
Replace /path/to/file with the location of the file you wish to download from OSC.
Replace /path/to/local/destination with the destination folder on your local machine.
Example:

To download a file called results.txt from your project folder to your local Documents directory, use:

bash
Copy code
scp myusername@osc.edu:/fs/project/PUOM0003/results.txt /Users/myusername/Documents/
2. Download a Directory
To download an entire folder from OSC, use the -r option to copy the folder recursively:

bash
Copy code
scp -r username@osc.edu:/fs/project/PUOMXXXX/path/to/folder /path/to/local/destination/
For example, to download a folder called simulation_results to your local Documents folder:

bash
Copy code
scp -r myusername@osc.edu:/fs/project/PUOM0003/simulation_results /Users/myusername/Documents/
Additional Tips:
Check Transfer Progress: While uploading or downloading large files, you can monitor the progress in the terminal as it shows the percentage completed, file size, and transfer rate.

Transfer Multiple Files: You can transfer multiple files by listing them with a space between file names, like this:

bash
Copy code
scp file1 file2 file3 username@osc.edu:/fs/project/PUOMXXXX/
Transfer Files with Wildcards: To transfer multiple files that follow a pattern, use wildcards:

bash
Copy code
scp *.txt username@osc.edu:/fs/project/PUOMXXXX/
Now you know how to upload and download files to and from OSC, as well as how to navigate to your project directory. For more in-depth details about file management on OSC, visit the File Management at OSC Documentation.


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
#SBATCH --gpus-per-node=1     <----- Where the amount of nodes is GPUs requested. Look at pricing and specs section for more info  

To set a GPU compute mode, add the following to the GPU specification when using the `srun` command: `srun --gpu_cmode=exclusive`

Once you have your slurm script, say its name 'slurm_sript.sh', you can then send the job to the scheduler by using sbatch, pointing to its location. So:

sbatch path/to/slurmm_script.sh

Where, 'path/to/' is replaced by the actual directory path to your script file. After submitting, your job will also be given a job id.

Once the job is submitted, one can check on the progress of the job by typing:

scontrol show job job_id     (replacing job_id) with the jobs id)

squeue -u your_username     (replacing your_username with your username)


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