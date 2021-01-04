

replica会向master发送pysnc命令请求同步，其中包含 replication id 和offset,这是非阻塞的。master会开启bgsave
master会对比replication id 和offset，如果没问题，会发送未发送过的offset数据给replication
如果不对，会开始进行full resync,开启一个子进程，产生一个rdb文件，在这期间所有新的指令都会保存在内存缓冲中。当rdb文件完成，再将这个文件加载进内存,发送文件给replica,然后将此期间的缓冲数据发送。

实际上会有两个replication id，当进行master替换或者重启时，会产生新的id,这时候replica 会首先比较旧的id,以避免进行不必要的full sync,然后都替换为使用新的id.设计这个机制的目的主要是为了防止网络分区，会导致同一个id和offest的数据却不一样，违背了一致性保证。  
 
默认情况下replica是只读的，当然也可以设置可写，但是这些数据，会在与master做同步的时候被清除。

expire机制如何在replica上生效的
1、replica不做expire 只等待master的del命令
2、本地逻辑时钟，对这个key进行读操作的报告不存在
3、lua脚本执行时，被认为是原子的 概念上时间是暂停的不会进行过期操作

