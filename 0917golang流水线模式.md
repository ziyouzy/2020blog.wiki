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