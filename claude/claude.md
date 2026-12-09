# 1、下载 node.js 18+ 
```
https://nodejs.org/zh-cn/download
可以直接下载个绿色版，将路径配置到环境变量 path 中
```

# 2、安装 claude
```
指定镜像加速安装

npm install -g @anthropic-ai/claude-code --registry=https://registry.npmmirror.com

```

# 3、将 deepseek 接入到claude
```

将 .claude2deepseek 拷贝到msys2的主目录下

在  .bash_profile 引用
. ~/.claude2deepseek

```

# 4、pacman 相关用法
```
a、安装某个新包   pacman -S 包名


b、查找某个包   pacman -Ss 包名
```


# 5、bash 环境相关
```
vim ~/.bash_profile
. ~/.myenv
```