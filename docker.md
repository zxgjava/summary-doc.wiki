# Docker实践之路
## 1、Docker简介
Docker 项目的目标是实现轻量级的操作系统虚拟化解决方案。 Docker 的基础是 Linux 容器（LXC）等技术。

在 LXC 的基础上 Docker 进行了进一步的封装，让用户不需要去关心容器的管理，使得操作更为简便。用户操作 Docker 的容器就像操作一个快速轻量级的虚拟机一样简单。

Docker 和传统虚拟化方式的不同之处，可见容器是在操作系统层面上实现虚拟化，直接复用本地主机的操作系统，而传统方式则是在硬件层面实现

**Docker的优势**

* 更快速的交付和部署

>对开发和运维（devop）人员来说，最希望的就是一次创建或配置，可以在任意地方正常运行。

>开发者可以使用一个标准的镜像来构建一套开发容器，开发完成之后，运维人员可以直接使用这个容器来部署代码。 Docker 可以快速创建容器，快速迭代应用程序，并让整个过程全程可见，使团队中的其他成员更容易理解应用程序是如何创建和工作的。 Docker 容器很轻很快！容器的启动时间是秒级的，大量地节约开发、测试、部署的时间。

* 更高效的虚拟化

>Docker 容器的运行不需要额外的 hypervisor 支持，它是内核级的虚拟化，因此可以实现更高的性能和效率。

* 更轻松的迁移和扩展

>Docker 容器几乎可以在任意的平台上运行，包括物理机、虚拟机、公有云、私有云、个人电脑、服务器等。 这种兼容性可以让用户把一个应用程序从一个平台直接迁移到另外一个。

* 更简单的管理

>使用 Docker，只需要小小的修改，就可以替代以往大量的更新工作。所有的修改都以增量的方式被分发和更新，从而实现自动化并且高效的管理。

* 对比传统虚拟机总结

特性		|容器		|虚拟机
----------|---------|------|
启动		|秒级		|分钟级
硬盘使用	|一般为 MB	|一般为 GB
性能		|接近原生	|弱于
系统支持量	|单机支持上千个容器	|一般几十个

***
	
## 2、新建Docker镜像（image）
	基础环境：Coreos + Docker，也可以在linux下安装docker
	案例需求：创建一个Centos7的image，并且安装了Oracle JDK 8和redis
**1、定义Dockerfile**

> Dockerfile 基本的语法是

>* 使用#来注释
>* FROM 指令告诉 Docker 使用哪个镜像作为基础
>* 接着是创建者或维护者的信息
>* RUN开头的指令会在创建中运行，比如安装一个软件包，在这里使用 yum、apt-get 来安装了一些软件

	➜  ~ mkdir agilean
	➜  ~ cd agilean
	➜  ~ touch Dockerfile
	➜  ~ vi Dockerfile
	#可以直接取java-centos，也可以取centos后自己写安装jdk的步骤
	FROM nimmis/java-centos:oracle-8-jdk
	MAINTAINER Walt Zhang <zxgjava@163.com>
	RUN java -version
	#下面开始安装redis，如centos6，可以直接yum install redis
	RUN yum -y install epel-release
	RUN yum clean all && yum makecache
	RUN yum -y install redis
	RUN redis-server -v
	
***

**2、开始Build生成镜像**

	➜  ~ docker build -t="centos7-agilean:v1" .
	➜  ~ docker image   #会显示刚才编译过的镜像
	
***

**3、异常情况一**

>如果在生成镜像的过程中出现了`unauthorized: authentication required`
>需要执行登录一下docker

	➜  ~ docker login
	Login with your Docker ID to push and pull images 	from Docker Hub. If you don't have a Docker ID, head 	over to https://hub.docker.com to create one.
	Username: zxgjava
	Password:
	Login Succeeded

***
**4、异常情况二**
>编译生成的镜像REPOSITORY和TAG都为NONE，这时也不要怕，docker还留有一手，可以编辑REPOSITORY和TAG

	#将一下命令的{image id}替换为真实的Image ID
	➜  ~ docker tag {image id} agilean/centos7-agilean:v1 
***
**5、Push你的镜像到DockerHub**

	➜  ~ docker push agilean/centos7-agilean:v1
	
***
## 3、修改已有镜像
	基础环境：Coreos + Docker，也可以在linux下安装docker
	案例需求：将centos7-agilean:v1取出，在其中安装一些其他的应用并生成新的镜像centos7-agilean:v2
**1、获取镜像**

>从DockerHub或是私有的仓库服务器拉取镜像

	➜  ~ docker pull agilean/centos7-agilean:v1
	
***
	
**2、实例化这个镜像，生成容器**
>实例化镜像，生成一个容器，可以通过`➜  ~ docker ps`来查看正在运行的容器，
>在容器上启动一个 bash 终端，允许用户进行交互，**以便安装一些应用**

	➜  ~ docker run -t -i agilean/centos7-agilean:v1 /bin/bash
	
>其中，-t 选项让Docker分配一个伪终端（pseudo-tty）并绑定到容器的标准输入上， -i 则让容器的标准输入保持打开。
在交互模式下，用户可以通过所创建的终端来输入命令,如：

	walt-coreos agilean # docker run -t -i agilean/centos7-agilean:v1 /bin/bash
	[root@7be1f0b8c247 ~]# ls
	anaconda-ks.cfg  dump.rdb
	[root@7be1f0b8c247 ~]# pwd
	/root
	[root@7be1f0b8c247 ~]#
>这时用户就可以安装自己所需的所有软件和应用
	
***
	
**3、生成新镜像**
>使用 docker commit 命令来提交更新后的副本,生成新的镜像
>将一下命令的{CONTAINER ID}替换为刚刚运行的容器ID

	➜  ~ docker commit -m "Add many apps" -a "Walt Zhang" {CONTAINER ID} agilean/centos7-agilean:v2
>其中，-m 来指定提交的说明信息，跟我们使用的版本控制工具一样；-a 可以指定更新的用户信息；之后是用来创建镜像的容器的 ID；最后指定目标镜像的仓库名和 tag 信息。创建成功后会返回这个镜像的 ID 信息,通过`➜  ~ docker images`查看刚生成的镜像
	
***
	
**4、Push你的镜像到DockerHub**

	➜  ~ docker push agilean/centos7-agilean:v2
	
***
	












