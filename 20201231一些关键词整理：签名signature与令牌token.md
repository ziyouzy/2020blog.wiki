### java中给接口添加签名的两篇文章
    https://www.cnblogs.com/hujunzheng/p/9725168.html
    https://www.cnblogs.com/hujunzheng/p/10178584.html
### 但是对签名的本质解释的不够透彻，而这篇签名与令牌的对比文章则很好理解：
    https://blog.csdn.net/qq_28846707/article/details/109513865
### 而这篇文章介绍了token+sign的标准使用套路
https://blog.csdn.net/weixin_30471065/article/details/97872961?utm_medium=distribute.pc_relevant.none-task-blog-BlogCommendFromMachineLearnPai2-2.control&depth_1-utm_source=distribute.pc_relevant.none-task-blog-BlogCommendFromMachineLearnPai2-2.control
### token用来验证用户的合法性，sign用来验证请求(get、post)的合法性
### 优雅且主流的方式是，前后端都要实现两者结合的验证流程
### 另外两篇很透彻的文章：
    https://blog.csdn.net/weixin_38056904/article/details/92839767?utm_medium=distribute.pc_relevant.none-task-blog-BlogCommendFromMachineLearnPai2-3.control&depth_1-utm_source=distribute.pc_relevant.none-task-blog-BlogCommendFromMachineLearnPai2-3.control
     https://blog.csdn.net/fengshizty/article/details/48754609
### 学习路线是实现客户端&服务端token，再实现客户端&服务端sign
