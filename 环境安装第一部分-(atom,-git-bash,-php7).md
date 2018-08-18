1. 安装atom 
从 https://atom.io/
下载并安装相关文件，全部点是。
atom 是一个开源的文本编辑软件，可以用来写程序。

2. 安装git for windows 
从 https://git-scm.com/download/win
下载并安装相关文件
git for windows，又叫Git Bash，是一个在windows环境里模拟出bash环境的命令行操作界面，也是必不可少的。

3. 安装 php 
PHP是laravel使用的脚本语言，laravel5.5需要php7以上的版本，因此我们需要安装它。
* 从 https://windows.php.net/downloads/releases/
 下载最新nts的php文件（比如 https://windows.php.net/downloads/releases/php-7.2.9-nts-Win32-VC15-x64.zip ，这个路径会因为PHP版本更新而更改。请注意，我们需要选择含有“nts”字样的安装文件，nts代表了non-thread-safe，意思是说，我们是使用php的人，而不是php的开发者，我们使用别人的稳定版本。如果是64位系统，选择名字中含有“x64”的文件。如果是32位系统，您要跟上本教程可能会有些吃力。）
* 解压放置到C盘下
* 修改phpini文件
用atom打开文件夹PHP7，找到php.ini-production文件，复制并改名为php.ini
然后搜索寻找文件中含有
extension_dir = "ext"
的内容，去掉这一行开头的分号，将它从注释状态改成非注释状态。
* 修改系统路径(这一步很搞，但是会弄了以后就ok了)
* 重启git for win
* 在git bash里运行$php -v，给出的结果应该就是7了。




参考资料：
http://kizu514.com/blog/install-php7-and-composer-on-windows-10/