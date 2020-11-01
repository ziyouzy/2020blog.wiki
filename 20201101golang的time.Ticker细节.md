### time.Ticker是定时器，而非计时器
### 从qTimer那边理解，定时器在理论上只应存在暂停方法，不应存在重置方法，计时器则相反
### 主流的使用方式是结合for循环和select:
    tick := time.NewTicker(1 * time.Second)
        for i := 0; i < 20; i++ {
            select {
            case ch <- i:
            case <-tick.C:
            fmt.Printf("%d: case <-tick.C\n", i)
            }    

            time.Sleep(200 * time.Millisecond)
        }
    close(ch)
    tick.Stop()
### 先说一个竞争问题:
### 当两个 case 条件都满足的时候，运行时系统会通过一个伪随机的算法决定哪个case将会被执行。所以当 tick.C 条件满足的那个循环，有某种概率造成 ch<-i 没有发送(虽然通道两端没有阻塞，满足发送条件)
### 解决方案：将tick.C的case单独放到一个select里面，并加入一个default（保证不阻塞）
    for
        select {
        case ch <- i:
        }

        select {
        case <-tick.C:
            fmt.Printf("%d: case <-tick.C\n", i)
        default:
        }

        time.Sleep(200 * time.Millisecond)
    }
### tick.C:
### nowTime:=<-myTicker.C(可以直接获取当前时间)
    case newTime :=<-myTicker.C :
        fmt.Println("xxx")
###  对于ticker.Stop()函数，只需要记住几点：
### 1.ticker.C是个管道，所以可以range他，range会自动监测迭代的管道是否关闭
### 2.出于对线程安全的考虑，ticker.Stop()函数只会停止向该管道写入内容，但是range不会监测到该管道的关闭，因此会存在线程阻塞，以及连锁效应导致的线程泄漏隐患
### 因此如果不需要用stop就不要用，同时遇到具体问题或场景再去具体分析吧，别忘了这个就行
#PS：当执行 tick := time.NewTicker(1 * time.Second)后定时器会自动开启