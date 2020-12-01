### 其实他们都符合一个规律：
# 当没有被引用时系统会自动垃圾回收
### 不过有几个专门用来销毁对象的函数:
### 针对chan的close、针对map内部元素的delete（键值一起删除）、以后或许还会遇到更多
### 其实最复杂的场景莫过于timer与ticker的内建管道C了
### 其实这里可以引用c++中的“成员变量”来举例，也就是说，timer是一个结构体，而timer.C是这个结构体的内部字段，也就是成员变量
### 问题的本质在于，对象的生命周期与其内部成员变量生命周期之间的因果关系
### 其实对于timer的情况是和下面的情况一样的:
    type ex struct{
        conn net.Conn,
        i int
    }
### 对于这种情况，如果ex的生命周期彻底结束了（被销毁），往往成员变量i会立刻跟着被销毁，而conn则不会，因为很可能在生命周期外还存在着只向他的指针
### 当所有指向他的指针都不存在了他才会被销毁
### 同样的请看下面的例子:
    type ex2 struct{
        ch chan,
        i int
    }
### 如果ex2的生命周期结束，同时也没有任何指向ch的指针了，ch即使没被close，也会被自动销毁
### 其实也可以反过来说，如果一个管道无论在哪一层被主动close，都会把关闭事件传递给引用他的各个层，从而触发连锁反应，因此还是要在哪层创建的ch，在那层提前设计好close
### ------
# 如上两种的共通点是，对于成员对象是引用类型的情况会经常发生对象销毁后，其内部的引用类型成员变量会独立存在的情况，因此每次遇到了都要多思考一下析构逻辑
### 而对于timer.C也复合ex2的规律，不过区别在于timer.C不会存在被上层或者下层引用的情况，或者说这是十分不符合规矩，甚至是错误的用法。
### 同时他也不会随着timer.Slop()的执行而被销毁，同时for range timer.C的使用方式又会让其保持用只向他指针的状态，因此即使timer被销毁，他也并不会被销毁，除非for range被break后，for range所在的生命周期结束
### 下面的例子是个标准用法：
func XXX(){
    p.SMStimer =time.NewTimer(3 * time.Second)
    //消费者子携程
    go func(){
	for{
  	    select {
  		case <-p.SMStimer.C:
			fmt.Println("p.SMStimer已到，仅仅p.SMSAlarmIsReady变为了",p.SMSAlarmIsReady,time.Now().Format("20060102150405"))
			p.SMStimer.Reset(3 *time.Second)
		case <-p.quit:
			break
		}
	    }
	    p.SMStimer.Stop()
    }()
}()
### smstimer实例化后，其自身的生命周期结束存在两种情况：1.到XXX()函数结束为止;2.执行到了 p.SMStimer.Stop()这一样
### 但是无论哪种情况，如果有指针只向其内部的成员管道SMStimer.C，则都仅仅只会销毁SMStimer自身而不会销毁SMStimer.C
### 同时，在编程是需要确保SMStimer.C只在同层被引用，上面所描述的规矩。也就是说只有case <-p.SMStimer.C这句会引用到SMStimer.C,解引用的方式是跳出其所在for循环即可
### 于是上面所描述的事件顺序是：
# 1.因p.quit而跳出for循环->2.导致再也没有任何指针指向SMStimer.C管道了->3.p.SMStimer.Stop()彻底销毁SMStimer对象->4.销毁SMStimer对象的时也具备了同时销毁SMStimer.C的条件
### 总结完毕
