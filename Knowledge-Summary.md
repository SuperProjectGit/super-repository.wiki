# JVM

# Tomcat 8
 ### tomcat8 user 配置
`<role rolename="manager"/> 　  
<role rolename="manager-gui"/>　  
<role rolename="admin"/>　  
<role rolename="admin-gui"/>　  
<role rolename="manager-script"/>  
<user username="tomcat" password="tomcat" roles="admin-gui,admin,manager-gui,manager,manager-script"/>`

其中admin-gui是为了能访问manger的界面，manager-script是为了可以上传war文件
做完了以上的步骤，可以用localhost:8080/manager,或者127.0.0.1:8080/manager要远程访问manager的页面，但是换为IP:8080/manager被拒绝了

配置远程访问manager：
tomat_home/conf/Catalina/localhost/下  添加manager.xml

`<Context privileged="true" antiResourceLocking="false"   
         docBase="${catalina.home}/webapps/manager">  
             <Valve className="org.apache.catalina.valves.RemoteAddrValve" allow="^.*$" />  
</Context>` 

# Docker
### docker 配置
* docker从1.13.1 (2017-02-08)之后命名发生变化，更改为17.09.0-ce (2017-09-26)
* docker 配置registry http访问
`{
  "insecure-registries" : ["myregistrydomain.com:5000"]
}`，
文件名称：daemon.json
Linux:/etc/docker/daemon.json；   windows:C:\ProgramData\docker\config\daemon.json    
* docker registry 可删除镜像配置

config.yml

`storage:
  filesystem:
    rootdirectory: /var/lib/registry
  delete:
    enabled: false // 默认可删除为false`

# 死锁

### 产生死锁的原因主要是：
* （1） 因为系统资源不足。
* （2） 进程运行推进的顺序不合适。
* （3） 资源分配不当等。

如果系统资源充足，进程的资源请求都能够得到满足，死锁出现的可能性就很低，否则
就会因争夺有限的资源而陷入死锁。其次，进程运行推进顺序与速度不同，也可能产生死锁。

### 产生死锁的四个必要条件：
* （1） 互斥条件：一个资源每次只能被一个进程使用。
* （2） 请求与保持条件：一个进程因请求资源而阻塞时，对已获得的资源保持不放。
* （3） 不剥夺条件:进程已获得的资源，在末使用完之前，不能强行剥夺。
* （4） 循环等待条件:若干进程之间形成一种头尾相接的循环等待资源关系。

这四个条件是死锁的必要条件，只要系统发生死锁，这些条件必然成立，而只要上述条件之
一不满足，就不会发生死锁。

### 死锁的解除与预防：
理解了死锁的原因，尤其是产生死锁的四个必要条件，就可以最大可能地避免、预防和
解除死锁。所以，在系统设计、进程调度等方面注意如何不让这四个必要条件成立，如何确
定资源的合理分配算法，避免进程永久占据系统资源。此外，也要防止进程在处于等待状态
的情况下占用资源。因此，对资源的分配要给予合理的规划。