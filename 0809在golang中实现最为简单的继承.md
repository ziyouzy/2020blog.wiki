### 如果一个struct嵌套了另一个匿名结构体，那么这个结构可以直接访问匿名结构体的方法，从而实现继承
### 如果一个struct嵌套了另一个【有名】的结构体，那么这个模式叫做组合
### 如果一个struct嵌套了多个匿名结构体，那么这个结构可以直接访问多个匿名结构体的方法，从而实现多重继承
### 如：

    /*基类Car*/
    type Car struct {
        weight int
        name   string
    }

    func (p *Car) Run() {
        fmt.Println("running")
    }

    /*子类Bike包含Car类型的匿名结构体从而实现继承*/
    type Bike struct {
        Car
        lunzi int
    }

     /*子类Train同样包含Car类型的匿名结构体从而实现继承*/
    type Train struct {
        Car
    }

    /*该函数实现了golang的一个默认接口，让调用该结构体可以自动返回其名称*/
    func (p *Train) String() string {
        str := fmt.Sprintf("name=[%s] weight=[%d]", p.name, p.weight)
        return str
    }

    func main() {
        var a Bike
        /*Bike子类没设计方法，只能对属性进行赋值操作，但可以调用其基类的Run()方法，体现出了继承的特性*/
        a.weight = 100
        a.name = "bike"
        a.lunzi = 2
        fmt.Println(a)
        a.Run()

       /*Train*/
        var b Train
        b.weight = 100
        b.name = "train"
        /*同样先调用了基类方法*/
        b.Run()
        /*因为实现了golang的默认接口，所以这里相当于调用了子类的func (p *Train) String() string {}方法*/
        fmt.Printf("%s", &b)
    }
### 这就是golang继承的特性体现