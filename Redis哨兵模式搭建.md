# Redis哨兵模式搭建
Redis常见的集群模式有三种：

+ 主从复制模式
+ 哨兵模式
+ Cluster模式

哨兵模式其实是主从复制模式的高可用版本，当leader下线时，哨兵可以迅速选举出新leader，保证系统的高可用型。

以下安装步骤执行前，关闭系统防火墙

安装步骤：
+ 解压安装包
```
tar xzf redis-x.x.x.tar.gz
```

+ 进入解压目录，并使用make命令对解压出的redis文件进行编译
```
cd redis-x.x.x/
make
cd src
make install
```

+ 编译完成后，可以看到相应的src,conf等文件：redis.conf,sentinel.conf  编译好的二进制文件在src文件夹中，创建redis的安装目录
```
mkdir -p /opt/redis-server/bin
mkdir -p /opt/redis-server/conf
```

+ 复制redis-x.x.x目录下的配置文件到/opt/redis-server/conf目录，复制二进制文件到/opt/redis-server/bin目录
```
cp redis.conf sentinel.conf /opt/redis-server/conf
cp mkreleasehdr.sh redis-benchmark redis-check-aof redis-check-rdb redis-cli redis-server redis-sentinel /opt/redis-server/bin
```

+ 启动redis服务，确保服务可以正常启动
```
cd /opt/redis-server
bin/redis-server conf/redis.conf
```

假定三台服务器ip为：192.168.1.1（主），192.168.1.2（从），192.168.1.3（从）

分别在三台服务器上安装一个服务和一个哨兵

主从复制模式配置

+ 修改主机配置
```
bind：192.168.1.1
port：6379
protected-mode：no # 关闭保护模式
daemonize：yes # 后台运行
logfile：./redis.log # 日志路径 
requirepass：pwdtest@2019 # 连接redis的密码
masterauth：pwdtest@2019 # slave连接master的密码
```

+ 从机配置
```
bind：192.168.1.2
port：6379
protected-mode：no
daemonize：yes
logfile：./redis.log
requirepass：pwdtest@2019
masterauth：pwdtest@2019
replicaof 192.168.1.1 6379 # 当本机被设置为slave时，在此处配置master地址和端口号
```

+ 分别启动三台服务器上的redis-server服务，即可完成主从模式搭建
```
cd /opt/redis-server
bin/redis-server conf/redis.conf
```


哨兵模式配置

```
//端口默认为26379。
port:26379
//关闭保护模式，可以外部访问。
protected-mode:no
//设置为后台启动。
daemonize:yes
//日志文件。
logfile:./sentinel.log
//指定主机IP地址和端口，并且指定当有2台哨兵认为主机挂了，则对主机进行容灾切换。
sentinel monitor mymaster 192.168.1.1 6379 2
//当在Redis实例中开启了requirepass，这里就需要提供密码。
sentinel auth-pass mymaster pwdtest@2019
//这里设置了主机多少秒无响应，则认为挂了。
sentinel down-after-milliseconds mymaster 3000
//主备切换时，最多有多少个slave同时对新的master进行同步，这里设置为默认的1。
sentinel parallel-syncs mymaster 1
//故障转移的超时时间，这里设置为三分钟。
sentinel failover-timeout mymaster 180000
```

+ 启动哨兵
```
cd /opt/redis-server
bin/redis-sentinel conf/sentinel.conf
```

验证：

+ 主从模式验证
```
bin/redis-cli -h 192.168.1.1 -p 6379
AUTH [password]
info replication
```

+ 哨兵模式验证
```
bin/redis-cli -h 192.168.1.1 -p 26379
AUTH [password]
info sentinel
```

参考文档：
[redis集群搭建(非常详细,适合新手)_redis哨兵模式两主多从](https://cloud.tencent.com/developer/article/2124382)