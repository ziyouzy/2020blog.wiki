### 他也涉及到了通用数据结构体的设计模式
>https://www.cnblogs.com/nooft/p/12765698.html
### handler似乎和dao类似
### dao是用来和数据库交互的，他可以向数据库录入数据，也可以从数据库取出数据，以及加工数据
### handler是用来与线程间的数据共享管理模块交互的
### 更确切的说，他是为了实现跨线程的数据共享，从而诞生的数据交互工具，这方面在andriod编程体现的尤为突出
### 可以设想如果是用数据共享实现通信的设计思路，是不是很有必要存在一个这样的工具
### 还有一些更为宏观的解释：
### “在urbandictionary网站里，handler还有一个更具体的意思是“Responsible for making sure that the talent knows when they are to perform, where they are to perform, and what time they are to be there.”意思是确保有才能的人知道在何时何地如何去展示，对应的，在计算机领域，就是确保资源合适的调度和利用。在操作系统或某些程序和程序语言中，句柄本身可以理解成像指针的一个东西，它指向某些资源（可以是函数，内存等等）。“