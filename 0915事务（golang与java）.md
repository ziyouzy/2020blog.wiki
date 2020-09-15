### golang的小文章
>https://www.cnblogs.com/chenqionghe/p/12958025.html
### java的对事务的完善解释
>https://blog.csdn.net/weixin_37934748/article/details/82774230
### 从文章可知，有一种官方定义的事务：jdbc事务：
### 传统JDBC操作流程：1).获取JDBC连接   2).声明SQL   3).预编译SQL   4).执行SQL   5).处理结果集 
### 由此可知，似乎事务主要还是用来和数据打交道的，同时需要确保其安全性，脏读之类的名词，也属于事务的知识范畴
### 具体应用场景的举例（如取钱）
>https://blog.csdn.net/wenzhi20102321/article/details/52651134?utm_medium=distribute.pc_relevant.none-task-blog-BlogCommendFromMachineLearnPai2-1.channel_param&depth_1-utm_source=distribute.pc_relevant.none-task-blog-BlogCommendFromMachineLearnPai2-1.channel_param
### 由此可知，“回滚”这一关键词是和事务深绑定的
### 或者某种意义上可以这么说，一些需要（值的）去设计“回滚”功能的业务逻辑，就基本上可以称其为事务，于是乎，这类业务逻辑显而易见的又是和操作数据或资源深刻绑定的

### ！！重点！！：
>原子性（Atomicity）   ：事务是一个完整的操作。事务的各步操作是不可分的（原子的）；要么都执行，要么都不执行
>一致性（Consistency）：当事务完成时，数据必须处于一致状态
>隔离性（Isolation）    ：对数据进行修改的所有并发事务是彼此隔离的，这表明事务必须是独立的，它不应以任何方式依赖于或影响其他事务
>永久性（Durability）  ：事务完成后，它对数据库的修改被永久保持，事务日志能够保持事务的永久性
### 其实就是git的git add；get commit的设计哲学
>java的事务处理描述：如果对数据库进行多次操作,每一次的执行或步骤都是一个事务.
>如果数据库操作在某一步没有执行或出现异常而导致事务失败,这样有的事务被执行有的就没有被执行,
>从而就有了事务的回滚,取消先前的操作..... 
>在数据库操作中，一项事务是指由一条或多条对数据库更新的sql语句所组成的一个不可分割的工作单元。
>只有当事务中的所有操作都正常完成了，整个事务才能被提交到数据库，如果有一项操作没有完成，
>就必须撤消整个事务。 
>例如在银行的转帐事务中，假定张三从自己的帐号上把1000元转到李四的帐号上，相关的sql语句如下： 
>update account set monery=monery-1000 where name='zhangsan' 
>update account set monery=monery+1000 where name='lisi' 
>这个两条语句必须作为一个完成的事务来处理。只有当两条都成功执行了，才能提交这个事务。
>如果有一句失败，整个事务必须撤消。
### java的connection对象已经封装好并提供了3个控制事务的方法，golang中我还没有使用过相关的包，不过显而易见的，当处理微信支付时一定会用到：
>（1） setAutoCommit(Boolean autoCommit):设置是否自动提交事务； 
>（2） commit();提交事务； 
>（3） rollback();撤消事务； 
>在jdbc api中，默认的情况为自动提交事务，也就是说，每一条对数据库的更新的sql语句代表一项事务，
>操作成功后，系统自动调用commit（）来提交，否则将调用rollback（）来撤消事务。
>在jdbc api中，可以通过调用setAutoCommit(false) 来禁止自动提交事务。
>然后就可以把多条更新数据库的sql语句做为一个事务，在所有操作完成之后，调用commit（）来进行整体提交。
>倘若其中一项 sql操作失败，就不会执行commit（）方法，而是产生相应的sqlException，
>此时就可以捕获异常代码块中调用rollback（）方法撤消事务。 
# 从形式上总结，事务确实可以算得上一种设计模式，或者说是一种流程控制模式



一般来说，专门开发数据库的开发者肯定是要对事务了解很深入的，

但是一般的程序员不需要花费太多时间在这方面。对大概作用有个理解就可以了
