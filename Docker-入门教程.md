## 一、安装Docker

### 1. Ubuntu Docker安装
#### 系统要求
- Ubuntu: 16.04 amd64(Xenial LTS)

#### 安装帮助
```batch
# step 1: 安装必要的一些系统工具
sudo apt-get update
# 安装curl时发现依赖版本问题，直接删除相应的版本即可。
sudo apt-get remove -y libcurl3-gnutls
sudo apt-get -y install apt-transport-https ca-certificates curl software-properties-common
# step 2: 安装GPG证书
curl -fsSL http://mirrors.aliyun.com/docker-ce/linux/ubuntu/gpg | sudo apt-key add -
# Step 3: 写入软件源信息
sudo add-apt-repository "deb [arch=amd64] http://mirrors.aliyun.com/docker-ce/linux/ubuntu $(lsb_release -cs) stable"
# Step 4: 更新并安装Docker-CE
sudo apt-get -y update
# 安装docker-ce
sudo apt-get -y install docker-ce
```

### 2. 阿里云镜像加速配置
我们使用Docker的第一步，应该是获取一个官方的镜像，例如mysql、wordpress。由于网络原因，我们下载一个Docker官方的镜像需要很长的时间，甚至下载失败。为此，阿里云容器镜像服务提供了官方的镜像站点，从而加速官方镜像的下载速度。

```batch
# step 1: 申请阿里云镜像加速器。https://cr.console.aliyun.com/cn-hangzhou/mirrors
# step 2: Ubuntu 15.04之后的加速器配置方式有了一些变化。Ubuntu的配置文件的位置
# 在 /etc/systemd/system/docker.service.d/目录下。在这个目录下创建任意的*.conf文件就
# 可以作为配置文件。然后在这个配置文件中添加加速器的配置项，重启Docker就可以了。
sudo mkdir -p /etc/systemd/system/docker.service.d
sudo tee /etc/systemd/system/docker.service.d/mirror.conf <<-'EOF'
[Service]
ExecStart=
ExecStart=/usr/bin/docker daemon -H fd:// --registry-mirror=<your accelerate address>
EOF
sudo systemctl daemon-reload
sudo systemctl restart docker
```

### 3. 基础命令
```batch
# 查看docker.service状态
systemctl status docker.service

# 启动Docker
sudo service docker start
# 或
sudo systemctl start docker

# 重启Docker
sudo service docker restart
# 或
sudo systemctl restart docker
```

### 4. 测试 Docker 是否安装正确
```batch
# 运行hello-world容器
sudo docker run hello-world
# 若能正常输出以下信息，则说明安装成功。
image for hello-world:latest  	
Hello from Docker!
This message shows that your installation appears to be working correctly.
To generate this message, Docker took the following steps:
1. The Docker client contacted the Docker daemon.
2. The Docker daemon pulled the "hello-world" image from the Docker Hub.
(amd64)
3. The Docker daemon created a new container from that image which runs the
executable that produces the output you are currently reading.
4. The Docker daemon streamed that output to the Docker client, which sent it
to your terminal.
To try something more ambitious, you can run an Ubuntu container with:
$ docker run -it ubuntu bash
Share images, automate workflows, and more with a free Docker ID:
https://cloud.docker.com/
For more examples and ideas, visit:
https://docs.docker.com/engine/userguide/
```

## 二、容器的使用
### 1. Docker Hello World
####  普通运行
Docker 允许你在容器内运行应用程序， 使用 docker run 命令来在容器内运行一个应用程序。
输出Hello world
```batch
# 运行容器，并显示Hello world
sudo docker run ubuntu:16.04 /bin/echo "Hello world"
# 成功则显示如下
Hello world
```
各个参数解析：
- **docker**: Docker 的二进制执行文件。
- **run**: 与前面的 docker 组合来运行一个容器。
- **ubuntu:16.04**: 指定要运行的镜像，Docker首先从本地主机上查找镜像是否存在，如果不存在，Docker 就会从镜像仓库 Docker Hub 下载公共镜像。
- **/bin/echo "Hello world"**: 在启动的容器里执行的命令

以上命令完整的意思可以解释为：Docker 以 ubuntu:16.04 镜像创建一个新容器，然后在容器里执行 bin/echo "Hello world"，然后输出结果。

#### 运行交互式的容器
我们通过docker的两个参数 -i -t，让docker运行的容器实现"对话"的能力
```batch
sudo docker run -i -t ubuntu:16.04 /bin/bash
```
各个参数解析：
- **-t**: 在新容器内指定一个伪终端或终端。
- **-i**: 允许你对容器内的标准输入 (STDIN) 进行交互。

此时我们已进入一个 ubuntu:16.04系统的容器
我们尝试在容器中运行命令 cat /proc/version和ls分别查看当前系统的版本信息和当前目录下的文件列表
```batch
# 查看当前系统的版本信息
cat /proc/version
# 显示出版本信息

# 查看当前目录下的文件列表
ls
# 显示当前目录下的文件列表
```
我们可以通过运行exit命令或者使用CTRL+D来退出容器。

#### 启动容器（后台模式）
使用以下命令创建一个以进程方式运行的容器
```bash
docker run -d ubuntu:15.10 /bin/sh -c "while true; do echo hello world; sleep 1; done"
```
各个参数解析：
- **-d**: 以后台模式启动容器。

在输出中，我们没有看到期望的"hello world"，而是一串长字符。这个长字符串叫做容器ID，对每个容器来说都是唯一的，我们可以通过容器ID来查看对应的容器发生了什么。

#### 查看运行的容器
```bash
sudo docker ps
# CONTAINER ID:容器ID
# NAMES:自动分配的容器名称
```

#### 停止容器
```bash
sudo docker stop hello-world
```


## 三、私有仓库搭建
和Mavan的管理一样，Dockers不仅提供了一个中央仓库，同时也允许我们使用registry搭建本地私有仓库。
使用私有仓库有许多优点：
1. 节省网络带宽，针对于每个镜像不用每个人都去中央仓库上面去下载，只需要从私有仓库中下载即可；
2. 提供镜像资源利用，针对于公司内部使用的镜像，推送到本地的私有仓库中，以供公司内部相关人员使用。

### 环境准备
环境：两个装有Docker的Ubuntu虚拟机
虚拟机一：192.168.233.128 用户开发机，称为client
虚拟机二：192.168.233.136 用作私有仓库，称为server

>注：
问题：解决两个虚拟机网络适配器都为NAT模式，其中一台无法上网的情况
原因：其中一个虚拟机是另一个虚拟机整体复制过来的，导致其MAC地址一样。
解决方案：
1、编辑其中一台虚拟机（未运行）的设置选项
2、选择网络适配器，点击“高级”
3、在MAC地址一栏选择生成
4、点击确定即可

### 搭建私有仓库
- 在server下载registry
```bash
sudo docker pull registry
```
- 下载完之后我们通过该镜像启动一个容器。
默认情况下，会将仓库存放于容器内的/tmp/registry目录下，这样如果容器被删除，则存放于容器中的镜像也会丢失，所以我们一般情况下会指定本地一个目录挂载到容器内的/tmp/registry下，如下：
```bash
sudo docker run -d -p 5000:5000 --restart=always -v /opt/registry_data:/tmp/registry --name registry registry
```
可以看到我们启动了一个容器，地址为：192.168.233.136:5000。

- 设置http访问
因为Docker从1.3.X之后，与docker registry交互默认使用的是https，然而此处搭建的私有仓库只提供http服务，所以当与私有仓库交互时就会报上面的错误。为了解决这个问题需要在启动docker server时增加启动参数为默认使用http访问。修改docker启动配置文件
```bash
sudo mkdir -p /etc/docker
sudo tee /etc/docker/daemon.json <<-'EOF'
{
  "registry-mirrors": ["https://skes4aov.mirror.aliyuncs.com"],
  "insecure-registries": ["192.168.233.136:5000"]
}
EOF
sudo systemctl daemon-reload
sudo systemctl restart docker
```
### 操作私有仓库
- 查看仓库
```bash
$ curl http://192.168.233.136:5000/v2/_catalog
{"repositories":["xxx-centos7.5.1804","xxx-centos7.5.1804-v1.0"]}
```
- 查看镜像标签
```bash
$ curl http://192.168.233.136:5000/v2/xxx-centos7.5.1804/tags/list
{"name":"xxx-centos7.5.1804","tags":["1.0"]}
```
- 下载镜像
```bash
$ sudo docker tag youx-centos7.5.1804:1.0 192.168.233.136:5000/youx-centos7.5.1804:1.0
$ sudo docker pull 192.168.233.136:5000/youx-centos7.5.1804:1.0
```
- 上传镜像
```bash
$ sudo docker push 192.168.233.136:5000/youx-centos7.5.1804:1.0
```
- 删除镜像
本地镜像如何删除，正常是不提供删除功能的，所以使用第三方的插件来进行删除
```bash
$ curl https://raw.githubusercontent.com/burnettk/delete-docker-registry-image/master/delete_docker_registry_image.py | sudo tee /usr/local/bin/delete_docker_registry_image >/dev/null
$ sudo chmod a+x /usr/local/bin/delete_docker_registry_image
```
通常需要设置registry存储路径。然后，即可执行删除镜像
```bash
$ delete_docker_registry_image --image 192.168.233.136:5000/youx-centos7.5.1804:1.0
```
 
## 四、定制镜像
我们知道，要创建一个Docker容器，要先有Docker镜像，Docker镜像怎么创建的呢，一般有两种创建方式： 
1. 根据基础镜像，生成新镜像 
2. 使用Dockerfile生成镜像

### 1. 手动修改容器镜像
1. 下载镜像
```bash
$ sudo docker pull ubuntu:16.04
```
2. 启动容器
```bash
$ sudo docker run -it -d --name ubuntu_modify ubuntu:16.04
d72250ecaa5e3e36226a1edd749f494d9f00eddc4143c81ac3565aa4e551791a
```
3. 修改镜像
```bash
$ sudo docker exec -it ubuntu_modify /bin/bash
# touch /test.txt
# exit
$ sudo docker diff d722
A /test.txt
```
4. 创建新镜像
```bash
$ sudo docker commit -a "myname" -m "touch /test.txt" ubuntu_modify 192.168.233.136:5000/ubuntu:test
$ sudo docker images
REPOSITORY                     TAG                 IMAGE ID            CREATED             SIZE
192.168.233.136:5000/ubuntu    test                863a3f18b512        11 seconds ago      116MB
ubuntu                         16.04               4a689991aa24        2 weeks ago         116MB
```
5. 提交到私有仓库
```bash
$ sudo docker push 192.168.233.136:5000/ubuntu:test
$ curl http://192.168.233.136:5000/v2/_catalog
{"repositories":["ubuntu"]}
$ curl http://192.168.233.136:5000/v2/ubuntu/tags/list
{"name":"ubuntu","tags":["test"]}
```

### 2. 利用Dockerfile文件
我的认为它就像ansible的playbook一样。Dockerfile包含创建镜像所需要的全部指令。基于在Dockerfile中的指令，我们可以使用Docker build命令来创建镜像。通过减少镜像和容器的创建过程来简化部署。
1. 创建Dockerfile文件
```bash
$ sudo mkdir -p /opt/docker/dockerfile
$ sudo touch /opt/docker/dockerfile/Dockerfile
$ sudo tee /opt/docker/dockerfile/Dockerfile <<-'EOF'
FROM ubuntu:16.04
MAINTAINER myname, myname@email.com
RUN touch /test.txt \
    && ls
EOF
```
>文件解释：
FROM： 必不可少的命令，从某个镜像作为基。如 FROM <image_name> ，或者 FROM <image_name>:<tag>. 如果不加tag，默认为latest。先从本地镜像仓库去搜索基镜像，如过本地没有，在去网上docker registry去寻找。
MAINTAINER：标明该Dockerfile作者及联系方式，可忽略不写
RUN：建立新的镜像时，可以执行在系统里的命令，如安装特定的软件以及设置环境变量。
ENV：设置系统环境变量（注意：写在/etc/profile里的命令在dockerfile这里会不生效，所以为改成ENV的方式）
EXPOSE：开放容器内的端口，但不和宿主机进行映射。方便在宿主机上进行开发测试。（如需映射到宿主机端口，可在运行容器时使用 -p host_port:container_port）
CMD：设置执行的命令，经常用于容器启动时指定的某个操作。如执行自定义脚本服务，或者是执行系统命令。CMD 只能存在一条，如在Dockerfile中有多条CMD的话，只有最后一条CMD生效！
2. 创建镜像
```bash
$ sudo docker build -f /opt/docker/dockerfile/Dockerfile -t 192.168.233.136:5000/ubuntu:test2 /opt/docker/dockerfile
$ sudo docker images
REPOSITORY                     TAG                 IMAGE ID            CREATED             SIZE
192.168.233.136:5000/ubuntu    test2               a25db59b1d52        23 seconds ago      116MB
192.168.233.136:5000/ubuntu    test                863a3f18b512        11 seconds ago      116MB
ubuntu                         16.04               4a689991aa24        2 weeks ago         116MB
```
3. 提交到私有仓库
```bash
$ sudo docker push 192.168.233.136:5000/ubuntu:test2
$ curl http://192.168.233.136:5000/v2/_catalog
{"repositories":["ubuntu"]}
$ curl http://192.168.233.136:5000/v2/ubuntu/tags/list
{"name":"ubuntu","tags":["test", "test2"]}
```