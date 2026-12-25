---

layout: post
title: "Running RFdiffusion on Colab in 2026: A micromamba Sidecar for the Python 3.13 Wall"
category: Architecture
tags: [MachineLearning, RFdiffusion, Colab]
keywords: RFdiffusion Colab micromamba DGL Python 3.10 SE3Transformer CUDA
description: Colab's default runtime moved to Python 3.13 and DGL has no wheels for it, so RFdiffusion dies on an AvgPooling import. The fix is an isolated Python 3.10 micromamba environment used as a sidecar interpreter, with the notebook kernel left untouched.
lang: en
translation_url: /2026/12/24/rfdiffusion-colab-setup-zh.html
translation_lang: zh-CN

---

> 中文版 / Chinese version: [在 Colab 上跑通 RFdiffusion：用 micromamba 绕开 Python 3.13 这堵墙](/2026/12/24/rfdiffusion-colab-setup-zh.html)

If you want the model itself rather than the plumbing, the companion post [RFdiffusion: Diffusion Models on Protein Structure](/2026/10/05/rfdiffusion_en.html) covers the SE(3) diffusion process, self-conditioning and the round-trip evaluation metric. This post is purely about the thing that stops most people before they ever sample a backbone: **getting RFdiffusion to import at all on a free Colab GPU runtime.**

---

## 1. The bottleneck: Colab's Python 3.13 vs. legacy bio-ML stacks

You clone the repo, `pip install` the requirements, run the first inference cell, and get this:

```
ImportError: cannot import name 'AvgPooling' from 'dgl.nn.pytorch'
```

or, one layer down, the import of `dgl` itself fails while loading a shared object:

```
OSError: libgraphbolt_pytorch_2.4.0.so: cannot open shared object file
```

Neither message is really about your code. Colab's default runtime is now **Python 3.13**, and DGL — which RFdiffusion's SE3Transformer stack depends on — does not publish prebuilt CUDA wheels for it. `pip` happily resolves *something*, usually an sdist or a wheel built against a different PyTorch, and you end up with a half-installed package whose submodules are missing or whose compiled extensions are linked against a PyTorch version you do not have.

The instinctive fix — downgrading Colab's system Python — is the wrong move. The Jupyter kernel, the widget bridge, `google.colab` imports, and the py3Dmol rendering path all live on that interpreter. Replacing it tends to leave you with a notebook that cannot even print, let alone visualise a structure.

So the goal is not "make Colab's Python older". It is: **leave Colab's Python exactly where it is, and put RFdiffusion somewhere else.**

---

## 2. The architecture: isolated micromamba + split execution

The pattern that works is a **sidecar interpreter**:

- Colab's kernel stays on Python 3.13 and handles the notebook: file I/O, downloads, py3Dmol rendering, plotting, widgets.
- A separate, isolated **Python 3.10** environment at `/content/rfd_env` holds PyTorch, DGL, SE3Transformer and RFdiffusion, and is invoked as a subprocess — never imported into the kernel.

For building that environment, **micromamba** beats the alternatives on Colab specifically:

| Approach | Problem |
| --- | --- |
| `condacolab` | Restarts the kernel and rewrites the system Python; loses notebook state and can break Colab integrations. |
| Full Miniconda install | Hundreds of MB and several minutes of solver time on a free runtime that may be reclaimed. |
| `micromamba` binary | A single statically-linked executable, no Python dependency of its own, nothing touched outside the prefix you name. |

micromamba is also the right tool for the parts `pip` cannot fix. `numpy<2` and `networkx` are much more reliably pinned from `conda-forge` than resolved by pip against a 3.13-era index.

The trade-off is explicit and worth stating: because the two interpreters never share a process, **you cannot `import rfdiffusion` in a notebook cell.** Every call into the model goes through `/content/rfd_env/bin/python` as a shell invocation, and results come back as files on disk. In practice this is barely a constraint — RFdiffusion's own interface is a Hydra-driven script that writes PDBs — but it does shape how you write the rest of the notebook.

---

## 3. Cell 1: install micromamba and create `/content/rfd_env`

```bash
%%bash
set -e

# 1. Install the micromamba binary
curl -Ls https://micro.mamba.pm/api/micromamba/linux-64/latest \
  | tar -xvj -C /usr/local bin/micromamba --strip-components=1

# 2. Create the isolated Python 3.10 environment
micromamba create -y -p /content/rfd_env -c conda-forge \
  python=3.10 "numpy<2" networkx scipy pandas pip

# 3. Install PyTorch 2.4 (CUDA 12.1) and the matching DGL wheel
/content/rfd_env/bin/pip install -q torch==2.4.0 torchvision==0.19.0 torchaudio==2.4.0 \
  --index-url https://download.pytorch.org/whl/cu121

/content/rfd_env/bin/pip install -q --no-dependencies dgl \
  -f https://data.dgl.ai/wheels/torch-2.4/cu121/repo.html
```

Three details in here are load-bearing:

- **`--strip-components=1`** puts the binary at `/usr/local/bin/micromamba`, which is already on `PATH`, so there is no shell-init dance and no `micromamba shell hook` needed.
- **`-p /content/rfd_env`** creates a *prefix* environment rather than a named one. Nothing is written to a shared envs directory, and the whole thing is one deletable folder if a step goes wrong.
- **`--no-dependencies` on the DGL install** is deliberate. Left to itself, DGL's metadata will pull in its own `torch` and `numpy` and quietly undo the pins you just set up. You are asserting that the environment already satisfies them — which it does, by construction, two lines earlier.

---

## 4. Cell 2: clone RFdiffusion and install SE3Transformer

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

Note that every `pip` here is `/content/rfd_env/bin/pip`, never the bare `pip`. A single bare `pip install` in this block silently installs into Python 3.13 and you will spend twenty minutes wondering why the sidecar still cannot find `hydra`.

`--no-deps` on the last two installs serves the same purpose as `--no-dependencies` above: RFdiffusion and SE3Transformer both declare loose requirements that would otherwise resolve `torch` and `numpy` back to whatever is newest.

The `-e .` is a convenience rather than a necessity — it makes the repo's config directory resolvable by Hydra without setting `PYTHONPATH` by hand.

The weights are not in the repo and are not small; fetch them separately:

```bash
%%bash
mkdir -p /content/RFdiffusion/models
cd /content/RFdiffusion/models
wget -q http://files.ipd.uw.edu/pub/RFdiffusion/6f5902ac237024bdd0c176cb93063dc4/Base_ckpt.pt
```

---

## 5. Cell 3: wire execution into the rest of the notebook

```python
import os

RFD_PYTHON = "/content/rfd_env/bin/python"
os.environ["DGLBACKEND"] = "pytorch"

# Quick import sanity check
!{RFD_PYTHON} -c "import torch, dgl, rfdiffusion; from dgl.nn.pytorch import AvgPooling; print('CUDA:', torch.cuda.is_available(), '| DGL:', dgl.__version__)"
```

That one-liner is the whole test. It exercises exactly the import chain that fails on 3.13, plus the CUDA handshake, in about two seconds. If it prints `CUDA: True` and a DGL version, the hard part is done.

`DGLBACKEND=pytorch` is set in the parent process so it is inherited by every subsequent `!{RFD_PYTHON} ...` call. Without it DGL will occasionally go looking for TensorFlow or MXNet and emit a confusing backend warning.

---

## 6. The gotchas that actually bite you

Switching to Python 3.10 removes the headline error and immediately surfaces four smaller ones.

**`libgraphbolt_pytorch_2.4.0.so: cannot open shared object file.`** DGL ships compiled extensions built against one specific PyTorch minor version. The filename is literally telling you which: `2.4.0`. If your `torch` is 2.5 or 2.6, that `.so` does not exist in your environment. Pin `torch==2.4.0` and pull DGL from the `torch-2.4` wheel index — they must agree exactly, not approximately.

**SSL errors from `data.dgl.ai`.** Colab VMs sometimes reject that host's certificate chain. Add `--trusted-host data.dgl.ai` to the DGL install. That downgrades transport verification for one host, so confirm the wheel is the one you expected rather than treating it as a free pass.

**The CUDA tag has to match the runtime.** `cu121` is a safe default, but if your runtime reports CUDA 12.4, switch both the PyTorch index URL and the DGL wheel index to `cu124`. Check with `nvidia-smi` before you install, not after.

**Silent dependency traps.** NumPy 2 breaks several things in this stack through the ABI change, and `networkx` is an undeclared transitive requirement that fails only at runtime, deep inside a graph utility. Both are pinned explicitly in Cell 1 for precisely that reason — pinning them early is much cheaper than diagnosing them later.

---

## 7. The 10-step smoke test

Before any real design run, confirm the GPU inference path end to end with a tiny unconditional monomer:

```python
!cd /content/RFdiffusion && {RFD_PYTHON} scripts/run_inference.py \
    inference.output_prefix=/content/outputs/smoke \
    inference.model_directory_path=/content/RFdiffusion/models \
    'contigmap.contigs=[50-50]' \
    inference.num_designs=1 \
    diffuser.T=10
```

`diffuser.T=10` is the point of the exercise. Ten diffusion steps will not produce a designable backbone — the output will look like loosely organised spaghetti — but it runs in well under a minute and proves that the checkpoint loads, the SE3Transformer forward pass reaches the GPU, and a PDB gets written. Raise `T` to 50 only once this passes.

Then render it from the notebook kernel, which is exactly what the split-runtime arrangement buys you:

```python
import py3Dmol

view = py3Dmol.view(width=600, height=450)
view.addModel(open('/content/outputs/smoke_0.pdb').read(), 'pdb')
view.setStyle({'cartoon': {'color': 'spectrum'}})
view.zoomTo()
view.show()
```

py3Dmol stays on Python 3.13 where Colab's widget bridge works, reading a file the sidecar wrote. Neither interpreter needs to know the other exists.

---

## 8. A reusable pattern beyond RFdiffusion

Nothing in this setup is specific to protein design. The shape of the problem — a research repository pinned to an older PyTorch, with compiled CUDA extensions and no wheels for the current Python — is the normal condition of structural biology and much of academic ML. ProteinMPNN, AlphaFold forks, ESMFold wrappers and most SE(3)-equivariant codebases all land in the same place within a year or two of release.

The sidecar pattern generalises directly:

1. Drop the micromamba binary into `/usr/local/bin`.
2. Build a prefix environment at a known path with the Python version the repo was written for.
3. Pin the exact `torch` the compiled extensions were built against, and source those extensions from the matching wheel index.
4. Install everything with `--no-deps` once the pins are set, so nothing can undo them.
5. Call the environment's interpreter as a subprocess; keep visualisation and file handling on the notebook kernel.

The cost is that you give up in-process imports. What you get back is a reproducible environment that takes about three minutes to build, survives a runtime restart as long as `/content` does, and does not depend on upstream ever catching up to Python 3.13.
