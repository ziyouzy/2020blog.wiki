### 图标里罗列了很多知识点，可以当作字典：
>https://www.zhihu.com/question/23335551/answer/37554609
### servlet，servlet容器，servlet生命周期，javaweb的基础介绍：
>https://www.cnblogs.com/wjlwo2ni/p/10825835.html
### java作用域(居然还四个？)
>https://www.jianshu.com/p/d0d42087711c
### 作用域从小到大为：PageContext（jsp页面），ServletRequest（一次请求），HttpSession（一次会话），ServletContext（整个web应用）。
### 那会话是啥？：相关文章
>https://www.cnblogs.com/whgk/p/6422391.html
### 会话似乎就是Cookie和Session，上面的文章详细的说明了他们具体是啥
### 而作用域似乎和上下文的关系很紧密，某些职能差不多的上下文会拥有共同的作用域，从而去解决某一类的业务需求
### 一个servlet生命周期会包含不同网页之间的跳转，他的作用域是ServletRequest，而他跳转了多少此页面，则必然会存在多少个PageContext作用域
### 于时问题来了
### 话说一个servlet生命周期会对应一个ServletRequest作用域，生命周期内很可能会跳转不同的页面，与是跳转了多少次就会存在多少个PageContext作用域吧？
### 那假如重复跳转5次相同的页面，那会存在5个PageContext作用域还是一个啊，因为网页是相同的

 