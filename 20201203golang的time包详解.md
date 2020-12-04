    https://www.jb51.net/article/158804.htm
### 讲的挺细致的，其中包含了time.Now().Unix()的数据类型：
    to time stamp

    func (t Time) Unix() int64
    func (t Time) UnixNano() int64
 
    fmt.Println(time.Now().Unix())
 
    // 获取指定日期的时间戳
    dt, _ := time.Parse("2016-01-02 15:04:05", "2018-04-23 12:24:51")
    fmt.Println(dt.Unix())
 
    fmt.Println(time.Date(2018, 1,2,15,30,10,0, time.Local).Unix())
    其他
    time 包还提供了一些常用的方法，基本覆盖了大多数业务，从方法名就能知道代表的含义就不一一说明了。

    func (t Time) Date() (year int, month Month, day int)
    func (t Time) Clock() (hour, min, sec int)
    func (t Time) Year() int
    func (t Time) Month() Month
    func (t Time) Day() int
    func (t Time) Hour() int
    func (t Time) Minute() int
    func (t Time) Second() int
    func (t Time) Nanosecond() int
    func (t Time) YearDay() int
    func (t Time) Weekday() Weekday
    func (t Time) ISOWeek() (year, week int)
    func (t Time) IsZero() bool
    func (t Time) Local() Time
    func (t Time) Location() *Location
    func (t Time) Zone() (name string, offset int)
    func (t Time) Unix() int64
### 各类时间戳以及换算:
    https://blog.csdn.net/mirage003/article/details/80822608