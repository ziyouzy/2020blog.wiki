### usermgr其实是usersManager的缩写：
### 可以翻译成“本地与远程用户群管理者”，既要管理当前软件使用者抽象到软件中的user（一般为读写权限），也要在本地管理（一般为只读权限）管理服务端上所有在先的users
### 在userMgr.go文件内可以看到，虽然他没有独立的结构体实体，但是他有两个全局变量：onlineUsers/CurUser 足以说明他的作用是管理者全部users
    ps：可以看到在userMgr.go中声明了全局的CurUser，在该源文件中任何函数内并没有对他的操作；
              第一次使用是在userProcess.go/login函数内，当login成功后CurUser才被真正装配上了实体；
              真正的使用并不是在server.go的serverProcessMes服务中，或者说这个服务里接收到的所有message包里的需求都不会让代码去调用CurUser结构体；
              message结构体是“数据+需求”拼接而成的，于是真正需要Curuser结构体的位置存在于smsProcess.go的结构体SmsProcess.SendGroupMes()方法内部。
              smsProcess结构体当前也只有一个方法-群法消息。
### 由上总结出，当客户端使用者login成功后，自身会抽象成model.curUser结构体，他是在userProcess.login方法内装配完成的(login成功后)
### 接下来单开一篇文章探讨usermgr、userProcess、curuser三者间的关系