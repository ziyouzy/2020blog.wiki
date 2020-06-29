### 方法processkeeper()(err error)与方法assertionAndProcessMes(mes *message.Message)(err error)都属于结构体Processor
### 而Processor内包含Conn net.Conn字段，可以认为其继承了原生net.Conn的派生类，自己设计的派生类，当然最重要的是设计派生类的自定义方法，从而满足自己的业务需求
### processkeeper()和assertionAndProcessMes()就是当前业务所需的两个方法，他们都可以直接进行对net.Conn的操作
### 而对net.conn的操作遵循了“先读后写”原则，processkeeper()进行了“先读”，assertionAndProcessMes()进行了“后写”
### 而接下来是关键点：
### assertionAndProcessMes()与processkeeper()在逻辑上并不是“等价”的两个方法，processkeeper()在其函数体内部“包含着”assertionAndProcessMes()方法
### 这是我需要认真消化的全新的设计思路，之所以这么设计，必然有其原因：
### assertionAndProcessMes()函数体内的代码可以释放到processkeeper()函数体内部，但是processkeeper()函数体会变得十分冗长
### 或者在这里说的直白写，assertionAndProcessMes()之所以存在，是为了满足高耦合低内聚思想
### 观察一个特点：如果真将assertionAndProcessMes()函数体内的代码可以释放到processkeeper()函数体内部，那么对于net.Conn的读与写的调用就都是很直观，很容易理解的平级调用了：
    func (this *Processor) ProcessKeeper() (err error) {
	//循环的客户端发送的信息
	for {
		//这里我们将读取数据包，直接封装成一个函数readPkg(), 返回Message, Err
		//创建一个Transfer 实例完成读包任务
		tf := &utils.Transfer{
			Conn : this.Conn,<-----平级调用（读）
		}
		//先将raw解析成mes:
		mes, err := tf.AssertionAndReadPkg() <-----平级处理(读)
		if err != nil {
			if err == io.EOF {
				fmt.Println("客户端退出，服务器端也退出..")
				return err 
			}else{
				fmt.Println("readPkg err=", err)
				return err
			}
			
		}
		//再进行真正的事物处理
		//这个函数原型就在上面
		//err = this.assertionAndProcessMes(&mes)
		//if err != nil {
		//	return err
		//}

	        switch mes.Type {
		    case message.LocalUserLoginMesType :
		       //处理登录登录
		       //创建一个UserProcess实例
			    lup := &process.LocalUserProcess{
			    	Conn : this.Conn,<-----平级调用(写)
			    }
			    err = lup.ServerProcessLogin(mes)<-----平级处理(写)
		    case message.LocalUserRegisterMesType :
		       //处理注册
		           lup := &process.LocalUserProcess{
				Conn : this.Conn,<-----平级调用(写)
			    }
			    err = lup.ServerProcessRegister(mes) <-----平级处理(写)
		    case message.RemoteUserLoginMesType :
			//处理登录登录
			//创建一个UserProcess实例
			   rup := &process.RemoteUserProcess{
				 Conn : this.Conn,<-----平级调用(写)
			 }
			 err = rup.ServerProcessLogin(mes)<-----平级处理(写)
		     case "..."
	        }
    }
### 所以，processkeeper()与assertionAndProcessMes()之间的内外层关系，以及他们在其所处不同内外逻辑层分别对net.Conn的读写操作
### 只是将一个冗长的、倾向于面向过程的函数，使用高耦合低内聚编程思想，将他从面向过程修正到面向对象后，整体代码在视觉上的一种稍微复杂的体现
### 以后会经常遇到，本质只是一种代码设计的折叠，和数据流向控制并没有什么关系，这种代码设计的折叠也是我以后必须掌握的
### 看着虽然复杂，但是逻辑却很简单，只是做了一件事：结合高耦合低内聚思想对代码所做的一次修正，这也是会经常去做的那件事：面向过程->面向对象的修正过程
### 总之还是那句话：一个函数（方法）只作一件事，如果在函数体内写着写着，发现需要设计另一件事了，有先考虑去写一个新函数(方法)，然后在原函数中调用这个新的函数(方法)