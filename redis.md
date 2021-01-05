## 分布式锁算法

```lua
SET resource_name my_random_value NX PX 30000
```

value可以是包含当前线程号的随机值。

```
if redis.call("get",KEYS[1]) == ARGV[1] then
    return redis.call("del",KEYS[1])
else
    return 0
end
```

## RedLock

1、获取当前时间（ms)

2、依次获取5台实例上的锁，同样的key随机的value，并设置一个远小于锁过期时间的加锁超时时间（几百上千倍）

3、只有获得多数ack以及在规定时间内完成才会被认为获取到锁

4、过期时间就会变为原过期时间减去加锁用时

5、如果失败 手动unlock所有实例

如果有时钟漂移现象需要减去额外的时间  

## 主从同步

### 全量同步

如果是一个全新的slave需要进行全量的同步，或者`replication id` 和`offset`有错误。

replica**主动**向master发送`sync`命令请求同步，master收到命令后执行`BGSAVE`命令，生成RDB文件，此时新的变化会写入内存缓冲区与旧的RDB文件

当写完以后向replica发送RDB文件，发送完毕以后，发送缓冲区的命令。

### 增量同步

replica会**主动**向master发送`psync`命令请求同步，其中包含 replication id 和offset，并且是非阻塞的。

master会对比`replication id` 和`offset`,如果没有错误，会发送未发送过的offset数据给replication

## Replication Id

实际上会有两个`replication id`，当进行master替换或者重启时，会产生新的id。这时候replica 会首先比较旧的id,以避免进行不必要的full sync。然后都替换为使用新的id。设计这个机制的目的主要是为了防止网络分区，会导致同一个id和offest的数据却不一样，违背了一致性保证。

## 其他

默认情况下replica是只读的，当然也可以设置可写，但是这些数据，会在与master做同步的时候被清除。

## Expire

expire其实是计算一个`unix timestamp`代表过期时间，当对这个key进行查询时如果已经过去则进行删除（惰性删除），另外会有一个子线程做淘汰策略。

expire机制如何在replica上生效的 ？

1、replica不做expire只等待master的`del`命令 

2、本地逻辑时钟，如果对过期key进行读操作会返回不存在，但不会实际去删除

 3、lua脚本执行时，被认为是原子的 概念上时间是暂停的不会进行过期操作

## 持久化

### RDB

fork一个子进程，写一个新的rdb文件，这时新进来的数据会写在内存缓冲里，当写完旧的文件原子性重命名然后把缓冲里的数据刷进去。

优点：某个时间点的单文件数据集快照，非常紧凑，适合备份；fork一个子进程进行持久化，不会影响父进程；从大文件回复比aof更快

缺点： 容易丢失数据；在执行fork的时候会阻塞，而aof的fork只在rewrite时候进行；

### AOF

根据aof的策略默认每隔一秒，往aof文件追加执行的命令

优点：更加不容易数据丢失；即使写到一半出现灾难，也可以使用修复工具丢弃错误的几行；

缺点：文件大；需要定期rewrite

rewrite过程:fork一个子进程，开始在一个新的临时文件中写入aof。同时这时候新的数据变化，会同时写入内存缓冲和旧的aof文件中。当子进程写完会把缓冲中的数据再追加到aof文件中。原子性更换文件名，使之指向新的文件	

## 哨兵

作用：监控、提醒、故障转移、配置提供

1、使用gossip protocols（流言协议）来确定 master节点是SDOWN还是ODOWN

2、使用投票协议(agreement protocols、raft算法)来决定是否执行自动故 障迁移

一个哨兵可以监视多个主从系统：

```
sentinel monitor mymaster 127.0.0.1 6380 2（quorum数） 
sentinel monitor othermaster 192.168.88.60 6380 4 
```

通过对主节点发送info命令获取结构拓扑图

当有quorum个sentinel认为master已经fail时即可进行failover，注意quorum只用于发现fail。

然后当有Max(quorum, majority) （其中majority是超过sentinel机器一般的数量）个sentinel投了quorum中的一台sentinel时，这时这台sentinel会作为leader去进行failover。

从replica选出没有disconnected 然后判断slave-priorty replication offset run id 来选出

哨兵本身的自动发现机制是订阅redis的频道来了解其他信息以及对主节点的判断

