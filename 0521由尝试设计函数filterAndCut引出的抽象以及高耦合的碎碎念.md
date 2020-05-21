### 一直没有完美的尝试一次抽象重构，希望这次可以。
### 这个函数主要负责Transfer原始数据包的数据验证与切口，这个数据包是最为原始的数据。
### 以一个场景举例，如果包内的数据反编译后是一个json结构体，结构体内第一个元素是一个需要CRC校验的字符串，第二个是一个需要LEN校验的字符串，第三个是一个需要先CRC校验，再LEN校验的字符串，第四个又是一个未反编译的结构体，这个未反编译的结构体内部第一个元素是一个需要CRC校验的字符串，第二个是一个需要LEN校验的字符串，第三个是一个需要先CRC校验，再LEN校验的字符串，第四个又是一个未反编译的结构体。。。。
### 由此看出CRC校验，LEN校验，字符串切割，字符串反编译是4个独立，地位平等的功能模块，需要拆分成4个/*I*/类函数，再去设计包含他们的独立函数或Transfer的方法进行排列组合
### golang如何在对TCPConn进行Read的时候能够对它进行Write
### https://www.golangtc.com/t/55ed7ed3b09ecc47820000cf
### 细致分析以下conn以及conn.read():
### read方法的完整形式是：

    func (c *conn) Read(b []byte) (int, error) {
        if !c.ok() {
                return 0, syscall.EINVAL
        }
        n, err := c.fd.Read(b)
        if err != nil && err != io.EOF {
                err = &OpError{Op: "read", Net: c.fd.net, Source: c.fd.laddr, Addr: c.fd.raddr, Err: err}
        }
        return n, err
    }
可返回b字节数组的总长度，所以将Transfer 结构体模型内添加一个ipresentLen属性，他会与Buf [8096]byte 实时保持同步
