### 文件查看
* cat  由第一行开始显示文件内容
* tac  从最后一行开始显示，可以看出 tac 是 cat 的倒著写！
* nl   显示的时候，顺道输出行号！
* more 一页一页的显示文件内容
* less 与 more 类似，但是比 more 更好的是，他可以往前翻页！
* head 只看头几行
* tail 只看尾巴几行
* od   以二进位的方式读取文件内容！

### 文件时间
* modification time (mtime)：
当该文件的『内容数据』变更时，就会升级这个时间（默认）！内容数据指的是文件的内容，而不是文件的属性或权限喔！

* status time (ctime)：
当该文件的『状态 (status)』改变时，就会升级这个时间，举例来说，像是权限与属性被更改了，都会升级这个时间啊。 

* access time (atime)：
当『该文件的内容被取用』时，就会升级这个读取时间 (access)。举例来说，我们使用 cat 去读取 /etc/man.config ， 就会升级该文件的 atime 了。

`ls -l --time=ctime [文件名]`   
用touch命令可以修改mtime和atime

### 文件权限
* umask 查看文件创建时的默认权限（-S 显示详细可用权限），显示的数字表示被拿掉的权限。   
umask 002 修改默认创建文件时候的权限，此时只拿掉others的w权限（关机重启自动还原）

* chattr 配置文件隐藏属性
* lsattr 显示文件隐藏属性

### 文件查找
* which 查找命令
* type
* whereis/locate 根据数据查找（updatedb更新数据库）
* find 在硬盘上查找

### 文件系统
* 索引式文件系统：superblock记录此 filesystem 的整体信息，包括inode/block的总量、使用量、剩余量， 以及文件系统的格式与相关信息等。inode记录文件的属性，一个文件占用一个inode，同时记录此文件的数据所在的 block 号码，block实际记录文件的内容，若文件太大时，会占用多个 block。
* 闪存系统（FAT）：采用聊表方式将多个block连接。

### 磁盘分区 fdisk
用df来查看，用fdisk进入fdisk环境，m列出所有命令。