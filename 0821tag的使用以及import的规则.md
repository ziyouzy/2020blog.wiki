### 标签的相关操作：
   列出所有tag
    $ git tag
   
    新建一个tag在当前commit
    $ git tag [tag] 

    新建一个tag在指定commit
    $ git tag [tag] [commit]
    
    删除本地tag
    $ git tag -d [tag]

    删除远程tag
    $ git push origin :refs/tags/[tagName]
    
    查看tag信息
    $ git show [tag]
    
    提交指定tag
    $ git push [remote] [tag]
    
    提交所有tag
    $ git push [remote] --tags
    
    新建一个分支，指向某个tag
    $ git checkout -b [branch] [tag]
### 如果想在进行import时进行有效的版本控制，比如引入某一个版本，前提是需要进行tag的配置
### 之前就从没进行过tag的配置，所以自然而然会出现问题
### 或许是因为，仓库没有任何tag，所以import的时候，无论是否添加@latest还是某个版本号（如v0.0.1），或者无任何后缀，都只会导入最初的版本
### 至少需要设计好一个tag，如果存在一个tag，那么就可以尝试@latest和@这一tag(版本号)是否有效了