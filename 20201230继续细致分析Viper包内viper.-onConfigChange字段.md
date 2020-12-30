### 先展示下案例函数：
    func (p *SingleViper)watching() {
	p.V.WatchConfig()
	p.V.OnConfigChange(func(e fsnotify.Event) {
				  
		fmt.Println("Config file changed:", e.Name)

		err := p.V.ReadInConfig() // 搜索路径，并读取配置数据

		if err == nil {
			p.OneViperConfigChangedCh <-p.NameWithPathAndSuffix
			fmt.Println("Success reset config file")
			return
		}else{
			fmt.Println("Fatal reset config file:",err)
			return
		}
	})
    }

### 首先不能直接去p.V.OnConfigChange = func(e fsnotify.Event) { fmt.Println("Config file changed:", e.Name)}
### 因为V的内部根本不存在 OnConfigChange变量
###  只存在私有的onConfigChange变量，以及OnConfigChange方法和OnConfigChange函数
#  因此大神的设计模式是这样的：
###  私有变量通过名称相同，但首字母大写的公有方法实现初始化
###  同时为了匹配单例模式，单例函数(非方法)与viper结构体的OnConfigChange方法名称一致，我一直也在用这种设计模式

###  大神这种设计模式的目的只有一个，就是给使用者暴露一个自定义函数
###  为了实现这个目的这个函数必须定义在结构体内部，而不能把他设计成这个结构体的方法
###  同时这也是借助了闭包的特性实现的，因为当使用者具象化这个函数的具体功能后
###  该函数就会以函数变量的形式存在于结构体内部了，也就是一个内部字段
###  等同于在一个方法内部使用了闭包
###  或者说，一个方法内部的闭包函数对象，都可以把转移成结构体自身的内部字段
###  这样会变得十分优雅，也是函数变量的意义与价值所在

### 另一方面，似乎可以把闭包技术直接理解成函数变量技术，这两个东西是等价的
### 或许之前的c++或js，先发明出了闭包，慢慢的演化成为了函数变量，他们之间是先后顺序的进化关系，以后或许可以不去考虑闭包思想了
### 而变成了函数变量的使用方式，或者，闭包是函数变量的特性只一
### 同时也要记住，他可以暴露一个让使用者自定义函数的窗口

###  Ps:OnConfigChange方法虽然没有在变量名上表达出Set、Init等初始化意图,但是其的功能只有一个，那就是初始化viper.onConfigChange这一私有字段,以后我也这么写就好，变量名不用加Set、Init之类的