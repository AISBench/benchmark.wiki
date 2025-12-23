# English Version
## Preparations
Ensure that Docker is installed and deployed on the server environment. If it is not installed, you can consult any AI assistant (e.g., ChatGPT) to learn how to install and deploy Docker in the current server environment.

## Obtain the AISBench Docker Image
The Docker image of the AISBench evaluation tool is released alongside [releases](https://github.com/AISBench/benchmark/releases). Taking the [v3.0-20251219-master](https://github.com/AISBench/benchmark/releases/tag/v3.0-20251219-master) version as an example, the information related to the Docker image is as follows:

| Name | Architecture | Python Version | Offline Resources |
| ---- | ------------ | -------------- | ----------------- |
|[v3.0-20251219-master_aarch64_py_310](https://github.com/orgs/AISBench/packages/container/aisbench_benchmark/617336188?tag=v3.0-20251219-master_aarch64_py_310)|aarch64|3.10| https://aisbench.obs.cn-north-4.myhuaweicloud.com/images/benchmark/github/aisbench_benchmark_v3.0-20251219-master_aarch64_py_310.tar.gz |
|[v3.0-20251219-master_x86_64_py_310](https://github.com/orgs/AISBench/packages/container/aisbench_benchmark/617383194?tag=v3.0-20251219-master_x86_64_py_310)|x86_64|3.10| https://aisbench.obs.cn-north-4.myhuaweicloud.com/images/benchmark/github/ais_bench_benchmark_image_v3.0-20251219-master_x86_64_py_310.tar.gz |

There are two main methods to obtain the Docker image with the tag `v3.0-20251219-master_aarch64_py_310`:
1. Pull the image using the `docker pull` command
```bash
docker pull ghcr.io/aisbench/aisbench_benchmark:v3.0-20251219-master_aarch64_py_310
```

2. Import from the packaged image file
```bash
# Download the packaged Docker image file aisbench_benchmark_v3.0-20251219-master_aarch64_py_310.tar.gz
wget https://aisbench.obs.cn-north-4.myhuaweicloud.com/images/benchmark/github/aisbench_benchmark_v3.0-20251219-master_aarch64_py_310.tar.gz
# Import the image from the packaged file
docker load -i aisbench_benchmark_v3.0-20251219-master_aarch64_py_310.tar.gz
```

## Start a Docker Container Based on the Docker Image
You can start the container by referring to the following command:
```bash
# docker run --name ${your_container_name} -it -d --net=host \
#  -w /benchmark \
#  --ipc=host \
#  -v ${host_dataset_path}:${container_dataset_path}

docker run --name ais_bench_container -it -d --net=host \
 -w /benchmark \
 --ipc=host \
 -v /data/datasets:/datasets

```
Execute `docker ps` and you will see the container just created is running.

## Enter the Docker Container to Use the AISBench Evaluation Tool
Execute the command:
```bash
# docker exec -it ${your_container_name} /bin/bash
docker exec -it ais_bench_container /bin/bash
```
After entering the container, you need to create symbolic links in `/benchmark/ais_bench/datasets` pointing to the datasets in `/datasets` (the folder `/data/datasets` on the physical machine where all datasets are stored). This can be achieved by executing the following command:
```bash
# Batch create symbolic links (for all files/directories under /datasets)
for dir in /datasets/*; do name=$(basename "$dir"); ln -s "$dir" "/benchmark/ais_bench/datasets/$name"; done
```

Navigate to `/benchmark` and execute the following command to verify that the AISBench evaluation tool is available:
```
ais_bench --models vllm_api_stream_chat --datasets synthetic_gen_string --search
```

# 简体中文版本
## 准备工作
确保服务器环境上安装部署好了docker，如果未安装，可以咨询任一一个AI助手（例如ChatGPT）了解如何在当前服务器环境下安装部署docker

## 获取AISBench Docker 镜像
AISBench测评工具的docker 镜像随[release](https://github.com/AISBench/benchmark/releases)发布，以[v3.0-20251219-master](https://github.com/AISBench/benchmark/releases/tag/v3.0-20251219-master)版本为例，和docker镜像相关的信息如下：

| name | arch | python version|offline resources|
| ---- | ---- | ---- | ---- |
|[v3.0-20251219-master_aarch64_py_310](https://github.com/orgs/AISBench/packages/container/aisbench_benchmark/617336188?tag=v3.0-20251219-master_aarch64_py_310)|aarch64|3.10| https://aisbench.obs.cn-north-4.myhuaweicloud.com/images/benchmark/github/aisbench_benchmark_v3.0-20251219-master_aarch64_py_310.tar.gz |
|[v3.0-20251219-master_x86_64_py_310](https://github.com/orgs/AISBench/packages/container/aisbench_benchmark/617383194?tag=v3.0-20251219-master_x86_64_py_310)|x86_64|3.10| https://aisbench.obs.cn-north-4.myhuaweicloud.com/images/benchmark/github/ais_bench_benchmark_image_v3.0-20251219-master_x86_64_py_310.tar.gz |

以tag为`v3.0-20251219-master_aarch64_py_310`的docker 镜像获取主要有两种方式;
1. docker pull 命令拉取
```bash
docker pull ghcr.io/aisbench/aisbench_benchmark:v3.0-20251219-master_aarch64_py_310
```

2. 从镜像打包文件中导入
```bash
# 下载docker镜像打包文件aisbench_benchmark_v3.0-20251219-master_aarch64_py_310.tar.gz
wget https://aisbench.obs.cn-north-4.myhuaweicloud.com/images/benchmark/github/aisbench_benchmark_v3.0-20251219-master_aarch64_py_310.tar.gz
# 从打包文件中导入镜像
docker load -i aisbench_benchmark_v3.0-20251219-master_aarch64_py_310.tar.gz
```

## 基于docker 镜像启动docker 容器
可以参考如下命令启动：
```bash
# docker run --name ${你的容器名称} -it -d --net=host \
#  -w /benchmark \
#  --ipc=host \
#  -v ${宿主机数据集路径}:${容器内数据集路径}
#  ${IMAGE ID} \
#  bash

docker run --name ais_bench_container -it -d --net=host \
 -w /benchmark \
 --ipc=host \
 -v /data/datasets:/datasets \
 42ec5c9f95ae \
 bash
```
执行`docker ps`可以看到刚才创建的容器正在执行。

## 进入docker容器中使用AISBench测评工具
执行命令
```bash
# docker exec -it ${你的容器名称} /bin/bash
docker exec -it ais_bench__container /bin/bash
```
进入容器后，需要在`/benchmark/ais_bench/datasets`内建立软链接，链接到`/datasets`内（物理机上存放所有数据集的文件夹`/data/datasets`）的数据集，可以执行如下命令达成：
```bash
# 批量创建软链接（/datasets 下的所有文件/目录）
for dir in /datasets/*; do name=$(basename "$dir"); ln -s "$dir" "/benchmark/ais_bench/datasets/$name"; done
```

进入 /benchmark，执行如下命令验证AISBench评测工具可用:
```
ais_bench --models vllm_api_stream_chat --datasets synthetic_gen_string --search
```
