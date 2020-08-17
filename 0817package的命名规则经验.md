### 比如，某个目录下创建了一个.go文件：
### “testpkgname.go”内部需要设定该文件属于哪个包，在这里我感觉需要设定为这个.go文件所在文件夹的名字：
### 如"testpkgname/testpkgname.go"则需设定为"package testpkgname"
### 如另外存在"testpkgname/conf.go"则conf.go内依然需要设定为"package testpkgname"
### 因为在.go文件内书写"package testpkgname"的时候，都可以对照着抄写ide左侧工具栏所显示的其所在文件夹名称，会很省事，不容易乱