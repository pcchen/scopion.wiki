# Cluster Specification

Hyper-Threading is enabled.

## Nodes

| Hostname    | N Host | Model       | CPU           | RAM           | N CPU | Thread/CPU | N GPU |
| ----------- | ------ | ----------- | ------------- | ------------- | ----- | ---------- | ----- |
| scopion     | 1      | 7047GR-TPRF | E5-2670 v2 @ 2.50GHz | 256 GB | 2 | 20  | None | 
| scopion-0-* | 7      | 7047GR-TPRF | E5-2670 v2 @ 2.50GHz | 256 GB | 2 | 20  | K20Xm-6GB*2 |
| scopion-1-* | 9      | 1028GQ-TR   | E5-2650 v4 @ 2.20GHz | 128 GB | 2 | 24  | K80-12GB*4  |
| scopion-2-* | 6      | 2028GP-TR   | E5-2683 v3 @ 2.00GHz | 256 GB | 2 | 28  | P100-16GB*2 |
| scopion-3-* | 6      | 2029GP-TR   | Gold 6238 CPU @ 2.10GHz | 384 GB | 2 | 44  | None |

## Network
| NAME | TYPE  |       DEVICE |
| ----- | ---- |  -------------  |
|public  |   ethernet  |  eno2 |
|cluster  |  ethernet   | eno1 |
|ib0       | infiniband | ib0 |

## Slurm

| Slurm Partition  | Second Header |
| ------------- | ------------- |
| scopion0  | Content Cell  |
| scopion1  | Content Cell  |
| scopion2  | Content Cell  |
| scopion3  | Content Cell  |

* scopion0: scopion001-scopion007
* scopion1: scopion101-scopion109
* scopion2: scopion201-scopion206
* scopion3: scopion301-scopion306

## OpenHPC 
* OpenHPC version2
* CentOs 8.2 upgrade to CentOs8.3

## GPU nvidia driver and cuda 
/usr/local/cuda 