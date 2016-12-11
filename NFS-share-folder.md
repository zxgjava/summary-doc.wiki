# NFS协议共享文件夹
## NFS简介
**网络文件系统**（Network File System，NFS），一种使用于分散式文件系统的协议，由升阳公司开发，于1984年向外公布。功能是通过网络让不同的机器、不同的操作系统能够彼此分享个别的数据，让应用程序在客户端通过网络访问位于服务器磁盘中的数据，是在Unix系统间实现磁盘文件共享的一种方法。

**NFS的基本原则**是“容许不同的客户端及服务端通过一组RPC分享相同的文件系统”，它是独立于操作系统，容许不同硬件及操作系统的系统共同进行文件的分享。

**NFS提供了以下的服务**：

* 在目录（directory）中查找文件
* 列出目录中的文件
* 管理目录
* 取得各文件的属性（file attribute）
* 文件的读／写

***
	
	案例需求：将Mac的文件夹通过NFS共享到VM Fusion中的Coreos虚拟机中
## Mac端配置
**配置/etc/exports文件**

>如需要共享的目录为：/Users/zxg/Documents/vm-share
>
>格式说明：[要共享的目录] [共享给客户端IP(选项)] [客户端2 ...

	➜  ~ sudo echo "/Users/zxg/Documents/vm-share -alldirs" >> /etc/exports
	➜  ~ sudo echo "/Users/zxg/Documents/vm-share -alldirs 192.168.31.101(rw)" >> /etc/exports
	
***

**安装NFS服务**
>Mac OS自带了NFS服务，只要启动一下就ok啦；linux系统可能需要自己install

***

**确认NFSD服务开启**

	➜  ~ sudo nfsd enable
	Password:
	The nfsd service is already enabled.
***
**刷新NFSD共享资源**

	➜  ~ sudo nfsd update
***
**显示当前共享的资源**

	➜  ~ showmount -e
	Exports list on localhost:
	/Users/zxg/Documents/vm-share       Everyone
***
## Coreos端配置
>**注意目录中如果用空格需要对空格转义。另外，共享的目录还会涉及权限相关，可以在Finder中先设置好**

>如希望将共享的文件夹挂载到Coreos的/home/core/work/目录下

	➜  ~ sudo mount 192.168.31.129:/Users/zxg/Documents/vm-share /home/core/work/





