
    type Transfer struct {
        //分析它应该有哪些字段
        Conn net.Conn
        Buf [8096]byte //这时传输时，使用缓冲
    }


    func (this *Transfer) ReadPkg() (mes message.Message, err error) {
        //buf := make([]byte, 8096)
        fmt.Println("读取客户端发送的数据...")
        //conn.Read 在conn没有被关闭的情况下，才会阻塞
        //如果客户端关闭了 conn 则，就不会阻塞
        _, err = this.Conn.Read(this.Buf[:4])
        if err != nil {
            //err = errors.New("read pkg header error")
            return
        }
        //根据buf[:4] 转成一个 uint32类型
        var pkgLen uint32
        pkgLen = binary.BigEndian.Uint32(this.Buf[0:4])
        //根据 pkgLen 读取消息内容
        n, err := this.Conn.Read(this.Buf[:pkgLen])
        if n != int(pkgLen) || err != nil {
            //err = errors.New("read pkg body error")
            return 
        }
        //把pkgLen 反序列化成 -> message.Message
        // 技术就是一层窗户纸 &mes！！
        err = json.Unmarshal(this.Buf[:pkgLen], &mes)
        if err != nil {
            fmt.Println("json.Unmarsha err=", err)
            return 
        }
        return
    }


    func (this *Transfer) WritePkg(data []byte) (err error) {
        //先发送一个长度给对方
        var pkgLen uint32
        pkgLen = uint32(len(data)) 
        //var buf [4]byte
        binary.BigEndian.PutUint32(this.Buf[0:4], pkgLen)
        // 发送长度
        n, err := this.Conn.Write(this.Buf[:4])
        if n != 4 || err != nil {
            fmt.Println("conn.Write(bytes) fail", err)
            return 
        }

        //发送data本身
        n, err = this.Conn.Write(data)
        if n != int(pkgLen) || err != nil {
            fmt.Println("conn.Write(bytes) fail", err)
            return 
        }
        return 
    }
### 无论在read还是write中，Buf[]都是用来进行临时储存操作的，或者说只是个“杯子”，设计他的本意不是用来固定储存某一种液体，而更像是一个用完一次连刷干净都没必要的脏杯子，他所处的环境就是个经常需要盛满，倒掉，盛满，倒掉的环境，需要他的时候就用，这次临时装的是可乐，下次可能就会换成雪碧了。
### 是我之前对他的认知发生了错误，之前基于这错误的认知设计了错误的代码逻辑（我自己的Transfer结构体），我要找个安静的地方去修改代码了(尽快去修改重构我自己的Transfer结构体)