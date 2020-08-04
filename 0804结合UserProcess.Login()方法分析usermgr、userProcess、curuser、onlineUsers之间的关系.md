### 首先分析conn的传递：
    1.客户端软件conn并不在main函数中创建，而是在process.UserProcess中的login或register中创建。
    2.register方法是无过程的方法，函数开端创建conn，无论register是否成功末端任务完成则同方法一同销毁。
    3.login方法后部，如果login不成功conn会和方法一同销毁；如成功conn则会传入线程函数：“go serverProcessMes(conn)”
        ps:于是问题来了register和login可以称作他们为“服务”吗
    4.conn传入线程函数之前就应经在login函数内装配成了一个model层对应的实体模型CurUser
        ps:同时这个conn还是作为参数传入了go serverProcessMes(conn)，似乎有些重复或者说逻辑上的错误
              可以确定，这个矛盾的知识点涉及到了套接字的读写分离逻辑
### 首先，这里还要单独明确一个知识点，那就是接口数据类型作为参数传递给某个函数时，是默认为引用传递的
### 所以在login函数内装配成型了user模型的“CurUser.Conn = conn”和“go serverProcessMes(conn)”会不会都属于发生了一次引用传递呢？
    