### 比如一个redis引擎文件夹，这个文件夹如果有能力设计成兼容多个项目（多个项目可以共同调用这个包，也就是文件夹）这样是比较符合低耦合高内聚思想的，是很清晰的思路。
### 比如这个项目，redis包的函数都是public类型，而在main包中的redis.go文件，进行了对其的私有化处理：

    main/main.go-11行附近：
    func initRedis() {
	//当服务器启动时，我们就去初始化我们的redis的连接池
	initRedisPool("localhost:6379", 16, 0, 300 * time.Second)
	//这里的pool 本身就是一个全局的变量
	//这里需要注意一个初始化顺序问题
	//initPool, 在 initUserDao
	if model.MyNodeRedisEngine,ok := model.NewUserRedisEngine(pool,model.NODE_MODE).(*NodeRedisEngine);!ok{
		panic("NodeRedisEngine初始化失败")
	}
    }
    main/redis.go-10行附近：
    func initRedisPool(address string, maxIdle, maxActive int, idleTimeout time.Duration) {
	pool = &redis.Pool{
		MaxIdle: maxIdle, //最大空闲链接数/redigo
		MaxActive: maxActive, // 表示和数据库的最大链接数， 0 表示没有限制
		IdleTimeout: idleTimeout, // 最大空闲时间
		Dial: func() (redis.Conn, error) { // 初始化链接的代码， 链接哪个ip的redis
		return redis.Dial("tcp", address)
		},
	}
    }
### pool = &redis.Pool{}
### redis.Pool{}是redigo第三方orm内的pubilc类型，而“pool = &redis.Pool{}”这一过程就是将其私有化为只属于我自己这个项目的private类型。
### 这是一个很标准，很重要的范式，以后我自己设计的类，如socket包，每个新项目的调用方式都应该遵循这个规则