* ### 增加虚拟内存：

  **方法1：增加swap交换文件**：

  1. `dd if=/dev/zero of=/home/swap bs=1024 count=1024000`

     > if =输入文件（或设备名称）。
     > of =输出文件（或设备名称）
     > bs = bytes 同时设置读/写缓冲区的字节数（等于设置ibs和obs）。
     > count=blocks 只拷贝输入的blocks块。
     > 这样就建立一个/home/swap的分区文件，大小为1G。

  2. `mkswap /home/swap`

  3. `/sbin/swapon /home/swap`

  4. `vim /etc/fstab` （修改系统配置，使得重启后swap依然有效）

     > 打开文件后，在文件末尾（最后一行）加上：`/home/swap swap swap defaults 0 0`

* ### Unzip多文件同时解压：

  `ls *.zip | xargs -n1 unzip`

* ### Linux命令：

  1. 查看端口占用：`netstat -lnp|grep 端口号`

  2. 查看进程详细信息：ps 进程号

  3. 杀掉进程：kill -9 进程号

* ### window和Linux之间shell脚本的不同：

  在windows上写的shell脚本放在linux上运行会出现bug，原因是文件格式的问题，即windows和linux之间的不兼容。可以通过命令验证：

  1. 打开脚本：`vim filename`

  2. 接着在脚本中：`:set ff?` （可以看到dos或unix的字样. 如果的确是dos格式的,就需要转换）

  3. 然后`:set ff=unix` （把它强制为unix格式的, 然后存盘退出)

  再次运行

