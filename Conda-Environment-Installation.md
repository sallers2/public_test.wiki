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
