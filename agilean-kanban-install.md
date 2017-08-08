#VKanban安装指南

##1、环境准备

名称		|版本		|备注
----------|---------|------|
Centos		|6.5		|Linux操作系统
Nginx		|1.4.7		|反向代理
Mysql		|5.5		|存放统计数据
Java		|1.8		|Oracle JDK
Redis		|3.2		|数据
zookeeper	|3.4.9		|动态的集群扩展
kafka		|2.11		|分布式的消息系统



##2、Kanban服务
	微服务架构：Kanban、RBAC、Stat、VAA
	
名称		|端口		|DB			|备注
----------|---------|---------|--------|
Kanban		|8880		|Redis[10]|Kanban主服务
RBAC		|8883		|Redis[3]	|访问控制服务
Stat		|8888		|Mysql		|统计服务
VAA			|8884		|Redis[4]	|VAA服务

##3、注意事项
**启动消息服务**

>启动ZK

	➜  ~ cd /opt/zookeeper-3.4.9/
	➜  ~ bin/zkServer.sh start  
	
>启动kafka服务

	➜  ~ wget -q http://apache.fayea.com/apache-mirror/kafka/0.8.1/kafka_2.11-0.10.0.0.tgz
	➜  ~ tar -xzvf kafka_2.11-0.10.0.0.tgz
	➜  ~ cd /opt/kafka_2.11-0.10.0.0/
	➜  ~ nohup bin/kafka-server-start.sh config/server.properties &

>开启topic

	➜  ~ bin/kafka-topics.sh --describe --zookeeper localhost:2181 --topic kanban.stream
	➜  ~ bin/kafka-topics.sh --describe --zookeeper localhost:2181 --topic kanban.resource
  	
 ***
 
 **初始化统计服务数据库**
 
 >初始化Mysql数据库：
 
 >* Database:kanban
 >* username:kanban
 >* password:kanban
 
~~~
DROP TABLE IF EXISTS `kb_event`;
CREATE TABLE `kb_event` (
  `id` char(36) DEFAULT NULL,
  `board_id` char(36) DEFAULT NULL,
  `stream_id` char(36) DEFAULT NULL,
  `unit_id` char(36) DEFAULT NULL,
  `service_id` char(36) DEFAULT NULL,
  `step_id` char(36) DEFAULT NULL,
  `from_status_id` char(36) DEFAULT NULL,
  `to_status_id` char(36) DEFAULT NULL,
  `event_type` smallint(6) DEFAULT NULL,
  `event_dttm` timestamp NULL DEFAULT CURRENT_TIMESTAMP,
  `canceled` tinyint(1) DEFAULT '0',
  `abandon` tinyint(1) DEFAULT '0'
) ENGINE=MyISAM DEFAULT CHARSET=utf8;

-- ----------------------------
--  Table structure for `kb_res_event`
-- ----------------------------
DROP TABLE IF EXISTS `kb_res_event`;
CREATE TABLE `kb_res_event` (
  `id` char(36) DEFAULT NULL,
  `board_id` char(36) DEFAULT NULL,
  `stream_id` char(36) DEFAULT NULL,
  `unit_id` char(36) DEFAULT NULL,
  `service_id` char(36) DEFAULT NULL,
  `step_id` char(36) DEFAULT NULL,
  `status_id` char(36) DEFAULT NULL,
  `resource` varchar(200) DEFAULT NULL,
  `event_type` smallint(6) DEFAULT NULL,
  `event_dttm` timestamp NULL DEFAULT CURRENT_TIMESTAMP,
  `canceled` tinyint(1) DEFAULT '0',
  `abandon` tinyint(1) DEFAULT '0'
) ENGINE=MyISAM DEFAULT CHARSET=utf8;

-- ----------------------------
--  Table structure for `kb_unit`
-- ----------------------------
DROP TABLE IF EXISTS `kb_unit`;
CREATE TABLE `kb_unit` (
  `board_id` char(36) DEFAULT NULL,
  `stream_id` char(36) DEFAULT NULL,
  `unit_id` char(36) DEFAULT NULL,
  `service_id` char(36) DEFAULT NULL,
  `lead_time` smallint(6) DEFAULT NULL,
  `create_dttm` timestamp NULL DEFAULT NULL,
  `start_dttm` timestamp NULL DEFAULT NULL,
  `end_dttm` timestamp NULL DEFAULT NULL
) ENGINE=MyISAM DEFAULT CHARSET=utf8;

-- ----------------------------
--  Table structure for `kb_work`
-- ----------------------------
DROP TABLE IF EXISTS `kb_work`;
CREATE TABLE `kb_work` (
  `board_id` char(36) DEFAULT NULL,
  `stream_id` char(36) DEFAULT NULL,
  `unit_id` char(36) DEFAULT NULL,
  `service_id` char(36) DEFAULT NULL,
  `step_id` char(36) DEFAULT NULL,
  `status_id` char(36) DEFAULT NULL,
  `resource` varchar(200) DEFAULT NULL,
  `work_date` date DEFAULT NULL,
  `start_dttm` timestamp NULL DEFAULT NULL,
  `end_dttm` timestamp NULL DEFAULT NULL,
  `canceled` tinyint(1) DEFAULT '0',
  `abandon` tinyint(1) DEFAULT '0'
) ENGINE=MyISAM DEFAULT CHARSET=utf8;

SET FOREIGN_KEY_CHECKS = 1;

~~~

***
 
**配置Nginx**
 
 	server {
        listen       80;
        server_name  127.0.0.1;
        proxy_pass_header Server;

        location = / {
                root /home/default/web;
                index index.html;
        }
        location ~* \.(css|js|png|html|eot|svg|ttf|woff|woff2)$ {
                root   /home/default/web;
        }
        location ~ \w+/stats/ {
                proxy_pass http://127.0.0.1:8888;
                proxy_set_header X-Real-IP $remote_addr;
        }
        location ~ \w+/vaa {
                proxy_pass http://127.0.0.1:8884;
                proxy_set_header X-Real-IP $remote_addr;
        }
        location ~ .* {
                proxy_pass http://127.0.0.1:8880;
                proxy_set_header X-Real-IP $remote_addr;
        }
    }
 
 ***
 
 **JDK install**
 	
 ~~~
➜  ~ wget --no-cookies --no-check-certificate --header "Cookie: gpw_e24=http%3A%2F%2Fwww.oracle.com%2F; oraclelicense=accept-securebackup-cookie" "http://download.oracle.com/otn-pub/java/jdk/8u91-b14/jdk-8u91-linux-x64.tar.gz"
➜  ~ tar xzf jdk-8u91-linux-x64.tar.gz
➜  ~ cd jdk1.8.0_91/
➜  ~ alternatives --install /usr/bin/java java /opt/jdk1.8.0_91/bin/java 2
➜  ~ alternatives --config java
➜  ~ java -version
➜  ~ alternatives --install /usr/bin/jar jar /opt/jdk1.8.0_91/bin/jar 2
➜  ~ alternatives --install /usr/bin/javac javac /opt/jdk1.8.0_91/bin/javac 2
➜  ~ alternatives --set jar /opt/jdk1.8.0_91/bin/jar
➜  ~ alternatives --set javac /opt/jdk1.8.0_91/bin/javac
 ~~~
 
 **Mysql Init**
 
 ~~~
➜  ~ mysql -u root -p
➜  ~ CREATE USER 'kanban'@'localhost' IDENTIFIED BY 'kanban';
➜  ~ CREATE DATABASE kanban;
➜  ~ GRANT SELECT,INSERT,UPDATE,DELETE,CREATE,DROP,ALTER,INDEX on kanban.* TO 	'kanban'@'localhost' IDENTIFIED BY 'kanban';
➜  ~ flush privileges;

➜  ~ mysql -u root -p
➜  ~ CREATE USER 'kanban'@'%' IDENTIFIED BY 'kanban';
➜  ~ CREATE DATABASE kanban;
➜  ~ GRANT SELECT,INSERT,UPDATE,DELETE,CREATE,DROP,ALTER,INDEX on kanban.* TO 	'kanban'@'%' IDENTIFIED BY 'kanban';
➜  ~ flush privileges;

➜  ~ mysql -u root -p
➜  ~ CREATE USER 'confluence'@'%' IDENTIFIED BY 'confluence';
➜  ~ CREATE DATABASE confluence;
➜  ~ GRANT SELECT,INSERT,UPDATE,DELETE,CREATE,DROP,ALTER,INDEX on confluence.* TO 	'confluence'@'%' IDENTIFIED BY 'confluence';
➜  ~ flush privileges;
 ~~~
 
 **更新jar配置**
 
 ~~~
➜  ~ /opt/jdk1.8.0_91/bin/jar xvf st.jar application.properties   #取出
➜  ~ /opt/jdk1.8.0_91/bin/jar uvf st.jar application.properties  #更新
 ~~~  
 
 **代理haproxy的配置**
 
 ~~~
➜  ~ rpm -ivh haproxy-1.4.22-3.el6.x86_64.rpm
➜  ~ cd /etc/haproxy/
 ~~~
 
 ~~~
defaults
    mode                    http
    log                     global
    option                  httplog
    option                  dontlognull
    option http-server-close
    option forwardfor       except 127.0.0.0/8
    option                  redispatch
    retries                 3
    timeout http-request    10s
    timeout queue           1m
    timeout connect         10s
    timeout client          1m
    timeout server          1m
    timeout http-keep-alive 10s
    timeout check           10s
    maxconn                 3000
frontend  main *:80
    #acl url_static       path_beg       -i /static /images /javascript /stylesheets
    #acl url_static       path_end       -i .jpg .gif .png .css .js
    
    use_backend mockserver          if { path_beg -i /mockserver-demo }
    use_backend vaa          if { path_beg -i /api/v1/vaa }
    use_backend stats          if { path_sub -i /stats/ }
    default_backend             app

#---------------------------------------------------------------------
# static backend for serving up images, stylesheets and such
#---------------------------------------------------------------------
backend static
    balance     roundrobin
    server      static 127.0.0.1:4331 check

#---------------------------------------------------------------------
# round robin balancing between the various backends
#---------------------------------------------------------------------
backend app
    server  app1 localhost:8880 check
backend vaa
    server  app1 localhost:8884 check
backend stats
    server  app1 localhost:8888 check
backend mockserver
    server  app1 172.27.18.207:8282 check
 ~~~

 ~~~
➜  ~ /etc/init.d/haproxy start
➜  ~ 
➜  ~ 
 ~~~
 
##4、内网安装注意事项
 ~~~
1、mysql配置:统计服务
2、jira实例配置:kanban服务和RBAC服务
3、邮件服务配置：RBAC服务
4、是否发送邮件：RBAC服务
5、ali oos服务配置（头像）：kanban主服务
 ~~~

##5、备份redis和mysql、计划
 
###1）、计划
~~~
crontab -e
0 * * * * /root/db_bak.sh  #每小时的0分执行脚本（分、小时、天、月、年）
0 3 * * * /root/db_bak.sh  #每天的3点0分执行脚本
~~~

###2）、备份脚本
1、mysql_bak.sh

~~~
# /bin/bash
DB_NAME="kanban"
DB_USER="****"
DB_PASS="****"
BIN_DIR="/usr/bin"
BACK_DIR="/data/backdata"
DATE="mysql-`date +'%Y%m%d-%H:%M:%S'`"
LogFile="$BACK_DIR"/mysql_dump.log #日志记录保存的目录
BackNewFile=$DATE.sql

$BIN_DIR/mysqldump --opt --force -u$DB_USER  -p$DB_PASS $DB_NAME > $BACK_DIR/$DATE.sql


echo -----------------------"$(date +"%y-%m-%d %H:%M:%S")"----------------------- >> $LogFile 



echo  createFile:"$BackNewFile" >> $LogFile


#find "/data/backdata/" -cmin +20 -type f -name "*.sql" -print > mysql_deleted.txt
#-ctime表示创建时间，这里表示删除创建时间为多少天之前的文件，也就是结果只保留多少天的数据
find "/data/backdata/" -ctime +20 -type f -name "*.sql" -print > mysql_deleted.txt

echo -e "delete files:\n" >> $LogFile 

#循环删除匹配到的文件
cat mysql_deleted.txt | while read LINE
do
    rm -rf $LINE
    echo $LINE>> $LogFile
done


echo "---------------------------------------------------------------" >> $LogFile
~~~


2、redis_bak.sh

~~~
# /bin/bash
REDIS_DIR="/opt/redis-3.2.0"
BACK_DIR="/data/backdata"
DATE="redis-`date +'%Y%m%d-%H:%M:%S'`"
LogFile="$BACK_DIR"/redis_dump.log #日志记录保存的目录
BackNewFile=$DATE.sql

cd $REDIS_DIR
./src/redis-cli
save
exit
echo ---------"save last key"---------- >> $LogFile

cp dump.rdb $BACK_DIR/$DATE.rdb
echo ---------"$(date +"%y-%m-%d %H:%M:%S")"---------- >> $LogFile 



echo  createFile:"$BackNewFile" >> $LogFile


#find "/data/backdata/" -cmin +20 -type f -name "*.rdb" -print > redis_deleted.txt
#-ctime表示创建时间，这里表示删除创建时间为多少天之前的文件，也就是结果只保留多少天的数据
find "/data/backdata/" -ctime +20 -type f -name "*.rdb" -print > redis_deleted.txt

echo -e "delete files:\n" >> $LogFile 

#循环删除匹配到的文件
cat redis_deleted.txt | while read LINE
do
    rm -rf $LINE
    echo $LINE>> $LogFile
done

echo "-------------------备份完成-----------------" >> $LogFile
~~~

3、db_bak.sh

~~~
# /bin/bash
cd /root
./mysql_bak.sh
./redis_bak.sh
~~~

##6、卡片活动历史
事件			|描述		|
-------------|---------|
开始工作		|记录用户开始工作，生成一条记录|
暂停工作		|更新开始工作时生成的一条记录，结束原因记录为“Paused”|
阻塞			|1、已经开始工作，更新开始工作时生成的一条记录，结束原因记录为“Blocked”；2、未开始工作，生成一条记录|
解除阻塞		|更新阻塞时生成的一条记录，结束原因记录为“Unblocked”|
移动卡片（向后）		|更新开始工作时生成的一条记录，结束原因记录为“Done”|
移动卡片（向前回滚）		|卡片回滚，删除目标列往后的所有事件记录|