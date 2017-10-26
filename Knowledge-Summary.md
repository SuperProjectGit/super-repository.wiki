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

`storage:\
  filesystem:\
    rootdirectory: /var/lib/registry\
  delete:\
    enabled: false // 默认可删除为false`