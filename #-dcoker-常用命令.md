1 docker-machine env default >> ~/.zshrc 
> 苹果boot2docker 下，用此命令导入docker 环境变量

2 docker run -it -d --name ci -v /Users/likun/Desktop/docker/wobuild419:/bin/wobuild  --net=test -w /root -h DockerDEV index.tenxcloud.com/philo/cienv:2w1 /bin/sh
> -d damon 运行, --name 指定镜像名称, -v 磁盘挂载 -net 指定网络 -w 进入docker以后的目录 -h docker主机名称

3 docker exec -it XXX /bin/bash
>  进入Docker 容器并且在退出的时候不会停止容器，此时PID != 1，attach 进入docker PID == 1

4 docker network connect test bdev
> 连接网络

