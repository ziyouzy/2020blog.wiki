### 首先看书写方式：
### 接口：
    type I interface{
        func Add(int)err
        func Sum(int, int)err
    }

### 函数：
    type F func(int)err

### 他们的共通点是，他们（i与f）都可以作为一个参数类型（如int，string）在一个新的函数的参数表里使用，如：
    func newFuncI(i I){
        //业务逻辑
    }
    
    或
 
    func newFuncF(f F){
        //业务逻辑
    } 
### 如果说接口是某一类结构体的超集，那么后者就是某一类函数的超集
### 于是不难看出后者在使用逻辑上也会与前者有很多惊人的相似之处

### 不过学习viper包，以及golang独有的单例模式时出现了如下用法：
    func OnConfigChange(run func(in fsnotify.Event)) { v.OnConfigChange(run) }
    func (v *Viper) OnConfigChange(run func(in fsnotify.Event)) {
	v.onConfigChange = run
    }
### 可以看到参数表直接为run func(in fsnotify.Event)也是可以的，也可以直接形成一种超集模式从而让"外观"相同，"内在"不同的函数作为参数导入。

### 于是这里就引出了type与var的区别了，type与var的关系，就好比int与12的关系一样，因此可以总结出如下规则
### type testF func(int,int)err是可行的，但是不能是var testF func(int,int)err，也不能是var testF = func(int,int)err
### 而var testf =func(int,int)err{//逻辑}(1,2)是可行的，这句话其实可以拆分成3件事：
    1.定义了一个匿名函数
    2.运行了这个匿名函数
    3.将函数的返回值赋值给了testf变量
### 因此在这波操作后testf就仅仅是变成了一个error数据类型的值，根本没有用到闭包的使用逻辑，同时这个匿名函数本身由于没有名字(testf是error类型的变量名)，因此也就没法再去调用他，也就是说他没有任何的复用性
### 而需要注意的问题是，他在外观上和闭包的书写方式有些相似，不要搞混他们！
### 接下来演示下闭包：
	m :=199
	var testf2 =func(a int, b int)error{

		if m ==199 {m =299;    return errors.New("m 是199")}
		if m !=199 {return errors.New(fmt.Sprintf("%s%d", "m 不是199,而是", m))}

		if a ==0||b==0 {return errors.New("a与b都不能为0")}
		fmt.Println("a:",a,"b:",b)

		return nil
	}

	fmt.Println("type:", reflect.TypeOf(testf2), "value:", testf2(1,2))
	time.Sleep(5*time.Second)
	fmt.Println("type:", reflect.TypeOf(testf2), "value:", testf2(1,2))

### 区别在于如果匿名函数书写结束后没有通过(1,2)的方式立即执行，则testf2就会变成一个真正意义上的函数变量，同时也会具有闭包的特性
### 同时m作为闭包作用域外层的变量，作用域内部对他进行修改会直接影响到他自身的值，不存在值拷贝的操作，这本身就是闭包的重要特性，没有他的话就谈不上状态保持，js也就没法去实现伪面向对象了
### 总结下知识点：
    1.匿名函数立即执行以及其返回值&闭包之间的区别
    2.type testF func(int,int)err与var testF func(int,int)err之间的区别
### var无非是用来做1所说的两种操作，本质上是赋值一个匿名函数的返回值，或者设计一个待执行的匿名函数，并不设计抽象，超集这些语言特性上的业务逻辑
### 而type就不同了，他是和interface一套的东西
### 现在已经彻底闹明白了逻辑关系，接下来继续通过viper去研究他的使用方式把
