# 通用翻译 Together —— 模型包

这里是 Minecraft 客户端翻译模组 [通用翻译 Together](https://github.com/bgzt/mc-tongyongfanyi-mod) 的 **Ollama 格式模型包**仓库。模型包**跨 MC 版本通用**（26.2 / 26.3 都用同一份），游戏版本只影响代码包的选择。

## 下载与安装

1. 从 [Releases](https://github.com/bgzt/mc-tongyongfanyi-models/releases) 下载**一个**模型包 zip；
2. 如果用本机 Ollama 离线翻译，还要去 [主仓库 Releases](https://github.com/bgzt/mc-tongyongfanyi-mod/releases/tag/v1.5.0) 下载运行时包 `tongyongfanyi-runtime-windows-x64.zip`（本机已装 Ollama 则不需要）；
3. 把下载的 zip **直接丢进 `mods/`**（不要解压），和代码包放一起；
4. 首次进游戏自动解包，无需其他操作。

用在线 API 后端（设置页填 OpenAI 兼容地址 + 密钥）的话，运行时包和模型包都不需要。

## 模型一览

| 文件 | 模型 | 体积 | 特点 |
|---|---|---|---|
| `tongyongfanyi-model-qwen35-q4.zip` | Qwen3.5 0.8B Q4 | ~517 MB | 速度快，显存占用最小 |
| `tongyongfanyi-model-qwen35-q3.zip` | Qwen3.5 0.8B Q3_K_M | ~448 MB | 最省显存，质量略降 |
| `tongyongfanyi-model-qwen35-2b-q4.zip` | Qwen3.5 2B Q4 | ~1.2 GB | 质量更好 |
| `tongyongfanyi-model-hymt2-q4.zip` | 混元 HY-MT2 1.8B Q4 | ~1.4 GB | 腾讯混元翻译专用模型，英译中效果好 |

- 模组内模型名：`tyfy-qwen35:0.8b` / `:0.8b-q3` / `:2b` / `tyfy-hymt2:1.8b`
- 上下文窗口统一 1536；本地模型闲置 10 分钟自动释放显存
- 只在游戏内设置页选模型，不要手动改 Ollama 目录

## 想自己做一个模型包？

完整流程见 [PACKAGING.md](PACKAGING.md)：从下载 GGUF、用 Ollama 封装成 `tyfy-*` 命名模型、放进模组工程目录，到 `./gradlew modelPack` 打出 zip 并发布，一步步都有。

## License

本仓库的打包产物与说明文档以 [Apache-2.0](LICENSE) 开源。

- **Qwen3.5** 系列模型版权归阿里通义千问所有，遵循其官方 **Apache-2.0** 模型协议（见 [Qwen/Qwen3.5-0.8B](https://huggingface.co/Qwen/Qwen3.5-0.8B)）。
- **混元 HY-MT2** 模型版权归腾讯所有，遵循腾讯混元自身的模型协议，使用前请自行查阅。
