### 不说废话，直接上例子：
    func main(){
	t1 := time.NewTimer( 2 * time.Second)
	t2 := time.NewTimer( 3 * time.Second)
	startTime := time.Now()
	isTimeOut := false
	for !isTimeOut {
		select{
		case <-t1.C:
			fmt.Println("t1 exec")
			fmt.Println("执行间隔时间",time.Now().Sub(startTime).Seconds())
			//重新设置t2的到时时间
			t2.Reset( 2 * time.Second)
		case <-t2.C:
			fmt.Println("t2 exec")
			fmt.Println("执行间隔时间",time.Now().Sub(startTime).Seconds())
		case <-time.After(4 * time.Second):
			fmt.Println("time out")
			isTimeOut = true
		}
	}
    }
### 可以看到，和ticker一样，time.NewTimer执行后，计时器就开始计时了
### 他有Reset方法用来重置，也有Stop()方法用不用就在于你自己了
### Timer.C同样是个可以遍历的管道，同时一样要消息，如果遍历，Stop这个计时器不会让range自动退出