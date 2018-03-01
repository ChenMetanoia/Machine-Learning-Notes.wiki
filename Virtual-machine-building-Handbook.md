目前环境变量出现冲突，需要进行暂时删除/usr/bin 路径来确保安装顺利

## 本文目的：
由于在实现机器学习过程中时常需要调用服务器来进行网络训练，但是为了保证服务器的稳定运行，每位用户并没有权限去修改root配置，故学习如何在自己账户下搭建虚拟机来满足不同网络训练的要求.

## 实现搭建版本

* 操作系统：Ubuntu 14.04
* 其它版本还未经测试,无法保证

## 搭建虚拟机具体流程

> **安装miniconda2**

Miniconda2

`1. #查看系统构架：`
`2. uname -a`
`3. if自己的操作系统是否是x86构架64位系统, 进行以下操作`
`4. wget https://repo.continuum.io/miniconda/Miniconda2-latest-Linux-x86_64.sh`
`5. bash Miniconda2-latest-Linux-x86_64.sh`

`6. else`
`7. wget https://repo.continuum.io/miniconda/Miniconda2-latest-Linux-x86_32.sh`
`8. bash Miniconda2-latest-Linux-x86_32.sh`


**CONDA**
* conda是一个执行命令的工具，它的作用是包管理与环境管理;
* conda可以为用户创建单独的虚拟环境以帮助用户在各种不同版本的packages当中灵活切换;

**ANACONDA**
* Anaconda是一个打包的集合，里面预装好了conda、python和其它packages，主要用于Python中的数学科学计算，如：神经网络的计算。

***

## 虚拟环境配置
**配置：Ubuntu14.04**

> **安装miniconda2**

1. `wget https://repo.continuum.io/miniconda/Miniconda2-latest-Linux-x86_64.sh`
2. `bash Miniconda2-latest-Linux-x86_64.sh` 

**添加环境变量**

* 例如: `export PATH=/usr/local/webserver/php/bin:$PATH`

**验证安装**

* 在Terminal输入：`conda list`

**创建环境**

* `conda create -n env_name list of packages`, 其中`-n env_name` 为你想创建环境的名称(`-n` 指名称)
* 注意在创建环境中，需要说明具体的Python版本如：`conda create -n py3 python=3` 或 `conda create -n py2 python=2`

**保存和加载环境**

这项功能的强大之处在于当你把自己的代码共享给他人的同时，安装所需要的所有环境包，以此来保证版本的兼容性。

保存环境：`conda env export > environment.yaml` (environment为自己所取的文件名)

载入环境：`conda env create -f environment.yaml` 会创建一个新环境来下载文件当中所需的所有包

**列出环境**

`conda env list` 或者 `conda info -e` 可以显示所有虚拟环境，并且会以*号的形式告知用户在哪一个环境变量中

**删除环境**

`conda env remove -n env_name` 删除文件名为env_name的环境文件

**共享环境**

需要使用 `pip freeze` 指令，`pip freeze` 与 `pip list`的区别:

* `pip freeze`:Output installed packages in requirements format.
* `pip list`:List installed packages.

pip安装包的方式中，有如下一种安装方式：

* `pip install -r requirements.txt`

文件requirement.txt内容的格式和`pip freeze`的格式完全一样，可以将`pip freeze`的内容输出至requirements.txt。
可以根据导出的requirements.txt进行包安装。

* `pip freeze | tee requirements.txt` 输出本地包环境到requirements.txt
* `pip install -r requirements` 根据requirements.txt进行安装

## > 配置Caffe



