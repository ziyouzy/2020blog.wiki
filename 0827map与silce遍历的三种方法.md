### map遍历key
    func main() {
        var mymap map[string]string

        mymap = map[string]string{"1a": "Very", "2b": "good", "3c": "day"}

        for one := range mymap {
                fmt.Println(one)
        }

    }

### map遍历value
    func main() {
        var mymap map[string]string

        mymap = map[string]string{"1a": "Very", "2b": "good", "3c": "day"}

        for _,value := range mymap {
                fmt.Println(value)
        }

    }
### map遍历key-value
func main() {
        var mymap map[string]string

        mymap = map[string]string{"1a": "Very", "2b": "good", "3c": "day"}

        for key,value := range mymap {
                fmt.Println(key,":",value)
        }

}

### ----
### slice也是同一个使用规则，只不过key的值变成了固定的1，2，3，4这些int整形

### 同时要注意range会进行值(深度拷贝)，所以在循环内部改变value是无法影响到map或slice自身的。