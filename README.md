# 通用翻译 Together —— 模型包

这里是 Minecraft 客户端翻译模组 [通用翻译 Together](https://github.com/bgzt/mc-tongyongfanyi-mod) 的 **Ollama 格式模型包**仓库。模型包**跨 MC 版本通用**（26.2 / 26.3 都用同一份），游戏版本只影响代码包的选择。

## 下载与安装

1. 从 [Releases](https://github.com/bgzt/mc-tongyongfanyi-models/releases) 下载**一个**模型包 zip；
2. 如果用本机 Ollama 离线翻译，还要去 [主仓库 Releases](https://github.com/bgzt/mc-tongyongfanyi-mod/releases) 下载运行时包 `tongyongfanyi-runtime-windows-x64.zip`（本机已装 Ollama 则不需要）；
3. 把下载的 zip **直接丢进 `mods/`**（不要解压），和代码包放一起；
4. 首次进游戏自动解包，设置页「模型选择」里点选即可。

用在线 API 后端（设置页填 OpenAI 兼容地址 + 密钥）的话，运行时包和模型包都不需要。

## 模型一览

### 视觉版（翻译 + 识图合一，推荐）

选它做翻译主模型即可同时获得识图能力：读游戏内文字（真 OCR，零成本）与视觉模型截图识别**两路融合**，共同确定画面里当前的任务 / NPC / BOSS 等内容。视觉塔随模型常驻，只在识图时参与计算。

| 文件 | 模型 | 体积 | 特点 |
|---|---|---|---|
| `tongyongfanyi-model-qwen35-vision-0.8b.zip` | Qwen3.5 0.8B Q4_K_M 视觉版（官方多模态） | ~703 MB | 最小巧，翻译 + 识图兼顾，显存占用低 |
| `tongyongfanyi-model-qwen35-vision-2b.zip` | Qwen3.5 2B Q4_K_M 视觉版（官方多模态） | ~1.81 GB | 翻译质量更好，视觉塔更大（识图更准） |

模组内模型名：`tyfy-qwen35v:0.8b` / `tyfy-qwen35v:2b`。两者都是 Q4_K_M 量化 + projector 视觉塔，使用官方 Qwen3.5 原生多模态权重（GGUF 来自 unsloth，2026-12-20 重做），Apache-2.0。

### 纯文本版（翻译专用）

| 文件 | 模型 | 体积 | 特点 |
|---|---|---|---|
| `tongyongfanyi-model-qwen35-q4.zip` | Qwen3.5 0.8B Q4 | ~517 MB | 速度快，显存占用最小 |
| `tongyongfanyi-model-qwen35-q3.zip` | Qwen3.5 0.8B Q3_K_M | ~448 MB | 最省显存，质量略降 |
| `tongyongfanyi-model-qwen35-2b-q4.zip` | Qwen3.5 2B Q4 | ~1.2 GB | 翻译质量更好 |
| `tongyongfanyi-model-hymt2-q4.zip` | 混元 HY-MT2 1.8B Q4 | ~1.4 GB | 腾讯混元翻译专用模型，英译中效果好 |

模组内模型名：`tyfy-qwen35:0.8b` / `:0.8b-q3` / `:2b` / `tyfy-hymt2:1.8b`。

### 识图说明

- **选中视觉版**：翻译与识图都用它，识图时自动读游戏内文字 + 视觉识别两路融合；
- **选中纯文本版**：本身不能截图识图；设置页的「OCR 选项」打开后可识图——但只读游戏内存里的文字（任务 / BOSS / NPC 名等），零模型、零显存、零下载，不识别图标字或告示牌。
- 上下文窗口统一 1536（手机 512）；本地模型闲置 10 分钟自动释放显存。
- 只在游戏内设置页选模型，不要手动改 Ollama 目录。

## 想自己做一个模型包？

完整流程见 [PACKAGING.md](PACKAGING.md)：从下载 GGUF、用 Ollama 封装成 `tyfy-*` 命名模型、放进模组工程目录，到 `./gradlew modelPack` 打出 zip 并发布，一步步都有。

## 更新记录

- **2026-12-20**：两个视觉包（0.8B / 2B）全部重做为官方 Qwen3.5 原生多模态（主模型 Q4_K_M + 视觉塔 mmproj-F16，GGUF 来自 [unsloth](https://huggingface.co/unsloth/Qwen3.5-0.8B-GGUF)）。
  旧包底层是社区 jev-vision 视觉决策微调模型（自带「只输出选项字母」的 system 提示与 `num_predict=8`），做翻译会出现乱码、大写残留、数字枚举、复读、断句；
  新包已去掉这些内容与旧的 decision 能力标记，模型名不变（`tyfy-qwen35v:0.8b` / `tyfy-qwen35v:2b`），把旧 zip 换掉重启即可自动重解包。

## License

本仓库的打包产物与说明文档以 [Apache-2.0](LICENSE) 开源。

- **Qwen3.5** 系列模型版权归阿里通义千问所有，遵循其官方 **Apache-2.0** 模型协议（见 [Qwen/Qwen3.5-0.8B](https://huggingface.co/Qwen/Qwen3.5-0.8B)）。0.8B / 2B 视觉版均使用官方 Qwen3.5 多模态权重（GGUF 由 unsloth 转换：[unsloth/Qwen3.5-0.8B-GGUF](https://huggingface.co/unsloth/Qwen3.5-0.8B-GGUF)、[unsloth/Qwen3.5-2B-GGUF](https://huggingface.co/unsloth/Qwen3.5-2B-GGUF)，主模型 Q4_K_M + 视觉塔 mmproj-F16），Apache-2.0。
- **混元 HY-MT2** 模型版权归腾讯所有，遵循腾讯混元自身的模型协议，使用前请自行查阅。
