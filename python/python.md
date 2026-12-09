# 1、下载 miniconda 安装包
```

从官网 https://docs.conda.io/projects/conda/en/latest/index.html 下载比较慢

可以从国内相关镜像网站下载（如：中科大镜像网站） https://mirrors.ustc.edu.cn/anaconda/miniconda/


下载对应平台的最新安装包（如windows 64位的安装包） : Miniconda3-py314_26.9.4-1-Windows-x86_64.exe


```


# 2、安装 miniconda
```

All Users ->设置好安装的路径 -> 设置好高级选项（主要设置环境变量）

默认勾选1 create shortcuts

最新版本已经没有设置高级选项了，安装完成后需要自己手工将 D:\Local\miniconda3， D:\Local\miniconda3\Scripts 设置到PATH环境变量中
```

# 3、创建一个虚拟环境
```

Windows:
set CONDA_FORCE_32BIT=1

Linux：
CONDA_FORCE_32BIT=1

conda create -n py3_14env-x86 python=3.14


```


# 4、激活指定版本的python虚拟环境
```
Windows:

conda activate py3_8_10env-x86
conda deactivate

Linux:
source activate py362env
source deactivate

```

```
msys2上只用windows的conda前需要执行 /D/Local/conda3mini/Scripts/conda init bash 该步骤
```

# 5、修改镜像
```
修改安装目录下的 .condarc 文件

channels:
  - nodefaults
custom_channels:
  conda-forge: https://mirrors.ustc.edu.cn/anaconda/cloud
  bioconda: https://mirrors.ustc.edu.cn/anaconda/cloud
show_channel_urls: true

```

