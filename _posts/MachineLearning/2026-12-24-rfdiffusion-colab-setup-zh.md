---

layout: post
title: "在 Colab 上跑通 RFdiffusion：用 micromamba 绕开 Python 3.13 这堵墙"
category: Architecture
tags: [MachineLearning, RFdiffusion, Colab]
keywords: RFdiffusion Colab micromamba DGL Python 3.10 SE3Transformer CUDA
description: Colab 默认运行时已经升到 Python 3.13，DGL 没有对应的预编译 wheel，RFdiffusion 在 AvgPooling 这一行直接崩。解决办法是用 micromamba 装一个隔离的 Python 3.10 环境当“边车解释器”，完全不动 Notebook 内核。
lang: zh-CN
translation_url: /2026/12/24/rfdiffusion-colab-setup.html
translation_lang: en

---

> English version: [Running RFdiffusion on Colab in 2026: A micromamba Sidecar for the Python 3.13 Wall](/2026/12/24/rfdiffusion-colab-setup.html)

如果你关心的是模型本身而不是环境配置，可以看姊妹篇 [RFdiffusion：把扩散模型搬到蛋白质结构上](/2026/10/05/rfdiffusion.html)，那篇讲 SE(3) 流形上的扩散过程、自条件化和 round-trip 评测。本文只解决一个问题，也是大多数人在采样出第一根主链之前就卡住的那个问题：**怎么让 RFdiffusion 在免费的 Colab GPU 运行时上先把 import 跑通。**

---

## 1. 瓶颈：Colab 的 Python 3.13 和老旧的生物 ML 技术栈

克隆仓库、`pip install` 依赖、运行第一个推理单元格，然后报错：

```
ImportError: cannot import name 'AvgPooling' from 'dgl.nn.pytorch'
```

再往下一层，`dgl` 本身在加载动态库时就挂了：

```
OSError: libgraphbolt_pytorch_2.4.0.so: cannot open shared object file
```

这两条报错都跟你的代码无关。Colab 的默认运行时现在是 **Python 3.13**，而 RFdiffusion 的 SE3Transformer 栈依赖的 DGL 没有为 3.13 发布预编译的 CUDA wheel。`pip` 确实能解析出*某个*包，一般是源码包，或者是针对另一个 PyTorch 版本编译的 wheel，结果就是装了个半成品：要么子模块缺失，要么编译扩展链接的 PyTorch 版本你根本没装。

最直觉的做法——把 Colab 的系统 Python 降级——是错的。Jupyter 内核、widget 通信桥、`google.colab` 这一套导入、py3Dmol 的渲染链路，全都挂在那个解释器上。换掉它，大概率换来一个连 `print` 都跑不了的 Notebook，更别说可视化结构。

所以目标不是把 Colab 的 Python 改旧，而是：**Colab 的 Python 原样不动，把 RFdiffusion 装到别处去。**

---

## 2. 架构：隔离的 micromamba 环境 + 拆分执行

可行的方案是一个**边车解释器（sidecar interpreter）**：

- Colab 内核保持 Python 3.13，负责 Notebook 这一层：文件 I/O、下载、py3Dmol 渲染、画图、widget。
- 另起一个隔离的 **Python 3.10** 环境，放在 `/content/rfd_env`，里面装 PyTorch、DGL、SE3Transformer 和 RFdiffusion，只以子进程方式调用，**不 import 进内核**。

在 Colab 这个场景下，用 **micromamba** 搭这个环境明显比其他办法合适：

| 方案 | 问题 |
| --- | --- |
| `condacolab` | 要重启内核并改写系统 Python，Notebook 状态全丢，还可能破坏 Colab 自带的集成。 |
| 完整 Miniconda | 几百 MB，求解依赖要好几分钟，而免费运行时随时可能被回收。 |
| `micromamba` 二进制 | 单个静态链接的可执行文件，自己不依赖 Python，除了你指定的 prefix 之外什么都不碰。 |

micromamba 还能解决 `pip` 解决不了的那部分：`numpy<2` 和 `networkx` 从 `conda-forge` 锁版本，比让 pip 在一个面向 3.13 的索引里硬解可靠得多。

这里有个代价必须说清楚：两个解释器不共享进程，所以**你没法在 Notebook 单元格里 `import rfdiffusion`**。所有对模型的调用都要走 shell，执行 `/content/rfd_env/bin/python`，结果以文件形式写到磁盘再读回来。实际用下来这基本不算约束，RFdiffusion 本身的接口就是一个 Hydra 驱动、输出 PDB 的脚本，但它确实决定了 Notebook 其余部分怎么写。

---

## 3. 单元格 1：安装 micromamba，创建 `/content/rfd_env`

```bash
%%bash
set -e

# 1. 安装 micromamba 二进制
curl -Ls https://micro.mamba.pm/api/micromamba/linux-64/latest \
  | tar -xvj -C /usr/local bin/micromamba --strip-components=1

# 2. 创建隔离的 Python 3.10 环境
micromamba create -y -p /content/rfd_env -c conda-forge \
  python=3.10 "numpy<2" networkx scipy pandas pip

# 3. 安装 PyTorch 2.4（CUDA 12.1）和配套的 DGL wheel
/content/rfd_env/bin/pip install -q torch==2.4.0 torchvision==0.19.0 torchaudio==2.4.0 \
  --index-url https://download.pytorch.org/whl/cu121

/content/rfd_env/bin/pip install -q --no-dependencies dgl \
  -f https://data.dgl.ai/wheels/torch-2.4/cu121/repo.html
```

这里有三个细节是关键：

- **`--strip-components=1`** 把二进制直接放到 `/usr/local/bin/micromamba`，这个目录本来就在 `PATH` 里，不用折腾 shell 初始化，也不用 `micromamba shell hook`。
- **`-p /content/rfd_env`** 建的是 *prefix* 环境，不是命名环境。不往共享的 envs 目录里写东西，哪一步出了问题，整个环境就是一个文件夹，删掉重来即可。
- **DGL 安装时的 `--no-dependencies`** 是故意加的。不加的话，DGL 的元数据会把它自己的 `torch` 和 `numpy` 一起拉进来，把你前两行刚锁好的版本悄悄覆盖掉。加上它等于声明环境已经满足这些依赖，而上面两行正好保证了这一点。

---

## 4. 单元格 2：克隆 RFdiffusion，安装 SE3Transformer

```bash
%%bash
set -e

if [ ! -d "/content/RFdiffusion" ]; then
  git clone https://github.com/RosettaCommons/RFdiffusion.git /content/RFdiffusion
fi

/content/rfd_env/bin/pip install -q hydra-core omegaconf pyrsistent icecream e3nn==0.5.5 opt_einsum_fx
/content/rfd_env/bin/pip install -q git+https://github.com/NVIDIA/dllogger#egg=dllogger

cd /content/RFdiffusion/env/SE3Transformer
/content/rfd_env/bin/pip install -q --no-cache-dir -r requirements.txt
/content/rfd_env/bin/pip install -q --no-deps .

cd /content/RFdiffusion
/content/rfd_env/bin/pip install -q --no-deps -e .
```

注意每一条 `pip` 都写成了 `/content/rfd_env/bin/pip`，没有一条裸 `pip`。这一段里只要漏掉一条，它就会静默地装进 Python 3.13，然后你要花二十分钟去查为什么边车环境里还是找不到 `hydra`。

最后两条命令上的 `--no-deps` 和前面的 `--no-dependencies` 是一个道理：RFdiffusion 和 SE3Transformer 声明的依赖都很宽松，不加的话 `torch` 和 `numpy` 又会被解析回最新版。

`-e .` 主要是图方便，不是必需的，它让 Hydra 能直接找到仓库的 config 目录，省得手动设 `PYTHONPATH`。

权重不在仓库里，而且不小，要单独下：

```bash
%%bash
mkdir -p /content/RFdiffusion/models
cd /content/RFdiffusion/models
wget -q http://files.ipd.uw.edu/pub/RFdiffusion/6f5902ac237024bdd0c176cb93063dc4/Base_ckpt.pt
```

---

## 5. 单元格 3：把执行方式接到后面的单元格

```python
import os

RFD_PYTHON = "/content/rfd_env/bin/python"
os.environ["DGLBACKEND"] = "pytorch"

# 快速导入自检
!{RFD_PYTHON} -c "import torch, dgl, rfdiffusion; from dgl.nn.pytorch import AvgPooling; print('CUDA:', torch.cuda.is_available(), '| DGL:', dgl.__version__)"
```

验证就这一行。它把在 3.13 上失败的那条导入链加上 CUDA 握手一次跑完，大概两秒。只要打印出 `CUDA: True` 和 DGL 版本号，最难的部分就过去了。

`DGLBACKEND=pytorch` 设在父进程里，后面每次 `!{RFD_PYTHON} ...` 调用都会继承。不设的话，DGL 偶尔会去找 TensorFlow 或 MXNet，抛一条让人摸不着头脑的后端告警。

---

## 6. 真正会坑你的几个点

切到 Python 3.10 之后，标题里那个报错消失了，紧接着会冒出四个小的。

**`libgraphbolt_pytorch_2.4.0.so: cannot open shared object file`。** DGL 的编译扩展是针对某个具体的 PyTorch 小版本编译的，文件名里已经写明白了：`2.4.0`。如果你的 `torch` 是 2.5 或 2.6，这个 `.so` 在你的环境里压根不存在。必须锁 `torch==2.4.0`，并从 `torch-2.4` 的 wheel 索引装 DGL，两边要精确对上，差一个小版本都不行。

**`data.dgl.ai` 的 SSL 报错。** Colab 的虚拟机有时会拒绝这个站点的证书链。给 DGL 的安装命令加 `--trusted-host data.dgl.ai`。这相当于对一个主机关掉了传输层校验，装完最好确认一下拿到的 wheel 是不是你要的，别当成万能开关用。

**CUDA tag 要和运行时对上。** `cu121` 是个比较稳的默认值，但如果运行时报的是 CUDA 12.4，PyTorch 的 index URL 和 DGL 的 wheel 索引都要换成 `cu124`。装之前用 `nvidia-smi` 确认，别装完再查。

**隐蔽的依赖坑。** NumPy 2 的 ABI 变更会把这个栈里好几个组件搞坏；`networkx` 则是个没声明的传递依赖，只有运行到某个图工具函数深处才会炸。单元格 1 里显式锁这两个就是为了这个，提前锁版本的成本远低于事后排查。

---

## 7. 10 步 smoke test

跑真正的设计任务之前，先用一个最小的无条件单体把 GPU 推理链路端到端走一遍：

```python
!cd /content/RFdiffusion && {RFD_PYTHON} scripts/run_inference.py \
    inference.output_prefix=/content/outputs/smoke \
    inference.model_directory_path=/content/RFdiffusion/models \
    'contigmap.contigs=[50-50]' \
    inference.num_designs=1 \
    diffuser.T=10
```

`diffuser.T=10` 是这个测试的重点。十步扩散不可能产出可设计（designable）的主链，输出看上去就是一团松散的面条，但它一分钟之内能跑完，足以说明 checkpoint 能加载、SE3Transformer 的前向能跑到 GPU 上、PDB 能正常写出来。这一步过了，再把 `T` 调到 50。

然后在 Notebook 内核里渲染，这正是拆分运行时换来的好处：

```python
import py3Dmol

view = py3Dmol.view(width=600, height=450)
view.addModel(open('/content/outputs/smoke_0.pdb').read(), 'pdb')
view.setStyle({'cartoon': {'color': 'spectrum'}})
view.zoomTo()
view.show()
```

py3Dmol 留在 Python 3.13 上，Colab 的 widget 桥在那里才正常工作，它读的只是边车环境写出来的一个文件。两个解释器互相不用知道对方的存在。

---

## 8. 一个可以复用到 RFdiffusion 之外的套路

这套配置里没有任何东西是蛋白质设计专属的。问题的形态——一个锁死在旧版 PyTorch 上、带编译 CUDA 扩展、又没有当前 Python 版本 wheel 的研究型仓库——是结构生物学和大半个学术 ML 圈的常态。ProteinMPNN、各种 AlphaFold 分支、ESMFold 封装，以及绝大多数 SE(3) 等变代码库，发布一两年之后都会落到同样的境地。

边车这套做法可以直接套用：

1. 把 micromamba 二进制丢进 `/usr/local/bin`。
2. 在一个固定路径下建 prefix 环境，Python 版本用仓库当年写代码时的那个。
3. 锁定编译扩展所针对的那个确切 `torch` 版本，扩展本身从配套的 wheel 索引装。
4. 版本锁好之后一律用 `--no-deps` 安装，不给任何东西覆盖它的机会。
5. 以子进程方式调用这个环境的解释器，可视化和文件处理留在 Notebook 内核。

代价是放弃了进程内 import。换来的是一个三分钟就能建好、只要 `/content` 还在就能扛过运行时重启、而且完全不用等上游什么时候支持 Python 3.13 的可复现环境。
