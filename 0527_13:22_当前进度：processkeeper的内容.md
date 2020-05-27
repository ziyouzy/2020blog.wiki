### processkeeper中会正式开启处理IO传来的数据
### 需要把数据解析成model，并存入redis
### 但是也需要数据化IO的状态，也就是设备是否在线，离线，包括IO的子节点，如对应型号空调，ups等等
### 这是两个功能分支
### 我需要参考案例项目如何维护设备在线的设计原理
### 已经确认，原项目中XXXXXProcessMgr是用来实现维护在线列表功能的结构体
### 对于原项目更深入的分析，事件“接收客户端数据内容信息并发送给目标客户端”和事件“维护在线用户表”这两件事的区别在于：
### 前者事件的开端是系统检测到conn内有数据可读
### 后者事件的开端是系统检测到新客户端的连接动作
### 从原项目源代码process.localuserProcess.go中函数ServerProcessLogin()内第204行左右(localUserMgr.AddOnlineUser(this))可以看出，用户在线表的维护是和用户登陆事件联系在一起的
### 从原项目源代码main.processor.go中函数assertionAndProcessMes()内第58行左右
    case message.SmsMesType :
    //创建一个SmsProcess实例完成转发群聊消息.
    smsProcess := &process.SmsProcess{}
    smsProcess.SendGroupMes(mes)
### 可以看出客户端消息的接收是需要首先存在激活状态的conn的，需要先反编译好mes结构体，断言mes具体的结构体类型从而实例化对应的process功能类(smsProcess := &process.SmsProcess{})，并使用类的某个方法进行之后的操作
### 其实这两个也都差不多，需要先分析出传来的数据是“来做什么的”，比如是“来登陆的”，则需要创建负责处理登陆事务的工具类process.LocalUserProcess；
### 如是“来发送数据的”，则需要创建负责处理发送数据的工具类smsProcess := &process.SmsProcess{}

type Processor struct {
	Conn net.Conn
}

type LocalUserProcess struct {
	//字段
	Conn net.Conn
	//增加一个字段，表示该Conn是哪个用户
	UserId int
}