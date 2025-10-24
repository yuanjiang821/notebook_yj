## 其他(粘贴图片更好的方法)
1. [Word中复杂表格转完美的Markdown格式的技巧](https://www.cnblogs.com/taylorshi/p/13540687.html)
2. 之前在使用Markdown Image时始终出现使用失灵的情况，所以准备弃用这个插件。替代方案：  
   - 按下 Ctrl + Shift + P 打开命令面板
   - 键入"Preferences: Open Workspace Settings"选择含有JSON的一项，打开settings.json文件
   - 在最后添加如下代码：  
     ```json
     "markdown.copyFiles.destination": {
         "**/*": ".assets_IMG/${documentBaseName}/"
     }
     ```
     (表示将复制的图片放到当前文件目录下的 .assets_IMG 文件夹下的与当前markdown文件同名的文件夹中)
     ![alt text](.assets_IMG/Linux/image.png)

## 在linux上使用gitee上传和修改文件
sudo apt update 
输入密码
cd ~
mkdir test
cd test
touch test.txt
创建gitee账号
创建Gitee仓库
![alt text](.assets_IMG/Linux/image-1.png)
在home界面ctrl+h 找到.ssh文件
打开pub文件复制内容
在Gitee设置上粘贴验证
输入git全局配置
sudo vim ./test
找不到就需要安装sudo apt install vim
输入内容
esc
:wq                                                                                                                             
git init
git add .
git commit -m "备注"
复制倒数第二行
复制倒数第一行
这样就推送到云端了
git push
git reflog  退回
git reset --hard 哈希值
sudo vim ./test
输入内容
esc
:wq
git init
git add .
git commit -m "备注"
复制倒数第二行
复制倒数第一行
这样就推送到云端了
git push


## Linux的基本使用指令
### 一、文件目录命令
1. pwd：显示当前目录路径

2. ls：查看文件和目录
    -a：显示当前目录所有的文件和目录，包括隐藏文件和目录。
    -l：使用列表的方式显示信息，等同于ll命令，能详细展示文件的权限、所有者、大小、修改时间等信息。

3. cd：切换目录
    cd 目录名：切换到指定目录。
    cd ..：切换到上一级目录。
    cd / 或 cd ~：切换到home目录。
    cd -：切换到上次访问的目录。

4. mkdir：创建目录
    mkdir用于创建目录。如果要创建多级目录，需要使用-p选项。

5. rmdir：删除空目录
rmdir只能用于删除空目录。如果目录非空，使用该命令会提示错误。

6. touch：创建空文件
    touch test.txt会在当前目录下创建一个名为test.txt的空文件。

7. rm：删除文件或目录
    -r：递归删除整个文件夹。
    -rf：强制删除不提示。

8. proxy
    代表客户端向服务器发起请求，终端联网。

9.  curl
    作用：用来发送HTTP请求。可以用于获取网页内容、上传文件等操作。
    curl -i google.com

10. dpkg
    作用：安装软件 （需要超级权限前面加sudo）
    sudo dpkg -i google-chrome-stable_current_amd64.deb 

11. tar
    作用：解压gz压缩包
    tar -zxvf ./Clash.for.Windows-0.20.39-x64-linux.tar.gz 

12.  scp
    进行文件传输 将wzh中文件递归复制到yj下
    scp -r wzh@192.168.1.133:/home/wzh/demo01 /home/yj

13.  ssh
    通过用户名和IP连接别人的电脑
    ssh wzh@192.168.1.133

    ps -e | grep ssh
    查看当前系统中与ssh相关的进程

14. source
    source ~/.bashrc
    在当前会话中重新加载并执行~/.bashrc文件中的配置内容

15. pwd 
    查看当前文件的路径

16. github复制别人的内容
    proxy联网
    git clone https://github.com/huangjingbo-shuai/notebook.git

17. 翻墙软件
    在安装包界面
    ./cfw









