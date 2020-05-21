### https://blog.csdn.net/weixin_33924220/article/details/92574006
### 关于在哪个环节使用字节序函数：
### 无论是encoding/binary的read/write方法，还是conn的read/write方法，read/write的本质其实是实现了二进制的序列化与反序列化功能，可以用字符串的json序列化与json反序列化等价理解他：
### 如ioTest := bytes.NewBuffer(make([]byte,0,1024))；binary.Write(ioTest,binary.LittleEndian,uint32(10))；是先声明一个字节数组ioTest，在将一个32为int整形数值10以小端模式序列化至ioTest字节数组内。其中uint32(10)也可以替换成"abc"，golang已经通过接口实现了相关功能，这里的是write,是数据类型int->[]byte或string->[]byte的标准序列化过程，同理read则是标准的反序列化过程
### 或者说，数据的最原始形态是[]byte，让任何一种高级数据类型，如int，float，string转化成[]byte的最原始形态，需要这种先选好大小端的序列化方式
### []byte这种原始的形态才可进行tcp，socket的数据传输，或者进行硬盘交互等io操作，如储存到硬盘的文本文档格式
### 任何一种语言如c++都是有io的相关读写函数，本质上都是这种先进行二进制的序列化与反序列化，之后再去进行io的写/读操作
