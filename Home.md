# Scopion Cluster

Welcome to the Scopion cluster.

## Latest News
* 2021/11/18: user ``test`` is added.
* 2021/09/03: cmake-3.21.2 is installed under `/usr/local`.

## Getting started and important information
* [[Connect to the cluster|Cluster-Login]]
* [[Spec|Cluster-Specification]] of the cluster

## Admin
* [[Admin]]

## OpenHPC
* [[OpenHPC site | http://www.openhpc.community/]]
* [[OpenHPC github repository | https://github.com/openhpc/ohpc]]


### module overview
````
------------------------------------------ /opt/ohpc/pub/moduledeps/gnu9 -------------------------------------------
mpich (1)   openmpi4 (1)

-------------------------------------------- /opt/ohpc/pub/modulefiles ---------------------------------------------
gnu9 (1)   libfabric (1)   ohpc (1)   os (1)   pmix (1)   prun (1)   ucx (1)
````

## NFC
* /home
* /opt
* /apps

## Software
* gcc-8.3

## MPI Stacks

|           | Ethernet (TCP) | InfiniBand |
|-----------| -------------- | ---------- |
| mpich(ofi)|     V          |      V     |
| openmpi4(ofi,ucx) |     V          |      V     |

* openmpi4-gnu9-ohpc-4.0.5-4.1.ohpc.2.1.x86_64

### MPI default development environment

## OpenHPC pre-packaged 3rd Party Libraries and Tools
Following OpenHPC pre-packaged 3rd party libraries are installed
* 

## Cuda
* cuda-11.0 is installed.

## [[SLURM]]

The configuration file is located at ``/etc/slurm/slurm.conf``

* "NodeName" reflects the compute nodes names with their respective capabilities defined. 
* "Sockets" defines the number of sockets in a compute node. 
* "CoresPerSocket" defines the number of CPU cores per socket. 
* "ThreadsPerCore" defines the number of threads that can be executed in parallel on a core. 
* "PartitionName" defines the Slurm partitions, or queues, that compute names are assigned to and which users can use to access the resources; the name of the partition will be visible to the user.
* "Nodes" defines the compute nodes that belong to a given partition. 
* "Default" defines which partition is the default partition, i.e. the partition that is used when a user doesn’t explicitly specify a partition.

SLURM server hostname
````
ControlMachine=scopion
````

Server CPU and core parameters.
````
NodeName=scopion001 Sockets=2 Gres=gpu:3 CoresPerSocket=10 ThreadsPerCore=2 State=UNKNOWN
NodeName=scopion0[02-08] Sockets=2 Gres=gpu:2 CoresPerSocket=10 ThreadsPerCore=2 State=UNKNOWN
NodeName=scopion1[01-02,04] Sockets=2 Gres=gpu:4 CoresPerSocket=12 ThreadsPerCore=2 State=UNKNOWN
NodeName=scopion1[03,05-09] Sockets=2 CoresPerSocket=12 ThreadsPerCore=2 State=UNKNOWN
NodeName=scopion2[01-06] Sockets=2 Gres=gpu:2 CoresPerSocket=14 ThreadsPerCore=2 State=UNKNOWN
NodeName=scopion301 Sockets=2 Gres=gpu:3 CoresPerSocket=22 ThreadsPerCore=2 State=UNKNOWN
NodeName=scopion3[02-06] Sockets=2 CoresPerSocket=22 ThreadsPerCore=2 State=UNKNOWN
````

Partition information
````
PartitionName=scopion0 Nodes=scopion0[01-08] Default=YES State=UP Oversubscribe=EXCLUSIVE
PartitionName=scopion1 Nodes=scopion1[01-09] Default=YES State=UP Oversubscribe=EXCLUSIVE
PartitionName=scopion2 Nodes=scopion2[01-06] Default=YES State=UP Oversubscribe=EXCLUSIVE
PartitionName=scopion3 Nodes=scopion3[01-06] Default=YES State=UP Oversubscribe=EXCLUSIVE
PartitionName=gpu0 Nodes=scopion0[01-08] Default=YES State=UP Oversubscribe=EXCLUSIVE
PartitionName=gpu1 Nodes=scopion1[01-02,04] Default=YES State=UP Oversubscribe=EXCLUSIVE
PartitionName=gpu2 Nodes=scopion2[01-06] Default=YES State=UP Oversubscribe=EXCLUSIVE
PartitionName=gpu3 Nodes=scopion301 Default=YES State=UP Oversubscribe=EXCLUSIVE
````

````
SelectType=select/cons_tres
````

## Singularity
* [[Singularity tutorial|Singularity-tutorial]]


## Links
* [[台灣杉二號 (命令列介面)-Slurm指令|https://man.twcc.ai/@twccdocs/B15nJXe-B#6-Slurm指令]]