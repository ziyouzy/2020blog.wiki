### 我或许必须用流水线模式去重构了，核心文章：
>https://blog.csdn.net/m0_43499523/article/details/86483484?utm_medium=distribute.pc_aggpage_search_result.none-task-blog-2~all~first_rank_v2~rank_v25-1-86483484.nonecase&utm_term=golang%20%E5%8A%A0%E9%94%81%20%E7%AE%A1%E9%81%93
### 他的三篇子文章同样重要：
    Golang并发模型：轻松入门流水线模型
    Golang并发模型：轻松入门流水线FAN模式
    Golang并发模型：并发协程的优雅退出
### 先搞明白一个知识点：
### 创建返回值为<-chan与chan<-以及chan的区别如下：
    首先这三个属于三个不同的数据类型
    第一个为只读
    第二个为只写
    第三个为读写
### 接下来就能看懂一个最为简单的流水线模式演示了：
    1package main
    2
    3import (
    4    "fmt"
    5)
    6
    7func producer(nums ...int) <-chan int {
    8    out := make(chan int)
    9    go func() {
    10        defer close(out)
    11        for _, n := range nums {
    12            out <- n
    13        }
    14    }()
    15    return out
    16}
    17
    18func square(inCh <-chan int) <-chan int {
    19    out := make(chan int)
    20    go func() {
    21        defer close(out)
    22        for n := range inCh {
    23            out <- n * n
    24        }
    25    }()
    26
    27    return out
    28}
    29
    30func main() {
    31    in := producer(1, 2, 3, 4)
    32    ch := square(in)
    33
    34    // consumer
    35    for ret := range ch {
    36        fmt.Printf("%3d", ret)
    37    }
    38    fmt.Println()
    39} 
    结果： 

    1➜  awesome git:(master) ✗ go run hi.go
    2  1  4  9 16
### 从该例子可以总结出，每个函数的参数表不定，但是返回值都是一个管道
### 现在是函数，到了实际应用时就会编程某个功能性对象的方法了，但是目前看来，标准的套路或者规范是：
### 返回一个管道的指针，而不是让某个对象仅仅负责数据加工，规则是，加工好数据后，封装成一个管道，但是这个管道可以是个只作为返回值的临时变量，而下游的对象如果想接收这个管道的传递，按理来说需要在结构体内部存在属于他自己，接收上游管道指针的字段
### 于是乎，根据目前的规则，envoler结构体内部应该存在一个管道字段，这个管道是一个数据“流入”接收者的身份，而数据“流出”的发送者可以是某个方法内部的临时管道
### 然而问题来了，管道所储存数据一定会是个物理节点结构体，当然了我明白肯定需要取结构体的指针传递进取
### 但是问题在于实际的操作不会是仅仅的传递数据那么简单，因为结构体的类型也是不同的
### 还是梳理下大致流程吧：
### 比如当通过udp拿到一个待解析的字符串时，就不需要第一步立刻开携程了，而是第一部先把数据存入当前对象线程（应该会是主线程）的管道
### 这是的chan或许是这样的类型：make(chan []byte)
### 然后会调用phyNode包，的参数类型为make(chan []byte)的方法，其方法内部会进行演示里所示的多线程操作
### 之后这个方法或许会返回这样的类型：make(chan []phyNodeStruck)
### 到这里，假设evoler包与phyNode包是独立的两个包
### 则之后就需要将数据类型为chan []phyNodeStruck的数据作为参数传入evoler实体的某个方法了
### 于是乎，对于evoler包内部，必然会先引入phyNode包，才能实现其业务需求，要不然就只能返回空指针了
### 再之后的下游，如果需要继续进行数据流动，则每个下游的包都需要引入他上游的包
### 真的需要这样吗？