### userProcess已改为curUserProcess，命名上突出了“本地”这一属性
### 在原始上硅谷老师的思维逻辑中，userProcess与userMgr是process层内两个独立的存在
### 当userProcesss的login方法成功后，才会实现userMgr实体（实质是两个字段，一个在先用户列表的map，一个当前用户的model实体）再进行之后的操作
### 现在新的设计思路，我想把userProcess抽象至userMgr内部，因为Mgr是管理者的意思，userMgr顾名思义，需要管理user的一切，应该也需要包括user相关的process
### 还有一个原因是userMgr内部的两个元素也是完全不同特性的实体，一个本地角色model和一个装远程角色的map
### 我在加上一个本地角色的process也是不过分的。
### 还有一个方法，那就是将curuserprocess单独提出来设计为一层，与model，view，dao平级的一层
### 0809-13：00休息了，在回家路上捉摸捉摸