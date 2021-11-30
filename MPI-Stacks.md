# MPI Stacks

|           | Ethernet (TCP) | InfiniBand |
|-----------| -------------- | ---------- |
| mpich(ofi)|     V          |      V     |
| openmpi4(ofi,ucx) |     V          |      V     |

* openmpi4-gnu9-ohpc-4.0.5-4.1.ohpc.2.1.x86_64

### MPI default development environment
````
# yum -y install lmod-defaults-gnu9-openmpi4-ohpc
Local Repository                                                                    2.9 MB/s | 3.0 kB     00:00
NOTE: Skipping kernel installation since no NVIDIA driver kernel module package kmod-nvidia-450.51.06-4.18.0-348.2.1 for kernel kernel-4.18.0-348.2.1.el8_5.x86_64 and driver nvidia-driver-3:450.51.06-1.el8.x86_64 could be found
NOTE: Skipping kernel installation since no NVIDIA driver kernel module package kmod-nvidia-450.51.06-4.18.0-348 for kernel kernel-4.18.0-348.el8.x86_64 and driver nvidia-driver-3:450.51.06-1.el8.x86_64 could be found
Package lmod-defaults-gnu9-openmpi4-ohpc-2.0-4.1.ohpc.2.0.noarch is already installed.
Dependencies resolved.
Nothing to do.
Complete!
````