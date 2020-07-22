### golang.socket的内层实现
### https://www.cnblogs.com/findumars/p/5624958.html

### 已确认socket.read默认是阻塞的

### 为啥需要接口：
### https://www.v2ex.com/t/493568

### 比较接地气的对接口的概括：
### https://blog.csdn.net/sunansheng/article/details/89527791?utm_medium=distribute.pc_relevant_t0.none-task-blog-BlogCommendFromMachineLearnPai2-1.nonecase&depth_1-utm_source=distribute.pc_relevant_t0.none-task-blog-BlogCommendFromMachineLearnPai2-1.nonecase

### -----

### 我实现了某个服务，你可以来调用我的服务，但是调用我的服务之前你必须满足某些约束（实现方法），才能调用我写好了这些服务。这个时候接口的作用就出来了，接口约束了你必须满足的前置条件。看完下面的代码，你就明白了：

    package main
 
    import (
        "fmt"
    )
 
    type Sorter interface {
    Len() int
    Less(i, j int) bool
    Swap(i, j int)
    }
 
    func Sort(x Sorter) {
    for i := 0; i < x.Len()-1; i++ {
        for j := i + 1; j < x.Len(); j++ {
            if x.Less(i, j) {
                x.Swap(i, j)
            }
        }
    }
    }
 
    type Xi []int
    type Xs []string
 
    func (p Xi) Len() int               { return len(p) }
    func (p Xi) Less(i int, j int) bool { return p[j] < p[i] }
    func (p Xi) Swap(i int, j int)      { p[i], p[j] = p[j], p[i] }
 
    func (p Xs) Len() int               { return len(p) }
    func (p Xs) Less(i int, j int) bool { return p[j] < p[i] }
    func (p Xs) Swap(i int, j int)      { p[i], p[j] = p[j], p[i] }
 
    func main() {
        ints := Xi{44, 67, 3, 17, 89, 10, 73, 9, 14, 8}
        strings := Xs{"nut", "ape", "elephant", "zoo", "go"}
        Sort(ints)
        fmt.Printf("%v\n", ints)
        Sort(strings)
        fmt.Printf("%v\n", strings)
    }
### 我已经实现好了排序方法，但是我不知道你会传入什么进行排序。于是我写了个接口，你只要实现了接口的全部方法，那么我就允许你调用我的服务，进行排序。

### -----
### 同样的例子更鲜明的存在于socket.conn实体和文件读写io实体。
### 对我来说，我可以直接自己diy设计一个等价于上面所示例子中的func Sort(x Sorter) 函数（服务），从而满足我个人未来所需的某种功能需求
