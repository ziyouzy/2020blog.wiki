### 探讨两个函数：
    p.V.OnConfigChange(func(e fsnotify.Event) {xxx})
    p.V.WatchConfig()
### 后者是功能性函数，内部会调用结构体V的内部字段onConfigChange()
### 而前者其实是个初始化函数，用户自定义好一个函数，然后赋值给结构体V的内部字段onConfigChange()
### 因此这两个是存在先后顺序的
### 也就是调用WatchConfig()前应该先完成内部字段onConfigChange()的初始化，也就是应该先执行p.V.OnConfigChange(func(e fsnotify.Event) {xxx})
### 虽然说WatchConfig()执行后也不会立刻调用p.V.WatchConfig()，但是写代码要尽量优雅
# 真正执行OnConfigChange()的触发器是一个从fsnotify包传来的管道，具体可看：
    https://github.com/spf13/viper/blob/master/viper.go    //345行左右的位置
### 其实现在也不难理解，不过fsnotify包采用了一个基于双管道返回值的新设计模式，也是我需要好好学习研究的
### 据说学会后用到项目里会的别香