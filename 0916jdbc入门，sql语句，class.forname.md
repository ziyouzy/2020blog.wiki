### class.forname()是一种反射技术，参数传入驱动类对象所在的“路径位置”，其实就是各个driver类对象所在的.java文件
### 使用方法：
>Class.forName(driverClass)
>如加载MySql驱动
>Class.forName("com.mysql.jdbc.Driver")
>加载Oracle驱动
>Class.forName("oracle.jdbc.driver.OracleDriver")
### 这样就可以直接拿到DriverManager了，对他标准的使用方式是：
>Class.forName("com.mysql.jdbc.Driver");
>获得数据库连接:
>Connection conn = DriverManager.getConnection(URL, USER, PASSWORD);
>操作数据库，实现增删改查
>Statement stmt = conn.createStatement();//重点
>ResultSet rs = stmt.executeQuery("SELECT user_name, age FROM imooc_goddess");
### 学习一个关键词statement（stmt）->声明清单，报单，报告，评估报告，结算单，可以理解成一个工作本
### 他的本质是一种工具，可以在这个“报单”上“书写”需要执行的sql并执行，目前看来其不存在列队机制
### 有些迷茫的jdbc单例模式：
>https://blog.csdn.net/qq_41396507/article/details/95805169?utm_medium=distribute.pc_relevant.none-task-blog-title-1&spm=1001.2101.3001.4242
### 我还是先研究下单例模式的线程安全了
# 恩，不错，超好的文章：
>http://www.mamicode.com/info-detail-2748087.html
好文：
>https://www.cnblogs.com/xll1025/p/11366233.html