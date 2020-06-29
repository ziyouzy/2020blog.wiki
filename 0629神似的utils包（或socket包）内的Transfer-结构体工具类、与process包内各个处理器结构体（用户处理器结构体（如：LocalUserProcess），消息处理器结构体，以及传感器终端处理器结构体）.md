### 神似意为着某种意义上的等价
### Transfer 结构体只负责两件事：对net.Conn的读与写操作，除此之外，并不包含对数据的序列化与反序列化操作
### 不过目前我设计的模式，他会包含对原始字节数组的crc校验工作，而这里结合我所新学到的内容，设计思路需要改进：
### Transfer应该依然属于utils包，同时crc校验也属于utils包，设计思路其实和之前的Processor.ProcessKeeper() 与Processor.assertionAndProcessMes()反而是一样的
### 应该设计成，去实现一次“高耦合低内聚式代码段折叠”
### 回归正题：
### 对net.Conn的读取操作统一都是在ProcessKeeper() 内使用Transfer工具结构体直接完成的
### 宏观上，对net.Conn的写操作是在assertionAndProcessMes()内通过使用Transfer完成，视觉上看虽然是内外层关系，但是其实只是一次同级处理(asertionAndProcessMes()存在于ProcessKeeper() 内部只是一种高耦合低内聚的视觉折叠，代码设立思路上是平级的)
### 而微观上，在assertionAndProcessMes()中进行了数据流向控制后（switch分支内部）
### 每个流控分支都根据需求不同实例化了对应的处理器结构体，在各个处理器结构体的方法内部，才去实例化并使用了Transfer工具结构体
### 某些处理器的方法最后也并没有去调用Transfer工具结构体，因为某些业务需求并不需要返回给客户端数据
### 所以最开始所说的“神似”或“等价”并不成立
### transfer只是一种业务末端所需的功能较为单一的工具；
### 而process包内各个处理器结构体以及其各个方法的功能较为复杂且重要，根据需求不同，某些方法会去使用到transfer工具结构体，某些方法则并不需要
### 总结：
### ProcessKeeper() 和某个处理器所属的某些方法都会用到transfer工具结构体，但是他们在代码逻辑地位上是有比较大差别的：
### transfer其实的地位较低，就像是数据类型“int”一样，仅仅是如果需要他就去创建并使用罢了
### 并不神似！