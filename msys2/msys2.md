1、下载msys2的安装包
```
从官网 https://www.msys2.org/ 下载比较慢
可以从国内相关镜像网站下载（如：阿里云） https://mirrors.aliyun.com/msys2/distrib/
下载对应平台的最新安装包（如windows 64位的安装包） : msys2-x86_64-latest.exe
```

2、安装msys2
```
一路回车法
```

3、更新msys2到最新
```
pacman -Syu

可能中断要执行2次
```

4、pacman相关用法
```
a、安装某个新包   pacman -S 包名
```


5、bash环境相关
```
vim ~/.bash_profile
. ~/.myenv
```