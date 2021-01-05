

replica会向master发送pysnc命令请求同步，其中包含 replication id 和offset,这是非阻塞的。master会开启bgsave
master会对比replication id 和offset，如果没问题，会发送未发送过的offset数据给replication
如果不对，会开始进行full resync,开启一个子进程，产生一个rdb文件，在这期间所有新的指令都会保存在内存缓冲中。当rdb文件完成，再将这个文件加载进内存,发送文件给replica,然后将此期间的缓冲数据发送。

实际上会有两个replication id，当进行master替换或者重启时，会产生新的id,这时候replica 会首先比较旧的id,以避免进行不必要的full sync,然后都替换为使用新的id.设计这个机制的目的主要是为了防止网络分区，会导致同一个id和offest的数据却不一样，违背了一致性保证。  
 
默认情况下replica是只读的，当然也可以设置可写，但是这些数据，会在与master做同步的时候被清除。

expire机制如何在replica上生效的
1、replica不做expire 只等待master的del命令
2、本地逻辑时钟，对这个key进行读操作的报告不存在
3、lua脚本执行时，被认为是原子的 概念上时间是暂停的不会进行过期操作


持久化详解
RDB:
fork一个子进程，写一个新的rdb文件，当写完了替换旧的
优点：某个时间点的单文件数据集快照，非常紧凑，适合备份  
fork一个子进程进行持久化，不会影响父进程
从大文件回复比aof更快
缺点： 容易丢失数据
在fork子进程的时候会阻塞
而aof的fork只在rewrite时候进行可以降低频率
  
AOF:

优点：更加持久化 默认1s fsync的频率  
aof由于是附加策略，即使忽然事故，也只会导致某几条附加日志写到一半，可以使用官方工具进行修复  
当aof文件过大时，会在后台自动重新rewrite, 在数据往旧的aof文件写的同时，会创建一个新的可以表示当前数据集的文件，当创建完成时，指向新的文件
缺点：会更大

rewrite过程
fork一个子进程，开始在一个新的临时文件中写入aof,同时这时候新的变化，会同时写入内存缓冲和旧的aof文件中，当子进程写完会把缓冲中的数据再追加到aof文件中。原子性更换之后添加数据的aof文件

## 高可用  
哨兵只需要设置master的ip即可，并且需要设置一个quorum数，当达到这个数的sentinel认为master已经fail时即可进行failover.
quorum只用于发现fail,真正执行这个failover操作的是由 majority sentinel投票赞成的quorum中的一个sentinal去执行的,这里的quorum和majority是可以不一样的。  

sentinel的服务发现是通过 订阅同一个master的channel来实现，通过流言协议来确定 master节点是SDOWN还是ODOWN,当认为SDOWN的个数达到设置的quorum时，可以进行failover,
这时通过raft协议，保证max(quorum, majority)个节点选举出了一个leader被授权执行failover。
从replica选出没有disconnected 然后判断slave-priorty replication offset run id 来选出






