# 1、下载 miniconda 安装包
```

从官网 https://docs.conda.io/projects/conda/en/latest/index.html 下载比较慢

可以从国内相关镜像网站下载（如：中科大镜像网站） https://mirrors.ustc.edu.cn/anaconda/miniconda/


下载对应平台的最新安装包（如windows 64位的安装包） : Miniconda3-py314_26.9.4-1-Windows-x86_64.exe


```


# 2、安装 miniconda
```

All Users ->设置好安装的路径 -> 设置高级选项（主要设置环境变量, 最新版本已经没有了）

默认勾选1 create shortcuts

安装完成后需要自己手工将 D:\Local\miniconda3\condabin， D:\Local\miniconda3\Scripts 设置到PATH环境变量中
```


# 3、修改镜像
```
修改安装目录下的 .condarc 文件

channels:
  - conda-forge
  - nodefaults
custom_channels:
  conda-forge: https://mirrors.ustc.edu.cn/anaconda/cloud
  bioconda: https://mirrors.ustc.edu.cn/anaconda/cloud
show_channel_urls: true

```



# 3、创建一个虚拟环境
```

conda create -n py3_8_10env-x86 python=3.8.10 --platform win-32

--platform win-32 ：指定创建32位python

```


# 4、激活指定版本的python虚拟环境
```
Windows:

cond
conda deactivate

Linux:
source activate py362env
source deactivate

```

# 5、删除一个虚拟环境
```

conda remove -n py3_8_10env-x86 --all


```

# 6、其他命令
```
安装中断后的清理命令：

conda clean -i

```



```
msys2上只用windows的conda前需要执行 /D/Local/conda3mini/Scripts/conda init bash 该步骤
```



