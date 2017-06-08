# gitignore 的使用方法

## .gitignore 文件的创建
在git仓库下创建一个.gitignore文件，但是win环境中，无法命名.开头的文件，所以需要通过git环境，按照Linux的方式来创建
1. 打开gitbash
2. 输入 **touch .gitignore**，就生成了".gitignore"文件
3. 输入 **vim .gitignore**启动编辑器

## gitignore使用
有些时候，我们必须把某些工作放到 Git 工作目录中，但又不能commit上，比如.idea/下的文件，每次提交都会有修改。

为解决这个问题，就是通过.gitignore文件让Git自动忽略这些文件。Git已经十分强大，甚至不需要我们自己编写该文件，GitHub中有各种模板，然后根据自己需求，更改一下模板就好了，对应的地址为 https://github.com/github/gitignore
