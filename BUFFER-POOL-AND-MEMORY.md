* 第十段信息
  * 这部分显示了关于innodb缓冲池中的页读和写的统计数据及其如何使用内存的统计，从这些数字中可以计算查询当前正在执行的数据文件I/O操作。
```
----------------------
BUFFER POOL AND MEMORY
----------------------

Total memory allocated 45357793280; in additional pool allocated 0  #这行显示了由innodb分配的总内存，\
以及其中多少是额外内存池分配，额外内存池仅分配了其中很小一部分内存，由内部内存分配器分配，\
现在的innodb版本一般使用操作系统的内存分配器，但老版本使用自己的，这是由于在那个时代有些操作系统并未提供一个非常好的内存分配实现。
Dictionary memory allocated 12681573

#从这行开始的下面4行显示缓冲池度量值，以页为单位，度量值有总的缓冲池大小，空闲页数，分配用来存储数据库页的页数\
以及脏数据库页数。这行显示了缓冲池总共有多少个页，即即2705015*16K，共有43G的缓冲池
Buffer pool size   2705015  

Free buffers       5  #这行显示了缓冲池空闲页数
Database pages     2694782  #这行显示了分配用来存储数据库页的页数，即，表示LRU列表中页的数量,包含young sublist和old sublist
Old database pages 994651   #这行显示了LRU中的old sublist部分页的数量
Modified db pages  10610  #这行显示脏数据库页数
Pending reads 128 #这行显示了挂起读的数量
Pending writes: LRU 0, flush list 0, single page 0 #这行显示了挂起写的数量

# 注意，这里挂起的读和写操作并不与FILE I/O部分的值匹配，因为Innodb可能合并许多的逻辑读写操作到一个物理I/O操作中，\
LRU代表最近使用到的被挂起数量，它是通过冲刷缓冲中不经常使用的页来释放空间以供给经常使用的页的一种方法，\
冲刷列表flush list存放着检查点处理需要冲刷的旧页被挂起的数量，单页single page被挂起的数量（single page写是独立的页面写，不会被合并)。

# 这行显示了LRU列表中页移动到LRU首部的次数，因为该服务器在运行阶段改变没有达到innodb_old_blocks_time阀值的值，\
因此not young为0
Pages made young 3014373561, not young 0 

6960.42 youngs/s, 0.00 non-youngs/s #表示每秒young和non-youngs这两类操作的次数

# 这行显示了innodb被读取，创建，写入了多少页，读/写页的值是指的从磁盘读到缓冲池的数据，或者从缓冲池写到磁盘中的数据\
创建页指的是innodb在缓冲池中分配但没有从数据文件中读取内容的页，因为它并不关心内容是什么（如，它们可能属于一个已经被删除的表）
Pages read 2946570833, created 43450158, written 574214278 

6960.54 reads/s, 4.42 creates/s, 9.33 writes/s  #这行显示了对应上面一行的每秒read，create，write的页数

# 这行显示了缓冲池的命中率，它用来衡量innodb在缓冲池中查找到所需页的比例，它度量自上次Innodb状态输出后到本次输出这段时间内的命中率，\
因此，如果服务器自那以后一直很安静，你将会看到No buffer pool page gets since the last printout。它对于度量缓存池的大小并没有用处。
Buffer pool hit rate 955 / 1000, young-making rate 45 / 1000 not 0 / 1000  

Pages read ahead 6928.54/s, evicted without access 8.21/s, Random read ahead 0.00/s #这行显示了页面预读，随机预读的每秒页数

# innodb1.0.x开始支持压缩页的功能，将原来16K的页压缩为1K，2K，4K，8K，而由于页的大小发生了变化，LRU列表也有了些改变，\
对于非16K的页，是通过unzip_LRU列表进行管理的，可以看到unzip_LRU len为0表示没有使用压缩页.
LRU len: 2694782, unzip_LRU len: 0  

I/O sum[60790]:cur[30], unzip sum[0]:cur[0]
# 对于压缩页的表，每个表的压缩比例可能不同，可能存在有的表页大小为8K，有的表页大小为2K的情况，\
unzip_LRUs 怎样从缓存池中分配内存的呢？首先，在unzip_LRU列表中对不同压缩页大小的页进行分别管理，其次，\
通过伙伴算法进行内存的分配，例如：需要从缓存池中申请页为4K的大小，其过程如下：
## a：检查4K的unzip_LRU列表，检查是否有可用的空闲页
## b：若有，则直接使用
## c：若没有，检查8K的unzip_LRU列表
## d：若能够得到空闲页，将页分成2个4K的页，存放到4K的unzip_LRU列表
## e：若不能得到空闲页，从LRU列表中申请一个16K的页，将页分成1个8K，2个4K的页，分别存放到各自大小对应的unzip_LRU列表中。

# 注：可能出现Free buffers和Database pages之和不等于Buffer pool size，因为缓冲池中的页肯会被分配给自适应哈希索引，\
lock信息，insert buffer等，而这部分页不需要LRU算法进行维护，因此不在LRU列表中。
```

* 如果innodb buffer pool使用参数innodb
```
_buffer_pool_instances=num设置了大于1个缓冲池实例，那么就会按照这个参数把innodb_buffer_pool_size=xxx平分为num份。\
每份的信息显示类似如下，这部分的内容和9.1小节内容类似，就不再多说。
----------------------
INDIVIDUAL BUFFER POOL INFO
----------------------

---BUFFER POOL 0
Buffer pool size   541003
Free buffers       1
Database pages     538965
Old database pages 198933
Modified db pages  2190
Pending reads 128
Pending writes: LRU 0, flush list 0, single page 0
Pages made young 603372180, not young 0
1441.81 youngs/s, 0.00 non-youngs/s
Pages read 589705199, created 8703138, written 116954697
1441.61 reads/s, 0.75 creates/s, 1.83 writes/s
Buffer pool hit rate 955 / 1000, young-making rate 45 / 1000 not 0 / 1000
Pages read ahead 1436.98/s, evicted without access 0.87/s, Random read ahead 0.00/s
LRU len: 538965, unzip_LRU len: 0
I/O sum[12158]:cur[6], unzip sum[0]:cur[0]

---BUFFER POOL 1
Buffer pool size   541003
Free buffers       1
Database pages     538959
Old database pages 198931
Modified db pages  2025
Pending reads 0
Pending writes: LRU 0, flush list 0, single page 0
Pages made young 602366394, not young 0
1481.35 youngs/s, 0.00 non-youngs/s
Pages read 588738997, created 8708171, written 113209540
1480.56 reads/s, 0.83 creates/s, 1.92 writes/s
Buffer pool hit rate 958 / 1000, young-making rate 42 / 1000 not 0 / 1000
Pages read ahead 1473.73/s, evicted without access 1.96/s, Random read ahead 0.00/s
LRU len: 538959, unzip_LRU len: 0
I/O sum[12158]:cur[6], unzip sum[0]:cur[0]
```

------

上一篇：[LOG](https://github.com/xiaoboluo768/qianjinliangfang-The-appendix/wiki/LOG) | 下一篇：[ROW OPERATIONS](https://github.com/xiaoboluo768/qianjinliangfang-The-appendix/wiki/ROW-OPERATIONS)