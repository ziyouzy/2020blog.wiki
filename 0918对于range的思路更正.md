### range可以自动感知管道的关闭，从而跳出所在的for循环
### 其实是感知close()这个函数，之前的理解还是有错误
# 由于没有close线程还是阻塞到了main生命周期的结束:
    func pipelinetest(c1 chan int,ex *string){
    
    go func(){
        fmt.Println("begin")
        fmt.Println("begin EXStr:",*ex)
        for  c := range c1{
            time.Sleep(time.Duration(2)*time.Second)
            fmt.Println("have to read c1 for test1:",c)
            fmt.Println("EXStr:",*ex)
        }
        fmt.Println("last!!!")//前面的range发现管道读取完毕，直接break了
    } ()
    
    for i:=0;i<10;i++{
        c1<-i
    }
    close(c1)
    fmt.Println("pipelinetest done")
    }
    }
# 于是我最后这么写，last!!!终于打印出来了
# 而且，close()函数更像是给管道插入了一个"结束标记"，而不是像c++的delete销毁这个管道
# 也不是说close会立刻结束该管道的所有正在进行的事务，而是等待该进行的事务都进行完在去"关闭"