1.首先保证你的电脑中已经安装了node（如果没有，请到官网下载直接安装就好 官网地址：https://nodejs.org/en/）
2.https://github.com/tanepiper/SublimeText-Nodejs，下载包到你的sublime安装路径的Packages文件夹下，解压文件并改名为Nodejs
3.修改Nodejs文件夹下的Nodejs.sublime-settings文件的
	"node_command" : "D:\\program\\node\\node.exe"
	"npm_command" : "D:\\program\\node\\npm.cmd"
我的node的安装路径为D:\program\node
4.为了防止在程序编译的时候出现乱码，我们将Nodejs文件夹下的Nodejs.sublime-build文件中的encoding更改为
	"encoding":"utf8"
5.测试是否安装成功
	打开sublime，新建一个js文件，在文件中输入console.log("It's only a test")，查看Tools菜单下的立即编译的快捷键(为了防止有些人的sublime的快捷键不同，我就不说我的快捷键是啥了，)，点击编译，如果在控制台中出现It's only a test则搭建成功。