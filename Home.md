# Scopion Cluster

Welcome to the Scopion cluster.

## Latest News
* 2021/09/03: cmake-3.21.2 is installed under `/usr/local`.

## Getting started and important information
* [[Connect to the cluster|Cluster-Login]]
* [[Spec|Cluster-Specification]] of the cluster

## Admin
* [[Admin]]

## OpenHPC
* [[OpenHPC site | http://www.openhpc.community/]]
* [[OpenHPC github repository | https://github.com/openhpc/ohpc]]

## NFC
* /home
* /opt
* /apps

## Software
* gcc-8.3

## MPI
|           | Ethernet (TCP) | InfiniBand |
|-----------| -------------- | ---------- |
| mpich(ofi)|     V          |      V     |
| openmpi4(ofi,ucx) |     V          |      V     |

## SLURM

/etc/slurm/slurm.conf

* "NodeName" reflects the compute nodes names with their respective capabilities defined. 
* "Sockets" defines the number of sockets in a compute node. 
* "CoresPerSocket" defines the number of CPU cores per socket. 
* "ThreadsPerCore" defines the number of threads that can be executed in parallel on a core. 
* "PartitionName" defines the Slurm partitions, or queues, that compute names are assigned to and which users can use to access the resources; the name of the partition will be visible to the user.
* "Nodes" defines the compute nodes that belong to a given partition. 
* "Default" defines which partition is the default partition, i.e. the partition that is used when a user doesn’t explicitly specify a partition.

## Singularity
* [[Singularity tutorial|Singularity-tutorial]]


## Links
* [[台灣杉二號 (命令列介面)-Slurm指令|https://man.twcc.ai/@twccdocs/B15nJXe-B#6-Slurm指令]]