### 首先说，事件发生于process.userProcess.go中的UserProcess.login方法；这之后做了三件事：
    1.装配了已经初始化过的全局map变量“onlineUsers”
    2.开启了一个处理userMgr状态保持线程go serverProcessMes(conn)(存在于process.server.go文件中，说明这是个服务)
    3.在主线程运行了一个显示用户交互界面的函数ShowMenu()，用来实现后续的用户所需的操作与交互(存在于process.server.go文件中，说明这也是个服务)
### 首先说1，之所以可以给onlineUsers直接赋值是因为在主函数中include其所在package包时，他就已经被初始化了，这里复习下面两个知识点：
    1.首先是关于golang项目初始化的知识点，借鉴相关文章:
    https://www.cnblogs.com/xiximayou/p/11881707.html
    正如文中所说
    “如果一个文件同时包含全局变量定义，init函数和main函数，则执行的流程是变量定义-->init-->main；”
    因此没有main函数的化，则会默认先后实现变量定义-->init
    
    2.然后是golang全局变量的作用域的知识点,借鉴相关文章(但不苟同其结论，全局变量和语法糖还是很好用的)：
    https://segmentfault.com/a/1190000013115491
    正如文章所说：
        “全局变量的作用域是整个包，局部变量的作用域是该变量所在的花括号内，这是一个很基础的问题。”
     因此onlineUsers不能在main包中直接使用(如onlineUsers =XXX，而是process.onlineUsers =XXX)。
     但是onlineUsers首字母却又是小写，所以他是process包的私有变量，只为实现process包内的功能逻辑而存在

### 20200802-11:58目前userMgr并不像userprocess那样设计了一个结构体，是否也去设计一个才更符合代码逻辑呢？这个问题其实和搞懂Transfer的真实逻辑含义是一样重要的，都能帮助我更加强化对编程理念的理解与思路
### ----
### 从根本开始去理解，userProcess结构体主要负责三件事：
    1.login
    2.register
    3.login成功后开启登陆后所需调用的serverProcessMes()服务与ShowMenu() 服务
### ShowMenu() 服务：