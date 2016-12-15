#Agilean Kanban安装指南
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

	➜  ~ cd /opt/kafka_2.11-0.10.0.0/
	➜  ~ nohup bin/kafka-server-start.sh config/server.properties &

>开启topic

	➜  ~ bin/kafka-topics.sh --describe --zookeeper localhost:2181 --topic kanban.stream

	➜  ~ bin/kafka-topics.sh --describe --zookeeper localhost:2181 --topic kanban.resource
  	
 ***
 
 **初始化统计服务数据库**
 
 >初始化Mysql数据库：
 
 >* Database:kanban
 >* username:root
 >* password:dev
 
~~~
CREATE TABLE `kb_event` (
  `id` char(36) DEFAULT NULL,
  `board_id` char(36) DEFAULT NULL,
  `stream_id` char(36) DEFAULT NULL,
  `unit_id` char(36) DEFAULT NULL,
  `step_id` char(36) DEFAULT NULL,
  `from_status_id` char(36) DEFAULT NULL,
  `to_status_id` char(36) DEFAULT NULL,
  `event_type` smallint(6) DEFAULT NULL,
  `event_dttm` timestamp NULL DEFAULT CURRENT_TIMESTAMP,
  `canceled` tinyint(1) DEFAULT '0',
  `abandon` tinyint(1) DEFAULT '0'
) ENGINE=MyISAM DEFAULT CHARSET=utf8;

CREATE TABLE `kb_unit` (
  `board_id` char(36) DEFAULT NULL,
  `stream_id` char(36) DEFAULT NULL,
  `unit_id` char(36) DEFAULT NULL,
  `lead_time` smallint(6) DEFAULT NULL,
  `create_dttm` timestamp NULL DEFAULT NULL,
  `start_dttm` timestamp NULL DEFAULT NULL,
  `end_dttm` timestamp NULL DEFAULT NULL
) ENGINE=MyISAM DEFAULT CHARSET=utf8;


CREATE TABLE `kb_res_event` (
  `id` char(36) DEFAULT NULL,
  `board_id` char(36) DEFAULT NULL,
  `stream_id` char(36) DEFAULT NULL,
  `unit_id` char(36) DEFAULT NULL,
  `step_id` char(36) DEFAULT NULL,
  `status_id` char(36) DEFAULT NULL,
  `resource` varchar(200) DEFAULT NULL,
  `event_type` smallint(6) DEFAULT NULL,
  `event_dttm` timestamp NULL DEFAULT CURRENT_TIMESTAMP,
  `canceled` tinyint(1) DEFAULT '0',
  `abandon` tinyint(1) DEFAULT '0'
) ENGINE=MyISAM DEFAULT CHARSET=utf8;


CREATE TABLE `kb_work` (
  `board_id` char(36) DEFAULT NULL,
  `stream_id` char(36) DEFAULT NULL,
  `unit_id` char(36) DEFAULT NULL,
  `step_id` char(36) DEFAULT NULL,
  `status_id` char(36) DEFAULT NULL,
  `resource` varchar(200) DEFAULT NULL,
  `work_date` date DEFAULT NULL,
  `start_dttm` timestamp NULL DEFAULT NULL,
  `end_dttm` timestamp NULL DEFAULT NULL,
  `canceled` tinyint(1) DEFAULT '0',
  `abandon` tinyint(1) DEFAULT '0'
) ENGINE=MyISAM DEFAULT CHARSET=utf8;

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