---
tags:
  - 运维
---
# Docker-deepin搭建docker环境

## 前言
本来我是想搭建 `gitlab` ,后来综合网上的教程，在 `deepin` 上试了多次，失败.于是转而通过学习 `docker` 来一键部署 `gitlab` .

## 开局暗坑
```shell
wget -q0- https://get.docker.com/ | sh
# deepin由于不是官方认证的stable版本
# 不能直接通过docker脚本安装docker
```

## 解决办法
1. 确保先卸载以前版本
    ```shell
    sudo apt-get remove docker.io docker-engine
    ```
1. 安装秘钥管理相关工具
    ```shell
    sudo apt-get install apt-transport-https ca-certificates curl python-software-properties software-properties-common
    # 提示大意是software-properties-common可以替代被引用的python-software-properties
    # 无关紧要,照字面意思其实可以不要后面的python-software-properties
    ```

1. 下载安装秘钥
    国内源优选 [清华大学开源软件镜像站](https://mirrors.tuna.tsinghua.edu.cn/help/docker-ce/) 或 [中科大开源镜像站](http://mirrors.ustc.edu.cn/)
    ```shell
    curl -fsSL https://mirrors.ustc.edu.cn/docker-ce/linux/debian/gpg | sudo apt-key add -
    # 如下官方源：网络问题，容易被墙
    # curl -fsSL https://download.docker.com/linux/debian/gpg | sudo apt-key add -
    ```

    检查秘钥是否安装成功
    ```shell
    sudo apt-key fingerprint 0EBFCD88
    # 如果成功,会返回pub, uid, sub信息
    ```

1. 添加 `docker` 仓库
    ```shell
    # 编辑 /etc/apt/sources.list 添加如下
    deb [arch=amd64] https://mirrors.ustc.edu.cn/docker-ce/linux/debian stretch stable
    # 如下是官方源:网络问题，容易被墙
    # deb [arch=amd64] https://download.docker.com/linux/debian stretch stable
    ```

1. 更新仓库并安装 `docker-ce`
    ```shell
    sudo apt-get update
    sudo apt-get install docker-ce
    ```
1. 设置国内镜像加速

    ```shell
    # 配置daemon.json:没有的话自己touch一个
    sudo gedit /etc/docker/daemon.json
    # 填入收集的镜像地址
    # 大部分已失效,以下为20260325更新
    {
        "registry-mirrors": [
            "https://docker.xuanyuan.me",
            "https://dockerpull.com",
            "https://docker.1panel.live",
            "https://dockerproxy.cn",
            "https://docker.hpcloud.cloud",
            "https://registry-1.docker.io"
        ],
        "dns": ["1.1.1.1", "8.8.8.8", "223.5.5.5"]
    }
    # 或者使用阿里云镜像
    # 1. 登录阿里云控制台：https://cr.console.aliyun.com/
    # 2. 找到「镜像工具」→「镜像加速器」
    # 3. 复制专属加速器地址（类似 https://xxxx.mirror.aliyuncs.com）
    # 重启
    sudo service docker restart
    # docker desktop如果在代理模式下依然下载镜像很慢的话，可以设置终端代理，然后在终端中中拉取镜像，亲测速度飞快
    ```

1. 常用 `docker` 命令

    ::: details 点我查看代码
    ```shell
    # 启动docker
    systemctl start docker

    # 停止docker
    systemctl stop docker

    # 查看安装的版本信息
    docker version

    # docker的demo项目hello-world
    sudo docker run hello-world

    # 让普通用户也能运行docker:把账号加到docker用户组,重启docker服务,切换身份
    sudo groupadd docker
    sudo gpasswd -a user_name(MuYi086) docker
    newgrp - docker # 将当前用户切换到docker组中
    sudo service docker restart

    # 并不是一劳永逸,首次进入需切换身份
    su root
    su user_name(MuYi086)

    # 如果提示鉴定错误，是由于初次安装未给root设置密码,重新设置即可
    sudo passwd root

    # 列出镜像
    docker images

    # 查找镜像
    docker search python

    # 获取镜像
    docker pull python

    # 删除镜像
    docker rmi python

    # 查看状态
    docker stats
    docker stats --no-stream # 仅一次，不持续刷新

    # 查看指定容器资源占用
    docker stats pageSpy
    docker stats --no-stream pageSpy

    # 列出当前活动容器
    docker ps

    # 列出所有容器
    docker ps -a

    # 创建容器
    docker create nginx:1.12

    # 启动容器
    docker start nginx

    # 创建+启动容器
    docker run -it ubuntu /bin/bash

    # 进入容器
    docker exec -it nginx bash

    # 停止和删除容器
    docker stop nginx
    docker rm nginx

    # 搜索docker hub上的镜像
    docker search ubuntu

    # 管理镜像
    docker inspect ubuntu

    # 查询容器Ip
    docker inspect container_name | grep "IPAddress"

    # 移除容器
    docker rm container_name

    # 删除镜像:该镜像下容器实例必须都已停止
    docker rmi image_name

    # 卸载docker-ce
    apt remove docker-ce
    apt autoremove

    # 容器互联
    # 创建一个 MySQL 容器，将运行我们 Web 应用的容器连接到这个 MySQL 容器上，打通两个容器间的网络，实现它们之间的网络互通
    docker run -d --name mysql -e MYSQL_RANDOM_ROOT_PASSWORD=yes mysql
    docker run -d --name webapp --link mysql webapp:latest

    # 创建bridge网络
    docker network create -d bridge individual

    # 查询新创建的bridge
    docker network ls
    docker network lis

    # 挂载文件到容器: 传递 -v 或 --volume 选项来指定内外挂载的对应目录或文件
    docker run -d --name nginx -v /webapp/html:/usr/share/nginx/html nginx:1.12

    # 挂载临时文件目录
    docker run -d --name webapp --tmpfs /webapp/cache webapp:latest

    # 删除数据卷
    docker volume rm appdata

    # 提交容器更改
    docker commit -m "Configured" webapp

    # 为镜像命名
    docker tag 0bc42f7ff218 webapp:1.0
    docker tag webapp:1.0 webapp:latest

    # 镜像迁移
    docker save webapp:1.0 > webapp-1.0.tar
    docker save -o ./webapp-1.0.tar webapp:1.0

    # 导入镜像
    docker load < webapp-1.0.tar
    docker load -i webapp-1.0.tar

    # 批量迁移
    docker save -o ./images.tar webapp:1.0 nginx:1.12 mysql:5.7

    # 导出和导入容器
    docker export -o ./webapp.tar webapp
    docker import ./webapp.tar webapp:1.0

    ```
    :::

## 错误
```shell
# 如果bash显示如下：其实是用户不在docker组
# permission denied while trying to connect to the Docker daemon socket at unix:///var/run/docker.sock: Post "http://%2Fvar%2Frun%2Fdocker.sock/v1.50/images/create?fromImage=docker.io%2Flibrary%2Fhello-world&tag=latest": dial unix /var/run/docker.sock: connect: permission denied

# 将当前用户加入 docker 组
sudo usermod -aG docker $USER

# 立即生效（不需要重新登录）
newgrp docker

# 验证
docker ps
docker pull hello-world

# 如果还是不行，重启系统：

sudo reboot

# 重启后再次执行：

docker ps
docker pull hello-world

# 查看容器的挂载详情
docker inspect <容器名或ID>
```
::: warning ubuntu24安装docker-ce-cli

``` shell
# 可能遇到如下提示:
# 下列软件包有未满足的依赖关系：
# docker-desktop : 依赖: docker-ce-cli 但无法安装它
# E: 无法修正错误，因为您要求某些软件包保持现状，就是它们破坏了软件包间的依赖关系

# 此时需要参考官方文档:https://docs.docker.com/engine/install/ubuntu/
# 先卸载可能引发冲突的软件包
sudo apt remove $(dpkg --get-selections docker.io docker-compose docker-compose-v2 docker-doc podman-docker containerd runc | cut -f1)

# 设置docker的apt仓库
# Add Docker's official GPG key:
sudo apt update
sudo apt install ca-certificates curl
sudo install -m 0755 -d /etc/apt/keyrings
sudo curl -fsSL https://download.docker.com/linux/ubuntu/gpg -o /etc/apt/keyrings/docker.asc
sudo chmod a+r /etc/apt/keyrings/docker.asc

# Add the repository to Apt sources:
sudo tee /etc/apt/sources.list.d/docker.sources <<EOF
Types: deb
URIs: https://download.docker.com/linux/ubuntu
Suites: $(. /etc/os-release && echo "${UBUNTU_CODENAME:-$VERSION_CODENAME}")
Components: stable
Architectures: $(dpkg --print-architecture)
Signed-By: /etc/apt/keyrings/docker.asc
EOF

sudo apt update

# 安装最新版本
sudo apt install docker-ce docker-ce-cli containerd.io docker-buildx-plugin docker-compose-plugin

# 然后下载并安装docker-desktop: https://docs.docker.com/desktop/setup/install/linux/ubuntu/
sudo apt-get update
sudo apt install ./docker-desktop-amd64.deb

# 验证docker服务
sudo systemctl status docker

# 选择终端代理后pull image会更快，此时不要给desktop配置registry-mirrors
```

:::

## pull失败
```shell
docker pull btpanel/baota:latest
# 如果出现类似
a230d1bb67fa: Downloading  1.398kB
failed commit on ref "unknown-sha256:a230d1bb67fa3c53def770fa9b7a906ed14cc18f79280183fc57c6299e9f1923": commit failed: "unknown-sha256:a230d1bb67fa3c53def770fa9b7a906ed14cc18f79280183fc57c6299e9f1923" failed size validation: 1398 != 1215: failed precondition
# 则可以重启systemd-resolved
sudo systemctl restart systemd-resolved
sudo systemctl restart docker

resolvectl query registry-1.docker.io
docker pull docker.io/btpanel/baota:latest

# 然后按照上面操作修改daemon.json
sudo systemctl daemon-reload
sudo systemctl restart docker

docker pull docker.io/btpanel/baota:latest

# 临时测试前端发布效果的话，可以通过switch host将域名解析到本地
# 同时在创建容器时映射端口段，参考如下示例
docker run -idt \
  -p 80:80 \
  -p 443:443 \
  -p 8888:8888 \
  -p 888:888 \
  -p 9091-9120:9091-9120 \
  --privileged \
  -v /www/wwwroot:/www/wwwroot \
  -v /www/server/data:/www/server/data \
  -v /www/server/panel/vhost:/www/server/panel/vhost \
  -v /www/backup:/www/backup \
  --network=bridge \
  --name baota \
  --restart always \
  meteorkong/baota:7.6.0
```

## 查看错误日志
```shell
# 查看实时日志（包含 error log）
docker logs -f <容器名或ID>

# 只看最近的错误日志（时间倒序）
docker logs --tail 100 <容器名或ID>
```



## 参考
1. [deepin系统下的docker安装](https://www.jianshu.com/p/8200a3a50806)
1. [Deepin下安装Docker](https://www.diandian100.cn/bce2e291.html)
1. [Docker 加速器](http://guide.daocloud.io/dcs/daocloud-9153151.html)
1. [轩辕镜像](https://docker.xuanyuan.me/)
1. [DaoCloud-public-image-mirror](https://github.com/DaoCloud/public-image-mirror)
1. [docker-china-mirror](https://lobehub.com/bg/skills/nemotrain-cursor-agent-docker-china-mirror)
