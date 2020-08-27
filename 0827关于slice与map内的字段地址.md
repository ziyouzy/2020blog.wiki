### 首先是slice，已经通过fmt.printf("%p",xxx)的方式验证了slice内各个元素的内存地址与slice自身的内存地址没有任何关联，不遵在slice第一个元素的内存地址就是silce自身的内存地址这一想象
### 同时，无论这个slice里是存的值还是指针，都遵顼这一规则
### 接下来实验一下map：
### 首先map的键值赋值方式是mymap["一"]=1；也可以通过mymap["1"]直接拿到value
    还可以使用语句:if value, ok := map[key]
    再或者就是使用遍历的方式获取了
### 另外需要注意，map需要先通过make初始化才能使用:
    mymap := make(map[string]teststruct) 正确
    var mymap map[string]teststruct 使用时会报错
### 拿到map某一个value的值后，无法获得这个值的地址，但是可以将value的类型设计成地址，如:
    mymap := make(map[string]teststruct)
    与其对应的
    mypointmap := make(map[string]*teststruct)
### 通过 if value, ok := map[key]所拿到的value可以打印指针，似乎是进行了深拷贝的原因
### 如果企图直接打印&maptest["一"]，无论value是值类型还是引用类型，都会失败
### map自身的地址始终可以打印，但是与通过value, ok := map[key]获取的值没有可比性，而又无法获得元素自身的地址，所以就无法进行比较了
### 可以相当于地址是不同的