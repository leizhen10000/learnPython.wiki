# gitignore 的使用方法

## .gitignore 文件的创建
在git仓库下创建一个.gitignore文件，但是win环境中，无法命名.开头的文件，所以需要通过git环境，按照Linux的方式来创建
1. 打开gitbash
2. 输入 **touch .gitignore**，就生成了".gitignore"文件
3. 输入 **vim .gitignore**启动编辑器

## gitignore使用
有些时候，我们必须把某些工作放到 Git 工作目录中，但又不能commit上，比如.idea/下的文件，每次提交都会有修改。

为解决这个问题，就是通过.gitignore文件让Git自动忽略这些文件。Git已经十分强大，甚至不需要我们自己编写该文件，GitHub中有各种模板，然后根据自己需求，更改一下模板就好了，对应的地址为 https://github.com/github/gitignore .

#### 忽略文件的原则是：
1. 忽略操作系统自动生成的文件（这个暂时没有接触到）；
2. 忽略编译生成的中间文件、可执行文件（如java产生的.class文件）；
3. 忽略带特殊信息的文件（如数据库的配置）。

#### 忽略文件的写法：
- 若test文件下所有内容：
test/
- 若test下有test1、test2且不track test3   
    test/test1  
    test/test2  
    !test/test3  

#### Git 中文件忽略形式
1. 共享式忽略  
新建 .gitignore 文件，房子啊工程目录任意位置均可。.gitignore 文件可以忽略自己，同时忽略的内容*只针对未跟踪文件有效*，对已经加入版本库的文件无效。

2. 独享式忽略  
针对具体版本库：.git/info/exclude 针对本地全局 git config --global core.exclude ~/.gitignore


#### 忽略的语法规则(类似于正则)
(#) 表示注释

(*) 表示任意多个字符

(?) 表示一个字符

([abc]) 代表可选字符范围


## **Git忽略规则不生效怎么办**
如果在项目开发的过程中，突然想忽略某个文件，但修改.gitignore后发现并没有成功

原因在于：这些文件已经被纳入了版本管理中，所以修改.gitignore后是无效的

解决方法：把本地的缓存删除（改为track状态），然后再commit
```
git rm -r --cached .
git add .
git commit -m 'update .gitignore'
```

# git 设置别名
git 中有很多命令使用频率较高，而且经常会输错，这个时候启用别名 Alias就可以起到很好的效果  
以 git status 为例  
```git config --global alias.st status```  
然后就可以查看效果了   
> git st  
> On branch dev  
> nothing to commit, working tree clean  

同时checkout，commit，等命令都可以通过简写来完成  
```git config --global alias.ch checkout  
git config --global alias.co commit
```

# 配置文件
配置 Git 的时候，加上 --global配置的是全局参数，对当前计算机所有的Git仓库都适用。  
如果不加就只针对当前的仓库起作用，每个仓库Git配置文件都放在./git/config文件中。  
如果配置不想在用了，就通过
```
git config --unset alias.co
```