![OSC](https://www.osc.edu/sites/default/themes/contrib/osc/logo.svg)

<br>

Overview
============

This documentation is to help new users with tracking project spending and job costs associated with computing at Ohio Supercomputing Center.
<br/>

## Client Portal Tracking

To monitor all personal and shared project usage, login to the [OSC Client Portal](https://my.osc.edu) to view details on project budget, quota, and compute usage.
> To set up project spending budgets, contact ARCSIM (um.arcsim@maine.edu).

## Command-Line Tracking

For project management commands (used to track both personal and shared project accounts),
use the following options:
* Check the full list of projectIDs accessible for a given user: `OSCprojects`

* Check the usage and quota for any given project: `grep -h <userID>` OR
`<projectID> /users/reporting/storage/quota/*_quota.txt`

* Check allocation usage by user within given time frame: `OSCusage -q startdate
enddate -H`

* Check allocation usage of project by hours used: `OSCusage -P <projectID> 2021-
08-01 2021-09-01 -H`

* Check allocation usage of project by dollars used: `OSCusage -P <projectID>
2021-08-01 2021-09-01`




Compute Costs
============

(Updated October 2024, prices may change)

The hardware specs for the different OSC clusters can be found here: <a href="https://www.osc.edu/services/cluster_computing">https://www.osc.edu/services/cluster_computing </a>

CPU Cost is determined by the number of 'cores' used, which is affected by the kind of 'node' that is utilized:

Standard CPU core: **$0.014 per hour**
Big Memory Node CPU core: **$0.020 per hour**


A full node on Owens is 28 cores, so:

One full node on Owens = $0.014 x 28 cores/node on Owens = **$0.39 per node per hour**


GPU Cost is added in addition to the above CPU cost and is:

**$0.45 per GPU per hour**

Note GPUS are limited:
Owens Cluster (*Limited to 1 GPU per node)
Pitzer Cluster (*Limited to 2 GPUs per node)
Pitzer Expansion Cluster (*2 or 4 GPUs per node)


Storage Costs
============

**8/TB/month**; can be increased or decreased in 0.5TB increments at any time
Because the cost is per requested space, not just space utilized, it is recommended to request the minimum required at a given time.
Includes Protected Data Service (HIPAA)

## Computing
To request nodes with a GPU using batch script, add the following attribute: `#SBATCH --gpus-per-node=1`

To set a GPU compute mode, add the following to the GPU specification when using the `srun` command: `srun --gpu_cmode=exclusive`

