### golang里重写分为“简单”重写和“复杂重写”两种
### 前者的重写操作是围绕结构体展开，后者是围绕接口展开：

### 如：
    type reverse struct {
        Interface
    }

    // 重写(override)
    func (r reverse) Less(i, j int) bool {
        return r.Interface.Less(j, i)
    }

    //参数是接口类型，但是传入的是某一大类结构体（都实现了某个接口的）
    //返回的是内部字段为接口的新结构体
    func Reverse(data Interface) Interface {
        return &reverse{data}
    }
### 与：
    type reverse struct {
        Array
    }

    // 重写
    func (r reverse) Less(i, j int) bool {
        return r.Array.Less(j, i)
    }

    //参数是某个结构体的实体
    //返回的是内部字段为某个结构体的实体的新结构体，
    func Reverse(data Array) Interface {
        return &reverse{data}
    }

### 作对比,可以说，后者只是重写了Array这个结构体的方法
### 前者是重写了实现了Interface这个接口，所有结构体的方法，其中包括了Array

### 可以这么概括，基于“包裹某个结构体”的结构体的方法的重写操作，只能重写只针对这个结构体的方法
### 基于“包裹某个接口”的结构体的方法的重写操作，能重写所有实现了这个接口的结构体的方法：
    func main() {
        arr := Array{1, 2, 3}

        rarr := Reverse(arr)
        //如果设计成“包裹某个结构体”那么这里只可以传入arr（Array这种结构体）
        //如设计成“包裹某个接口”那么这里就可以传入所有实现了这个接口的结构体了

        fmt.Println(arr.Less(0, 1))
        fmt.Println(rarr.Less(0, 1))
    }

### 出现的Reverse结构体包裹了什么就可以重构什么，包裹的内容只有两种，一种是某一个struct，一种是某一类struct 
### 在团队协作中，前者是下游程序员经常做的，后者是上游程序员经常做的
### java的接口只负责程序员先为自己“分配任务”，然后在用类去实现的，如果版本更新，再去写一个个的新类就好，在实际运用上，当修改代码时可以不影响整体的编程思路，也是培养程序员正确编程思路的好方式。我在写golang代码时也是可以这么做的
### 而java的继承，也挺有意思的，但开一片文章细说吧