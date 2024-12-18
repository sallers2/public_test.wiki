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




Hardware Information and Cost
============

(Updated October 2024, prices may change)

## Hardware Information

The hardware specs for the different OSC clusters can be found here: <a href="https://www.osc.edu/services/cluster_computing">https://www.osc.edu/services/cluster_computing.</a> Owens and Pitzer clusters run using Red Hat Enterprise linux, so it's a good idea to also check that your desired software works on this Linux distribution. 

## Compute Costs

CPU Cost is determined by the number of 'cores' used, which is affected by the kind of 'node' that is utilized:

Standard CPU core: **$0.014 per hour**
Big Memory Node CPU core: **$0.020 per hour**


A full node on Owens is 28 cores, so:

One full node on Owens = $0.014 x 28 cores/node on Owens = **$0.39 per node per hour**

Note:, as per the official OSC documentation: 'If requesting a single node, then a job is charged for only the cores/processors requested. However, when requesting multiple nodes the job is charged for each entire node regardless of the number of cores/processors requested.'

This means, if you reserve 1 node, but specify to only use 1 core on that node, you will only be charged for 1 core per hour. However, if you reserve 2 nodes, for example, on owens, even if you specify to only use 1 cores per node, (2 cores total), you will still be charged for the max amount of cores in those nodes; i.e., be charged for 56 cores per hour. 


## GPU Cost

**$0.45 per GPU per hour**

Note GPUS are limited:
Owens Cluster (*Limited to 1 GPU per node)
Pitzer Cluster (*Limited to 2 GPUs per node)
Pitzer Expansion Cluster (*2 or 4 GPUs per node)


Note: this GPU cost per hour is added to the core cost per hour.

## Memory Cost

Each core has a certain amount of memory allocated to it, and is included in core per hour cost. However, allocating additional memory above what is granted by the amount of cores, will result in increased charges proportional to how much cores would normally be required to allocate this amount of additional memory. As per the official documentation:

"Each processor has a default amount of memory paired along with it, which differs by cluster. When requesting a specifc amount of memory that doesn't correlate with the default pairing, the charging uses an algorithm to determine if the effective cores should be used.

The value for effective cores will be used in place of the actual cores used if and only if it is larger than the explicit number of cores requested.

effective cores = memory / memory per core
e.g.

A job that requests  nodes=1:ppn=3  will still be charged for 3 cores of usage.

However, a job that requests  nodes=1:ppn=1,mem=12GB, where the default memory allocated per core is 4GB, then the job will be charged for 3 cores worth of usage.

effective cores = 12GB / (4GB/core) = 3 core"

## Storage Costs

**8/TB/month**; can be increased or decreased in 0.5TB increments at any time
Because the cost is per requested space, not just space utilized, it is recommended to request the minimum required at a given time.
Includes Protected Data Service (HIPAA)

## Increasing or Decreasing Storage Capacity  
  
-Click on request storage change  
-Input the total storage space required (i.e., if 1TB and want 2TB, you need to enter 2TB in the box)
-OSC typically updates this quickly (within 24hrs) 

![storage](https://github.com/user-attachments/assets/5bc4cbf2-cc99-424b-9b96-5fc2fa829fdb)
