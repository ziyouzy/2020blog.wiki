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
