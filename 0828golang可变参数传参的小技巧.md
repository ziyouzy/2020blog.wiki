### 如：
    slice := []int{1,2,3,4,6}

    func test(i ...int){
        fmt.Println(i)
    }

    func main(){
        test(slice...)
    }
### 其中，i ...int和slice...的区别在于，后者是语法糖，用来打散slice这个数组
### 也就是说，可变参数，传参的时候必须传入数据类型本身，而不可以是数据类型的数组形式
### 同时，可变参数在参数表中，必须处于最后一个的位置，这和java是一样的：
    func TestArgs(first int, arg ...interface{}){
}