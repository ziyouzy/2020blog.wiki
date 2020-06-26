### 代码位置：model包下的redislocaluser和redisremoteuser两个源文件是之前的socket通信教程主要用到的内容，而redisnode是当前项目主要用到的内容
### 其实还是需要从最初的教程思考，把一个用户映射到了软件系统中，变成了一个抽象化的“人”，他会做很多事，比如“注册”，“登陆”，“通过id获得完整的信息”等
### 可以想象成不同的物种，比如当前项目的节点一定不是人，而是像是某种动物，所以人必然有人的动作，动物也必然有动物的动作，但是核心都是一个redis.pool，内层的任何动作大部分都需要内部与数据库交互才能完成。
### 但是这里有引出了另一个结构体，也就是model/redislocaluser/type LocalUser struck。他在源代码中作为了返回值，是一种某个人/某个动物，做了某件事后，返回给上层调用者的结果数据。或者说是“某个孩子”“考试答题后完成的”---“考试试卷”
### 这个考试试卷为标准的一个“user实例”，以后不同的项目也都会用到他
### model/redislocaluser中，getLocalUserById()是一个内层方法，直接与redis数据库交互，而Login()与Register()是外层函数，会去调用getLocalUserById函数，之后再去进行响应的逻辑判断，是高耦合低内据的方法体现，需要好好记忆并学习
### 0626-11：39：需要写一个server端的用户登陆流程图（就是教学中的用户id+密码的登陆模式，而不是用户名+密码），同时继续学习用户的注册流程，学习结束后，继续完善流程图，将注册并入流程图，教材位置：P330
### 继续学习所得结论：processer是对接客户端与服务端的标准化实体，其核心是socket实体，包裹socket的conn后，设计各个功能方法，客户端与服务端中都有属于自身的processer实体
### server端中，socket的conn与redis的conn在process/localuserProcess/ServerProcessUserRegister()中汇合,汇合方式并不是在该函数中读取套接字数据(读取套接子数据是在main/processor/ProcessKeeper()内完成的，是在ServerProcessUserRegister()之前生成了mes实体并作为ServerProcessUserRegister()的参数表传入ServerProcessUserRegister()中的)除此之外每个ip地址都会有独立的ProcessKeeper()携程/携程函数守护，ProcessKeeper()内部会根据某一时刻客户端传来的消息类型不同，在处理器调度函数assertionAndProcessMes中调用不同的数据处理器，！！！在这里重复再说一次，socket的conn与redis的conn在process/localuserProcess/ServerProcessUserRegister()中汇合，ServerProcessUserRegister()是LocalUserProcess实体的方法，LocalUserProcess本身也是数据处理器之一，不同的处理器对应不同的消息，目前主要有三种：用户、节点、消息，每种处理器都会有不同的方法，就像当前LocalUserProcess.ServerProcessUserRegister()一样，满足不同的需求。
### 回到ServerProcessUserRegister()，处理器是localuserProcess这个实体，这个处理器的方法ServerProcessUserRegister()去调用了直接与redis数据库的数据通道（交互、模型）函数model.MyLocalUserRedisEngine.Register()这里再次体现了高耦合低内聚思想，处理器是处理器，模型（redis的直接数据交互）是模型。
### 0626-14：00这里都差不多了，休息结束后开始画拓扑图理清思路