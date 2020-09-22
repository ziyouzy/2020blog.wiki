### TCPHandler的内部字段本该是这样:
    {
        RecvCh
        SendCh
        net.Conn
    }
### 但是由于业务需求，需要为其加入一个IPhyEntityCh
### 为了降低堆TCPHandler的侵入性，为整体工程与模块解耦合，似乎需要实现一次装饰者模式从而实现
    {
        RecvBytesCh
        SendBytesCh
        net.Conn
        RecvIPhyEntityCh
    }
### 的状态
### 因为TCPHandler的内部构造不该是
    {
        SendBytesCH
        net.Conn
        RecvIPhyEntityCh
    }
### 这样的形态相当于砍掉了其存粹的数据接收管道，就不是一个真正意义上的TCPSocket底层模块了
### 就无法顺利的用到其他项目里了
### 一切的基础是需要首先实现纯粹的TCPSocket底层构造：
    {
        RecvBytesCh
        SendBytesCh
        net.Conn
    }