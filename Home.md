# Welcome to the pg-strom-docker wiki!

## Setup Summarys

- Implement a NVIDIA GPU (Pascal or Later).
- Install the RHEL 8.6, 9.0 or [CUDA Supported OS](https://docs.nvidia.com/cuda/cuda-installation-guide-linux/index.html) & [MOFED Supported OS](https://network.nvidia.com/products/infiniband-drivers/linux/mlnx_ofed/).
- (Option) Install the [MOFED Driver](https://network.nvidia.com/products/infiniband-drivers/linux/mlnx_ofed/). 
- Install the [CUDA](https://developer.nvidia.com/cuda-downloads).
- Install the [Docker Engine](https://docs.docker.com/engine/install/centos/) .
- Install the [NVIDIA Container Toolkit](https://docs.nvidia.com/datacenter/cloud-native/container-toolkit/overview.html).
- Building the PG-Strom Container Image.
- (Option) Setup the NVMe Devices & [PG-Strom Licences](https://heterodb.github.io/pg-strom/install/#heterodb-extra-modules).
- (Option) Download the [MagnumIO GDS Tool](https://github.com/NVIDIA/MagnumIO/blob/main/gds/docker/gds-run-container).
- Trying to run "PG-Strom" in a container.
- Enjoy!

## How to Use the gds-run-container  

```
]# cat gds-env.sh
#!/bin/bash
WORK_DIR=/data
GDS_VOLUME=/opt/nvme/test
IMAGE="mypg15-rocky8:latest"

]# source gds-env.sh 
]# gds-run-container run --gpus=all --enable-mofed --enable-gds \
                      --volume ${GDS_VOLUME}:/opt/data:rw \
                      --workdir ${WORK_DIR} \
                      --name=cont1 -p 5432:5432 \
                      -itd ${IMAGE}
]# gds-run-container exec -it cont1 bash