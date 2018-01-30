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

# MySQL存在text和blob:

## （1）相同
在TEXT或BLOB列的存储或检索过程中，不存在大小写转换,当未运行在严格模式时，如果你为BLOB或TEXT列分配一个超过该列类型的最大长度的值值，值被截取以保证适合。如果截掉的字符不是空格，将会产生一条警告。使用严格SQL模式，会产生错误，并且值将被拒绝而不是截取并给出警告.

BLOB和TEXT列不能有 默认值.

当保存或检索BLOB和TEXT列的值时不删除尾部空格。(这与VARBINARY和VARCHAR列相同）.

对于BLOB和TEXT列的索引，必须指定索引前缀的长度。对于CHAR和VARCHAR，前缀长度是可选的.
## （2）相异 
### text :

* TEXT值是大小写不敏感的
* Text被视为非二进制字符串
* TEXT列有一个字符集，并且根据字符集的 校对规则对值进行排序和比较
* 可以将TEXT列视为VARCHAR列
* MySQL连接程序/ODBC将TEXT值定义为LONGVARCHAR
* BLOB 可以储存图片,TEXT不行，TEXT只能储存纯文本文件。4个TEXT类型TINYTEXT、TEXT、MEDIUMTEXT和LONGTEXT对应于4个BLOB类型，并且有同样的最大长度和存储需求。
### blob:  
* BLOB值的排序和比较以大小写敏感方式执行;
* BLOB被视为二进制字符串;
* BLOB列没有字符集，并且排序和比较基于列值字节的数值值。
* 在大多数方面，可以将BLOB列视为能够足够大的VARBINARY列
* MySQL连接程序/ODBC将BLOB值定义为LONGVARBINARY
* 一个BLOB是一个能保存可变数量的数据的二进制的大对象。4个BLOB类型TINYBLOB、BLOB、MEDIUMBLOB和LONGBLOB仅仅在他们能保存值的最大长度方面有所不同。
## （3）其他：
VARCHAR，BLOB 和TEXT类型是变长类型，对于其存储需求取决于列值的实际长度(在前面的表格中用L表示)，而不是取决于类型的最大可能尺寸。例如，一个 VARCHAR(10)列能保存最大长度为10个字符的一个字符串，实际的存储需要是字符串的长度 ，加上1个字节以记录字符串的长度。对于字符串'abcd'，L是4而存储要求是5个字节。

BLOB和TEXT类型需要1，2，3或4个字节来记录列值的长度，这取决于类型的最大可能长度。VARCHAR需要定义大小，有255的最大限制；TEXT则不需要。如果你把一个超过列类型最大长度的值赋给一个BLOB或TEXT列，值被截断以适合它。

CHAR(n) 固定长度，最多 255 个字符 

VARCHAR(n) 可变长度，MySQL 4.1 及以前最大 255 字符，MySQL 5 之后最大 65535 字节 

TINYTEXT 可变长度，最多 255 个字符 

TEXT 可变长度，最多 65535 个字符 

MEDIUMTEXT 可变长度，最多 16777215（2^24 - 1）个字符 

LONGTEXT 可变长度，最多 4294967295（2^32 - 1）（4G）个字符

# Java byte[] toString not always possible
java中byte[] toString()并不是所有情况都适用，在使用的inputStream中的二进制流byte[]使用了toString()后，数据会不准确，会变得不可逆！
# java普通类的加载顺序
静态代码按照顺序初始化 -> 父类构造函数 -> 变量初始化 -> 实例代码块 -> 自身构造函数