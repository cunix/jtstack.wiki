#Dubbo环境搭建
##1.参考资料
###Dubbo地址：
###Dubbo: https://github.com/alibaba/dubbo
###Dubbox: https://github.com/dangdangdotcom/dubbox
###Dubbox Doc: http://doc.okbase.net/congcong68/archive/112508.html
           http://dubbo.io(官方网站)

###Soft List:
LinuxCentos7
Jdk1.7.0_79
apache-maven-3.3.9
zookeeper-3.4.5

##2.环境搭建
###第一步：在Linux上安装Zookeeper
  Zookeepe作为Dubbo服务的注册中心，Dubbo原先基于数据库的注册中心，没采用Zookeeper，Zookeeper一个分布式的服务框架，是树型的目录服务的数据存储，能做到集群管理数据 ，这里能很好的作为Dubbo服务的注册中心，Dubbo能与Zookeeper做到集群部署，当提供者出现断电等异常停机时，Zookeeper注册中心能自动删除提供者信息，当提供者重启时，能自动恢复注册数据，以及订阅请求。我们先在linux上安装Zookeeper，我们安装最简单的单点，集群比较麻烦。
 
####1.Zookeeper-3.4.6.tar.gz  地址http://www.apache.org/dist/zookeeper/

####2.我们放到Linux下的一个文件夹，然后解压： 
   #tar zxvf zookeeper-3.4.6.tar.gz

####3.然后在对应的zookeeper-3.4.6/conf 下有一个文件zoo_sample.cfg的这个文件里面配置了监听客户端连接的端口等一些信息，Zookeeper 在启动时会找zoo.cfg这个文件作为默认配置文件,所以我们复制一个名称为zoo.cfg的文件，如图所示：
  我们查看一下这个文件的里面的一些配置信息，如图所示：
 
#####clientPort：监听客户端连接的端口。
#####tickTime：基本事件单元，以毫秒为单位。它用来控制心跳和超时，默认情况下最小的会话超时时间为两倍的 tickTime。
 我们可以对配置文件的端口等或者进行高级配置和集群配置例如：maxClientCnxns：限制连接到 ZooKeeper 的客户端的数量等
 
 到这边Zookeeper的安装和配置完成!

###第二步：配置dubbo-admin的管理页面，方便我们管理页面
注意：
####1.	最好自己下载Dubbox源码，然后自己编译
####2.	最好用jdk1.7的版本编译，1.8有问题
####git clone https://github.com/dangdangdotcom/dubbox
####mvn clean install –Dmaven.test.skip(在项目的根目录执行编译)
####找到dubbo-admin-2.8.4.war

####(1)下载dubbo-admin-2.8.4.war包，在Linux的tomcat部署，先把dubbo-admin-2.8.4.war放在tomcat的webapps/ROOT下，然后进行解压：
####jar -xvf dubbo-admin-2.4.1.war
####(2)然后到webapps/ROOT/WEB-INF下，有一个dubbo.properties文件，里面指向Zookeeper ，使用的是Zookeeper 的注册中心，如图所示：
 
####(3)然后启动tomcat服务，用户名和密码：root,并访问服务，显示登陆页面，说明dubbo-admin部署成功。
http://服务器地址:8080/


###第三步：下载git@github.com:cunix/jtstack.git
这个工程是我自己写的一些总结和配置
里面有dubbo项目，直接运行

#####http://服务器地址:8080/
#####就能看到Consumer,Provider了
#####Alibaba/dubbo自己也有demo,但是让人感觉很乱，所以自己配置了一个。






