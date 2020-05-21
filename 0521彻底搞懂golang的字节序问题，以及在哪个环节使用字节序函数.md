### https://blog.csdn.net/weixin_33924220/article/details/92574006
### 关于在哪个环节使用字节序函数：
### 无论是encoding/binary的read/write方法，还是conn的read/write方法，read/write的本质其实是实现了二进制的序列化与反序列化功能，可以用字符串的json序列化与json反序列化等价理解他：
### 如ioTest := bytes.NewBuffer(make([]byte,0,1024))；binary.Write(ioTest,binary.LittleEndian,uint32(10))；是先声明一个字节数组ioTest，在将一个32为int整形数值10以小端模式序列化至ioTest字节数组内。其中uint32(10)也可以替换成"abc"，golang已经通过接口实现了相关功能，这里的是write,是数据类型int->[]byte或string->[]byte的标准序列化过程，同理read则是标准的反序列化过程
### 或者说，数据的最原始形态是[]byte，让任何一种高级数据类型，如int，float，string转化成[]byte的最原始形态，需要这种先选好大小端的序列化方式
### []byte这种原始的形态才可进行tcp，socket的数据传输，或者进行硬盘交互等io操作，如储存到硬盘的文本文档格式
### 任何一种语言如c++都是有io的相关读写函数，本质上都是这种先进行二进制的序列化与反序列化，之后再去进行io的写/读操作

### 这里有另外一个例子，可以比较套接字与文件本地储存之间的区别：
### https://www.cnblogs.com/wanjch/p/11502464.html
### 其中：
    var i uint32 = 1234
    fmt.Printf("%b\n", i)
    i = 0x4d2
    fmt.Printf("%d\n", i)
    fmt.Println("-------------------")
    buf := make([]byte, 4)
    binary.BigEndian.PutUint32(buf, i)
    for _, b := range buf {
        fmt.Printf("%b\n", b)
    }
    输出：

    10011010010 
    1234
    -------------------
    0
    0
    100
    11010010
### 可以看出这里是针对存在于内存中的[]byte,也就是内存中，硬盘中，套接字都可以兼容保存，传输的数据格式
### 这是也是套接字需要装入后允许发送的指定格式。而golang中文件的读写（os）则有细微的不同，os.openfile可以打开生成一个*File文件：
    func Open(name string) (file *File, err error)　　　//打开一个文件，返回文件描述符，该文件描述符只有只读权限．他相当于
    func OpenFile(name string, flag int, perm FileMode) (file *File, err error)　//指定文件权限和打开方式打开name文件或者create文件
### File数据类型自动完成了各种内存变量转换为[]byte的过程，写入后直接关闭即可保存本地文件，也就是省去了上面所说的生成[]byte的步骤，这点是与套接字最大的不同，套接字很多时候需要自助根据使用环境的不同，手动将各种变量类型转化为[]byte再去发送
### 补充:
### 对于打开后File文件的写入操作：
    func main() {
        file, _ := os.Create("tmp.txt")
        a := "hellobyte"
        file.WriteAt([]byte(a), 10)      //在文件file偏移量10处开始写入hellobyte
        file.WriteString("string")　　//在文件file偏移量0处开始写入string
        file.Write([]byte(a))                //在文件file偏移量string之后开始写入hellobyte，这个时候就会把开始利用WriteAt在offset为10处开始写入的hellobyte进行部分覆盖
        b := make([]byte, 20)
        file.Seek(0, 0)          　　　　//file指针指向文件开始位置
        n, _ := file.Read(b)
        fmt.Println(string(b[:n]))  //stringhellobytebyte，这是由于在写入过程中存在覆盖造成的
    }
### 由此可以看出，提供了现成的WriteAt()，WriteString()等函数，内部已经封装好大小端的设置问题
### 或者说，文件的读写并不需要太多考虑大小端问题，而文件的传输必要的时候则需要考虑