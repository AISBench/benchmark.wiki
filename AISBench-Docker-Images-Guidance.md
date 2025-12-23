# English Version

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

docker run --name my_container -it -d --net=host \
 -w /benchmark \
 --ipc=host \
 -v /data/datasets:/datasets
```
执行`docker ps`可以看到刚才创建的容器正在执行。

## 进入docker容器中使用AISBench测评工具

