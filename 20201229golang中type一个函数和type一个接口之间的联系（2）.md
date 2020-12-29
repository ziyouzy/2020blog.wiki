### 继续拿这个函数变量探讨问题：
	collectOneClientMsg := func(oneClientCh chan []byte,ip string) {
		//某一个客户连接的销毁，该事件最终会让这个函数销毁，但不会影响更上层了
		defer wg.Done();        defer delete(p.ConnMap,ip);        defer fmt.Println("该设备5秒无应答，连接将会从map中删除：",ip)
		for b := range oneClientCh{/*阀门*/
			ch <-b
			//fmt.Println("设备在线：",p.ConnMap[strings.Split(ip,":")[0]])
		}
	}
### 这里其实是两个步骤:
        var collectOneClientMsg func(chan []byte,string)
        collectOneClientMsg =func(oneClientCh chan []byte,ip string) {
		_ =ip
		for b := range oneClientCh{/*阀门*/
			_ = b
		}
	}
	ch := make(chan []byte)
	collectOneClientMsg(ch,"test")
### 这样是可以编译通过的，如果把参数表内末尾的ip string换成ip int则会编译出错，神似接口赋值
# 其实更像这个！！！！
	var i int 
	i =12
### 如果把var去掉则会编译报错，但是如果作为结构体内字段则是可以的：
    type testS1 struct{
        i int
        j int
    }
### 于是照搬这个逻辑也就能理解大神所写的了:
    type viper struct{
        onConfigChange func(fsnotify.Event)
    }

# 真他马香！！！！

# ps:
	type testF func(int,int)error

	type testS struct{a int; b int}

	type testI interface{F1(int)error;  F2()string}
### 这几个定义的都是数据类型，而不是变量，和定义变量不同，就算数据类型不是用也可以编译通过，而不像定义变量那样必须用_吞掉才行