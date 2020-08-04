### 似乎对于clinet/server的架构软件，无论客户端自身还是服务端自身，都涉及到了“服务”（如login)的发起者和消费者这两个角色
### 似乎process是发起者，mgr是消费者
### 这个逻辑似乎以后学习rpc的时候也会用到
### ！！推翻这一逻辑！！
### 从server的process.userMgr.go内可以看出，userMgr是用来统一管理在线用户列表的因为他包含了UserMgr结构体，同时结构体内包含了唯一的onlineUser字段：
    type UserMgr struct {
	onlineUsers map[int]*UserProcess
    }
### 由此可知，client里相关的设计思路同样如此，只不过由于业务初期较为简单，所以暂且还没有单独对业务逻辑进行抽象与封装