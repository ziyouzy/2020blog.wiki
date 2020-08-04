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
### 这里找到了一篇相当靠谱的文章：
    https://www.nowcoder.com/questionTerminal/11e7d34b84e14e269eaa558a8d39a93c
    文章内的知识点摘录：
        “golang中分为值类型和引用类型
            值类型分别有：int系列、float系列、bool、string、数组和结构体
            引用类型有：指针、slice切片、管道channel、接口interface、map、函数等
            值类型的特点是：变量直接存储值，内存通常在栈中分配 
            引用类型的特点是：变量存储的是一个地址，这个地址对应的空间里才是真正存储的值，内存通常在堆中分配”

        “go的引用类型：
            pointer, map, slice, channel, func, interface”
### 可以确定作为参数表传递一定是引用传递了，而数据类型本身就是引用类型，则可以表明 用“=”（赋值操作时），也是发生了引用传递（把一个引用类型的值赋值给了一个新的引用类型变量） 
### 这样一来，“CurUser.Conn = conn”和“go serverProcessMes(conn)”这两个赋值操作，的确让软件内部分离出两个可以操作conn实体的接口，两个接口的权限是平等的，但是为了不让资源产生冲突，应该尽量让这两个接口一个只负责读，一个只负责写。
### 更加明确的说：并不是说userProcess或smsProcess只负责写（服务发起者），userMgr或smsMgr只负责读（服务消费者）,而是curUser这个model只负责写，serverProcessMes()这一线程函数只负责读，而谁是服务发起者，谁是接收者这一问题，并不需要在这里考虑
### 如上或许就是读写分离的基础思路
    