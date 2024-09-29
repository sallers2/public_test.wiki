![OSC](imgs/logo.svg)

public test
<a href='index.html'>ref</a>
<a href='https://sallers2.github.io/public_test/index.html'>ref2</a>

[Link Text](../New%20Text%20Document.html)

[Go to the main README](../README.md)



ARCSIM and OSC
============


***********************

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




