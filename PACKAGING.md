# 模型包制作指南

本仓库的 `tongyongfanyi-model-*.zip` 不是什么私有格式——它就是把一个 **Ollama 本地模型**（manifest + blobs）按固定目录结构打成 zip，再附带两份描述文件。本文说明从零制作一个新模型包的完整流程。

## 成品 zip 的内部结构

```
tongyongfanyi-model-<suffix>.zip
├── model-pack.json                 # 包描述：引擎、模型名、文件清单
└── tongyongfanyi/
    ├── model.properties            # id=… / name=tyfy-家族:标签 / label=显示名
    └── models.zip                  # Ollama models 目录结构（STORED 不压缩）
        └── models/
            ├── manifests/registry.ollama.ai/library/tyfy-家族/<标签>
            └── blobs/sha256-…      # config + GGUF 权重
```

模组读到这个 zip 后会原样解到 `versions/<版本>/tongyongfanyi/`，等价于给 Ollama 塞了一份现成模型，所以**任何 MC 版本、甚至别的加载器都能读同一个包**（里面没有 fabric.mod.json）。

## 制作步骤

### 1. 下载 GGUF 权重

从 HuggingFace 拿量化好的 GGUF（国内可走 `hf-mirror.com` 镜像）：

```bash
curl -L -o Qwen3.5-0.8B-Q3_K_M.gguf \
  "https://hf-mirror.com/unsloth/Qwen3.5-0.8B-GGUF/resolve/main/Qwen3.5-0.8B-Q3_K_M.gguf"
```

选型建议：**参数量 ≤ 2B，量化 Q4 或 Q3**。再大加载慢、显存（内存）占用高，翻译队列会卡。

### 2. 用 Ollama 封装成命名模型

```
# Modelfile
FROM ./Qwen3.5-0.8B-Q3_K_M.gguf
```

```bash
ollama create tyfy-qwen35:0.8b-q3 -f Modelfile
```

**命名必须是 `tyfy-<家族>:<标签>`** —— 模组在 Ollama 目录里按这个名字找模型（对应 `registry.ollama.ai/library/tyfy-<家族>/<标签>`）。

不需要在 Modelfile 里写参数：上下文窗口（1536）、GPU 开关等都由模组在启动 Ollama 时统一注入。

### 3. 收集产物进工程目录

`ollama create` 之后，从 `~/.ollama/models/` 把这些文件拷进模组仓库的 `本地模型包/models/`（**保持相对路径**，模型不入 git）：

```
本地模型包/models/
├── manifests/registry.ollama.ai/library/tyfy-qwen35/0.8b-q3   # manifest json
└── blobs/sha256-…                                             # manifest 引用的所有 blob
```

### 4. 在 build.gradle 注册变体

模组仓库 `build.gradle` 头部的 `variants` map 加一行：

```groovy
qwen35q3: [suffix: 'qwen35-q3', id: 'tyfy-qwen35:0.8b-q3',
           label: 'Qwen3.5 0.8B (Q3)', tag: '0.8b-q3', repo: 'tyfy-qwen35'],
```

字段含义：`suffix` 决定成品文件名（`tongyongfanyi-model-qwen35-q3.zip`），`id` 是模组内使用的模型名，`tag`/`repo` 用来定位 manifest。

### 5. 打包

```bash
./gradlew modelPack -Pbundle=qwen35q3
# 产出 build/libs/tongyongfanyi-model-qwen35-q3.zip
```

产物内部全部 **STORED（不压缩）**——GGUF 本身不可压缩，压缩只会白白慢几分钟。

### 6. 发布

上传到本仓库 [Releases](https://github.com/bgzt/mc-tongyongfanyi-models/releases)（单文件上限 2 GiB），并在 README 的模型一览表里加一行。游戏内换包后会自动识别（解包标记按「文件大小 + 修改时间」判断，换了文件就自动重解）。

## 许可要求

新模型必须允许**再分发**，并在 README 里写清来源仓库和它自己的模型协议（例如 Qwen3.5 是 Apache-2.0，混元 HY-MT2 遵循腾讯自家协议）。

## 现有模型包对照

| 变体（-Pbundle=） | 模型名 | 来源 |
|---|---|---|
| `qwen35v08` | `tyfy-qwen35v:0.8b` | unsloth/Qwen3.5-0.8B-GGUF（Q4_K_M）+ mmproj-F16（官方多模态视觉） |
| `qwen35v2b` | `tyfy-qwen35v:2b` | unsloth/Qwen3.5-2B-GGUF（Q4_K_M）+ mmproj-F16（官方多模态视觉） |
| `qwen35q3` | `tyfy-qwen35:0.8b-q3` | unsloth/Qwen3.5-0.8B-GGUF（Q3_K_M） |
| `qwen35q4` | `tyfy-qwen35:0.8b` | unsloth/Qwen3.5-0.8B-GGUF（Q4_K_M） |
| `qwen35q8` | `tyfy-qwen35:0.8b-q8` | unsloth/Qwen3.5-0.8B-GGUF（Q8_0） |
| `qwen35b2` | `tyfy-qwen35:2b` | unsloth/Qwen3.5-2B-GGUF（Q4_K_M） |
| `hymt` | `tyfy-hymt2:1.8b` | 腾讯混元 HY-MT2 1.8B（Q4） |
