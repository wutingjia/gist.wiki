# mysql

## InnoDB的事务管理以及MVCC
变化的老版本行数据被存在一个叫`rollback segment`的系统表空间中，用于支持并发事务和回滚等场景。  
在内部，InnoDB会为每一行额外添加三个隐藏字段：
`DB_TRX_ID` :6-byte，表示插入或者更新这行数据的最后的txn_id，在内部delete操作被视为update  
`DB_ROLL_PTR`: 7-byte,回滚指针，指向`undo log`中更新前的记录的数据位置  
`DB_ROW_ID` 6-byte,如果没有指定主键，则会作为主键使用，也会作为聚簇索引的一部分，如果指定了主键就不会作为聚簇索引的一部分  
  
`undo log`分为`insert undo log`和`update undo log`,前者只用于事务回滚，当事务提交之后就可以丢弃。后者还用于了`consistent read`中，当没有事务需要修改之前（旧版本）的这条数据的快照时，可以将其丢弃。

当执行delete语句时，数据并不会马上被删除，而是被标记。然后通过`purge`线程清理被标记为要删除的`update undo log`,这是数据才被真正的删除。  
二级索引的列，是没有隐藏的字段的。当一个旧的二级索引列被更新时，它会被标记为删除，最终被purge线程清理掉，新的数据会被插入。
当一个二级索引列的数据被一个新的事务更新或者删除，InooDB会先去找聚簇索引，然后从`undo log`中找到旧的快照数据，用于给在此期间的其他读事务使用。  

InnoDB主要有两种类型的行锁，共享锁(shared lock)和排他锁(exclusive lock)
共享锁用于一个事务使用一个锁进行读取，可以多个事务同时持有一个共享锁。排他锁用于一个事务使用一个锁进行更新或者删除，同一时间只能有一个事务持有排他锁。

### 意向锁
意向锁是一个表锁，是为了支持多粒度的行锁与表锁共存而产生的。主要用于判断当前表或者表中的行是否有锁或者是否正在进行加锁，以避免进行全表的查询。
有两种：`intention shared lock（is）`(意向共享锁)和`intention exclusive lock(ix)`(意向排他锁)
想要在行上获取共享锁，要先获得意向共享锁;想要在行上获取排他锁，要先获得意向排他锁。
           X	            IX	            S	            IS
X	Conflict	Conflict	Conflict	Conflict
IX	Conflict	Compatible	Conflict	Compatible
S	Conflict	Conflict	Compatible	Compatible
IS	Conflict	Compatible	Compatible	Compatible

### Record Locks
记录锁总是会锁索引记录，如果这条记录没有索引,会对默认生成的聚簇索引即row id 添加`Record Lock`
### Gap Locks
使用在RR的事务隔离级别
间隙锁会对索引区间（查询条件内以及与最近一个该索引的其他取值的并集）的记录上锁。当查询条件为使用唯一索引查询唯一行的时候，由于只会至多有一条记录返回所以**不会**被加间隙锁。而如果没有命中索引或者是没有命中唯一索引，则会被上间隙锁。需要值得注意的是，如果使用的查询条件没有使用索引在该级别下，会对所有访问到行都进行上排他锁的操作直到事务结束！。相对的在RC级别下，如果访问到的行是不需要修改的，则不会马上释放这行上的排他锁。
Gap Lock是非互斥的也就是说，你可以在相同的gap上多次添加Gap Lock
shared gap lock和exclusive gap lock 没有任何区别，产生相通的效果，也不会互相产生竞争。  
在RC事务隔离级别下，Gap Lock不再对搜索和索引扫描有效，只在检查外键和重复键时起效。

### Next-Key Locks
Next-Key Locks是一个在索引记录上的Record Lock和在这个索引记录之前（到前一个符合搜索条件的索引记录，或者是负无穷）的gap的Gap Lock的结合。
在默认的RR级别下，Next-Key Locks被用于搜索以及索引扫描，可以防止幻读行（phantom rows）.

### 插入意向锁
插入意向锁是一种在行插入之前的Gap Lock，在获得具体记录行的排他锁之前就会执行插入意向锁。多个事务只要不操作同一行数据，则多个插入意向锁即使区域重叠也不会有任何竞争。

### AUTO-INC Locks
对设置AUTO_INCREMENT的列所使用的列。
### RC级别
对于RC级别如果要更新一个已经被上锁的记录，则这个更新的where语句所匹配的数据会是最近一次提交的版本。如果匹配了并且确实需要进行更新，则会重新读取改行等待之前的锁释放或直接上锁（之前的锁正好被释放）进行修改。
