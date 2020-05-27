### 使用 new 函数时，声明变量和分配内存并不需要放在一起，可以先声明一个变量，然后再通过 new 函数为之分配内存，比如下面的写法：
    var nick *Person
    nick = new (Person)