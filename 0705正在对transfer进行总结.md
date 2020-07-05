### 单独创建了两个go文件，一个用来处理io，一个用来处理user
### 这两个分别对应了两个验证需求，一个是io的crc校验需求（已有成型函数crcFilter）
### 于是crcFilter()方法与io的readIOPkg()在同一.go文件中，这种设计是正确的
### 接下来位user设计lenFilter()方法，符合高耦合低内聚思想