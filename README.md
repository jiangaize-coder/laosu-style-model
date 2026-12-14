# laosu-style-model

基于 `Qwen3-4B` 微调的文风特异化语言模型（GGUF `Q4_K_M` 量化版）。

## 模型信息

| 项目 | 说明 |
|---|---|
| 模型文件 | `model-qwen3-4b-q4_k_m.gguf` |
| 文件大小 | 2,497,281,088 字节（约 2.33 GiB） |
| 量化格式 | `Q4_K_M` |
| 基础模型 | `unsloth/Qwen3-4B`（关闭 thinking 推理） |
| SHA256 | `2edae466c89abe50a9b08687105b0e6c62fd248412082458892ef4f4337ec383` |

## 下载与合并

由于 GitHub Release 单文件限制为 2 GiB，模型权重在 [Releases](https://github.com/jiangaize-coder/laosu-style-model/releases/tag/v1.0.0) 中分为 2 个分卷存放：

- `model-qwen3-4b-q4_k_m.gguf.part.aa`
- `model-qwen3-4b-q4_k_m.gguf.part.ab`

### 方式一：使用 GitHub CLI 下载并合并

```bash
gh release download v1.0.0 --repo jiangaize-coder/laosu-style-model
cat model-qwen3-4b-q4_k_m.gguf.part.aa model-qwen3-4b-q4_k_m.gguf.part.ab > model-qwen3-4b-q4_k_m.gguf
shasum -a 256 -c SHA256SUMS.txt
```

### 方式二：使用 curl 下载并合并

```bash
curl -LO https://github.com/jiangaize-coder/laosu-style-model/releases/download/v1.0.0/model-qwen3-4b-q4_k_m.gguf.part.aa
curl -LO https://github.com/jiangaize-coder/laosu-style-model/releases/download/v1.0.0/model-qwen3-4b-q4_k_m.gguf.part.ab
cat model-qwen3-4b-q4_k_m.gguf.part.aa model-qwen3-4b-q4_k_m.gguf.part.ab > model-qwen3-4b-q4_k_m.gguf
shasum -a 256 model-qwen3-4b-q4_k_m.gguf
```

合并后校验值应为：

```text
2edae466c89abe50a9b08687105b0e6c62fd248412082458892ef4f4337ec383  model-qwen3-4b-q4_k_m.gguf
```

## 运行示例（llama.cpp）

```bash
llama-completion -m model-qwen3-4b-q4_k_m.gguf -c 8192 -ngl 99 --temp 0.3 --top-p 0.9 --repeat-penalty 1.12
```
