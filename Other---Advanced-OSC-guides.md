The following guide covers a wide variety of topics regarding OSC, once a user has signed up, connected to OSC and has a familiarity of basic usage. 

Topics included in this guide include;

Installation of software with Conda

Using R with Conda

Additional Misc. OSC Guides

and a Self-quiz to test OSC usage skills

Available Software and Using Modules
============

Below we will describe how to install software with Conda. However, OSC already has some software already pre-installed. This list of Installed software can bef ound at the following location:
<a href="https://www.osc.edu/resources/available_software/software_list">https://www.osc.edu/resources/available_software/software_list</a>

To Access these software, one only has to load the 'module' in question.

First, if one wants to search if a specific software is installed, one can use the command 'module spider <Software>'. Where your desired software name replaces <Software>. If the module exists, one can then load that module by typing:

'module load <Software>'.

At this point, the software can then be used as normal. 

![moduleload](https://github.com/user-attachments/assets/24052b79-64ac-4397-ba8c-e9d0ae5f8a8e)

Note that after finding the desired module, such as bowtie2 here, one can either use 'module load bowtie2' to load the latest version, or use 'module load bowtie/version' to get a specific version. Also note that even though the module successfully loaded, no message displayed. To see if the module correctly loaded, we can simply try to run a known bowtie2 command. For instance, notice below that the 'help' command successfully works, indicating the module was successfully loaded.

![run bowtie](https://github.com/user-attachments/assets/e1b08bea-3a07-478b-bd80-96db1e0decd9)



Installing Conda and Software with Conda
============
# Overview

To run Miniconda3 on the OSC platform, 
- You can load the pre-existing module using the command: `module load miniconda3` 

_**OR**_

- You can install it on your user account natively using the step-by-step instructions (1-6) below.
<br>
<br>

### Native install 
- Install Miniconda3 in your OSC user account, and setup a working environment with your pre-installed software:

#### 1. Download the Miniconda installer
`wget https://repo.anaconda.com/miniconda/Miniconda3-py39_4.11.0-Linux-x86_64.sh`

#### 2. Checksum hash verification
`sha256sum Miniconda3-py39_4.11.0-Linux-x86_64.sh`

> The SHA256 hash for this installer should match the following:
4ee9c3aa53329cd7a63b49877c0babb49b19b7e5af29807b793a76bdb1d362b4

 - If it does not match, re-download the installer from step 1 and verify the correct hash in step 2.

#### 3. Miniconda will now be installed in the default home directory
`bash Miniconda3-py39_4.11.0-Linux-x86_64.sh`

 - Continue through the terms documentation by pressing `ENTER`
 - When prompted to accept the license terms, enter `yes`

> Prompt: Miniconda3 will now be installed into this location:
_**/users/Project/username/miniconda3**_

To install within your shared project directory use path:
_**/fs/ess/ProjectID/miniconda3**_

 - Press ENTER to confirm the location

A prompt will pop up asking if you would like the installer to initialize Miniconda3 by running conda init, enter `yes`


#### _**After installing Conda, open terminal in a new window**_

#### 4. Verify Installation
To see if Conda installed correctly, run the command:
`conda --version`

If installed correctly, the Conda version 4.11.0 will be returned:
> conda 4.11.0

#### 5. Update Miniconda
Run the following command to update the Conda installer with any dependency changes:
`conda update conda`
- If prompted to update, enter `yes`

#### 6. Optional: install wget
Get the wget package to retrieve content for software installers
`conda install wget`

<br>

# Install Software within the Conda environment

### a. Create a Conda environment

`conda create -n name_of_environment`

> OPTIONAL: If you already have a Conda software installer file (.yml), you can create an environment using the specific installer file using the command below: 
This step will take some time for all the dependency packages to be downloaded and extracted
- Get the Software installer: `wget /url/to/installer/file.yml`
- Create a Conda environment from the installer file: 
`conda env create -n name_of_environment --file filename.yml`
- Remove installer file to declutter your directory
`rm /url/to/installer/file.yml`

This step will take some time for all the dependency packages to be downloaded and extracted

<br>

### b. Activate the Conda environment and add additional software/packages
>NOTE: Environment must be activated before installing additional software 

`source activate name_of_environment`

_**Optional Package Install:**_
- **Whatshap Package:**
> First enable the “bioconda” and “conda-forge” channels
> * `conda config --add channels defaults`
> * `conda config --add channels bioconda`
> * `conda config --add channels conda-forge`

> `conda install whatshap nomkl`
When prompted to proceed, type 'yes'
<br>

- **Shapeit4:** 
> `conda install shapeit4` THEN update to latest: `conda update shapeit4`

<br>

### c. Test Conda activation
`software_name --help` OR List all software installed in active environment: `conda list`

### d. Deactivate environment
 - To deactivate an active Conda environment, and return to the base environment, or activate a different Conda environmnent, run the following command: <br>
`conda deactivate`
<br>

# Use Conda Environment within a Slurm Submission

Within your bash file, after your #Sbatch commands, call miniconda3 and your conda environment by including the following commands:

- `module load miniconda3`
- `source activate conda-environment-name`




![OSC](https://www.osc.edu/sites/default/themes/contrib/osc/logo.svg)


Software for downloading/uploading
============
Different software are available to use for downloading and uploading to OSC. These include popular choices like fileduck, or filezilla, or using OSC's OnDemand.

We will briefly cover using these software.

## Fileduck

First, one needs to navigate to the Cyberduck webbpage, and download and install the appropriate version for your operating system (windows or mac) on your local PC or server.

Next, launch Cyberduck and click on Open Connection to add a new connection. Select SFTP (SSH File Transfer Protocol) from the dropdown menu.

Then, configure the connection settings to access your OSC account:

Server: Enter osc.edu (or the specific login node provided by OSC if applicable).
Port: Use 22, which is standard for SFTP.
Username: Enter your OSC username.
Click Connect and enter your OSC password when prompted.
If you get a prompt about the server’s SSH key, check the option to Always trust for future connections.

For easy access in the future, save this connection as a bookmark by selecting Bookmark > New Bookmark and naming it something memorable like “OSC Connection.”

Downloading and uploading once logged in is fairly straightforward. One just needs to navigate to the OSC directory where you want to upload/download files, such as fs/project/projectID, fs/scratch, or any directory you have access to. One can then drag and drop or select files to upload or download. You will see a progress bar for each file being uploaded at the bottom of the window. When complete, the files will appear in your specified OSC directory.


## Filezilla

Filezilla usage is similar to cyberduck. One will need to navigate to the official website and download and install filezilla, just as with cyberduck.

Once installed, launch FileZilla and go to File > Site Manager to create a new site connection. Click New Site and name it something like “OSC Connection” to make it easily identifiable. Then configure the connection settings, just as with cyberduck.

Protocol: Select SFTP - SSH File Transfer Protocol to ensure a secure connection.
Host: Type osc.edu (or the specific OSC login node, if provided).
Port: Enter 22, the standard port for SFTP.
Logon Type: Set to Interactive for a login prompt at each connection.
User: Enter your OSC username.
Save the Connection Settings:

Click OK to save the site in your Site Manager. This will allow you to quickly connect to OSC in the future.

After setting up the connection, uploading and downloading is fairly straight forward. Connect to the newly configured site by using the site manager and clicking connect.

When prompted, enter your OSC password. You may also receive a prompt about an unknown host key; check “Always trust this host” to avoid future prompts.

In FileZilla, the left pane shows your local computer’s files, while the right pane displays OSC directories.
Use the right pane to navigate to the OSC directory where you want to upload or download files.

Like cyberduck, one can easily drag and drop these files into the appropriate pane to start the download or upload. FileZilla will show the progress of each file transfer in the queue at the bottom of the window. 

## OSC OnDemand

Login to OSC OnDemand:

Open your web browser and navigate to OSC OnDemand.
Enter your OSC username and password to log in. You may need to verify your identity if prompted.
Navigating the File Browser:

Once logged in, go to the Files dropdown menu in the top navigation bar. You’ll see options for various storage areas:
Home Directory ($HOME): A secure location with a 500GB quota.
Project Directory (/fs/project/projectID): Storage allocated to specific projects.
Scratch Directory (/fs/scratch): Temporary storage without a quota, purged after 180 days of inactivity.
Select the desired directory to open a file browser for that location.
Uploading Files
Choose a Directory:

Navigate to the directory where you want to upload files, such as your project or scratch directory.
Upload Files:

In the directory view, click the Upload button at the top of the file browser.
Select files from your computer to upload. You can select multiple files to upload simultaneously.
Monitor Upload Progress:

A progress bar will appear showing the upload status. Once complete, your files will be available in the chosen OSC directory.
Downloading Files
Select Files to Download:

In the file browser, navigate to the directory containing the files you wish to download.
Select the files or folders you want to download by clicking on them. To download multiple files, you can hold the Ctrl (Windows) or Cmd (Mac) key while selecting.
Download Selected Files:

With files selected, click the Download button. For multiple files, OSC OnDemand will create a compressed (ZIP) file containing your selections.
Choose a location on your local machine to save the download.
Moving and Organizing Files within OSC
Copying or Moving Files:

In the file browser, select the files or folders you want to move or copy.
Use the Copy or Move buttons to transfer files to another directory within OSC.
Choose the destination directory when prompted, and confirm the action. This feature is useful for organizing files by workflow or moving completed data to project storage.
Creating Directories:

To keep your data organized, you may want to create directories for different stages of your project (e.g., raw_data, analysis_results, etc.).
Navigate to the desired parent directory and click New Dir at the top of the file browser.
Enter a name for the new directory and click Create.
Deleting Files:

Select files or folders you wish to delete, then click Delete.
Confirm the deletion when prompted. This action is helpful for freeing up storage in directories like Scratch.
Additional Tips for Using OSC OnDemand for File Management
Use Home for Persistent Data: The home directory is backed up and isn’t purged, making it ideal for storing scripts, software, or configurations.
Leverage Project Storage for Long-Term Data: Use your project directory for data that needs to be stored long-term but can be shared across your team.
Scratch for Temporary Storage: Store large, temporary files here, but remember the 180-day purge policy for unused files.
Compress Large Files: For large data files, compress them before downloading or uploading to reduce transfer time.


R and RStudio
============
R is a language designed for statistical computing and graphics. The home page for R is at https://www.r-project.org. Currently OSC clusters have multiple versions of R pre-installed.

**Useful Resources:**

* [Quick-R](https://www.statmethods.net/interface/help.html) by DataCamp is a useful starting place

* [Efficient R Programming](https://csgillespie.github.io/efficientR/) - O'Reilly book online version

<br>

**The current default version of R available on OSC systems:**

| Versions          	| Owens 	| Pitzer 	|
|-------------------	|:-----:	|:------:	|
| R/3.5.0           	|   X   	|        	|
| R/3.5.0-intel18  	|   X *   	|        	|
| R/3.6.0-gnu7.3    	|   X   	|    X   	|
| R/3.6.1-gnu9.1    	|   X   	|        	|
| R/3.6.3-gnu9.1    	|   X   	|    X   	|
| R/4.0.2-gnu9.1    	|   X   	|    X   	|
| R/4.1.0-gnu9.1    	|   X   	|    X   	|
| R/3.5.1-intel18 	|       	|    X *  	|



To see which packages you have installed, run the following command: `ls -ld /users/<ProjectID>/<UserID>/R/x86_64-pc-linux-gnu-library/*/*`

To view available modules, use: `module avail R` or use `module spider R/version` to show how to load the module for a given machine. Feel free to contact [OSC Help](oschelp@osc.edu) if you need other versions for your work.

## Terminal Access

To load your terminal environment for R, use the following command:
`module load R/version`

Example: `module load R/3.5.0`

Once your terminal environment is configured, you can start using the software by typing: `R`

>Running R interactively on a login node for extended computations is not recommended and may violate OSC usage policy. Users can either request compute nodes to run R interactively or run R in batch.

## Interactive R

To run R though an interactive terminal session, request the following resources using the command: 

`sinteractive -A <projectID> -N 1 -n 10 -t 01:00:00`

When the resources are ready, launch the R module:
`module load R/3.5.0`
`R`

## Batch Usage

To submit an R job script to the scheduler, create a batch script to request resources as follows:

<img src="R_slurm.png")

## RStudio Server

RStudio is an integrated development environment (IDE) for R. It includes a console, syntax-highlighting editor that supports direct code execution, as well as tools for plotting, history, debugging and workspace management. To access an RStudio session and request computing resources, use the following steps:

* 1: Log on to https://ondemand.osc.edu. Please see the [OnDemand Guide](https://www.osc.edu/resources/online_portals/ondemand) for instructions on how to use this service.

* 2: Click on the Interactive Apps dropdown menu from the header and select RStudio Server
* 3: Request resources using the pre-filled options to select cluster, R version, ProjectID, walltime, node type, and cores.

* 3: Click the blue Launch button to start the Rstudio App session




Step 1 - Self-Guided Training
============

This documentation is to help new users get onboarded with compute clusters at Ohio Supercomputing Center.
<br/>

**OSC**
* [Introduction to OSC Webinar Recording](https://vimeo.com/502772400) and [Powerpoint](https://github.com/umaine-research/OSC_Training/blob/main/images/Intro_OSC_virtual_072021.pdf)
* [Introduction to OnDemand](https://youtu.be/DfK7CppI-IU)
* [OSC Login Environment](https://www.osc.edu/supercomputing/login-environment-at-osc)


**Linux**
* [Introduction to Linux](https://www.osc.edu/content/batch-tutorial)
* [Command Line Fundamentals](https://www.osc.edu/content/linux-command-line-fundamentals)
* [Linux Shortcuts](https://www.osc.edu/documentation/tutorials/unix-basics/unix-shortcuts)

**Supercomputing**
* [File System Overview](https://www.osc.edu/supercomputing/storage-environment-at-osc/available-file-systems)
* [Job Submission](https://www.osc.edu/supercomputing/batch-processing-at-osc/job-scripts)
* [Supercomputing FAQs](https://www.osc.edu/resources/getting_started/supercomputing_faq)


<br>

Step 2 - Onboarding Quiz
============
Please complete the short quiz covering the introductory materials above. The quiz should only take you about 10 minutes to complete, although there is no time limit and multiple attempts are allowed.

* [Onboarding Quiz](https://forms.gle/bvKvYfsVeSure7w1A) 
<br>
<br>

> If you have any questions about any of the material covered on the quiz, or would like further clarification on any of the content, please reach out to [Laura Jackson](laura.jackson@maine.edu).

<br>


