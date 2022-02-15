# Scopion Cluster

Welcome to the Scopion cluster.
* [[OS]]
* [[CUDA]]
* OpenHPC adopts the use of [[modules]] (via [Lmod](https://github.com/TACC/Lmod)).
* [[python]] environment.

## 3rd Party Libraries and Tools
* [[PETSc]]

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


## OpenHPC Development Components
### Development tools
````
yum -y install ohpc-autotools[sms]
yum -y install EasyBuild-ohpc[sms]
yum -y install hwloc-ohpc[sms]
yum -y install spack-ohpc[sms]
yum -y install valgrind-ohpc
````
### Compilers
````
yum -y install gnu9-compilers-ohpc
````

### Performance Tools
````
yum -y install ohpc-gnu9-perf-tools
````

### Optional Development Tool Builds
#### Enable Intel oneAPI and install OpenHPC compatibility packages
````
yum -y install intel-oneapi-toolkit-release-ohpc
rpm --import https://yum.repos.intel.com/intel-gpg-keys/GPG-PUB-KEY-INTEL-SW-PRODUCTS.PUB 
yum -y install intel-compilers-devel-ohpc
yum -y install intel-mpi-devel-ohpc
````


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

## [[MPI Stacks]]


## OpenHPC pre-packaged 3rd Party Libraries and Tools
Following OpenHPC pre-packaged 3rd party libraries are installed
* 

## Cuda
* cuda-11.0 is installed.

## [[SLURM]]


## Singularity
* [[Singularity tutorial|Singularity-tutorial]]


## Links
* [[台灣杉二號 (命令列介面)-Slurm指令|https://man.twcc.ai/@twccdocs/B15nJXe-B#6-Slurm指令]]