### 好文：
### https://blog.csdn.net/fanyun_01/article/details/53282676?utm_medium=distribute.pc_relevant_t0.none-task-blog-BlogCommendFromMachineLearnPai2-1.channel_param&depth_1-utm_source=distribute.pc_relevant_t0.none-task-blog-BlogCommendFromMachineLearnPai2-1.channel_param
### 可以简单的理解成qframe相比qwidget拥有更多的操作方法，从而方便程序员实现更多的视图与内部逻辑功能需求，同时，尤其是对视图的支持，如setStyleShee（）方法，qframe的功能远远强大于qwidget
### 同时他们的继承关系是：
### QPushButton,QLabel…（等其他视图逻辑控件） -> QFrame ->QWidget
### QWidget是Qframe的父类
### 而大部分其他的控件，Qframe是他们的父类，Qwidget是他们的超类
### 当然也可能会有一些零碎的控件会跳过Qframe直接继承Qwidget，但是等遇到的时候在去具体问题具体分析把