# Quiz Studio Models

本仓库公开提供 Quiz Studio 离线公式识别所需的 **Pix2Text MFR-1.5 量化 ONNX** 模型文件（约 51 MB），仅包含模型权重和分词器，不包含用户数据或题库。

## 文件与校验

| 文件 | 大小（字节） | SHA-256 |
| --- | ---: | --- |
| `mfr_encoder.onnx` | 23,083,189 | `5e5141ed5f6e05851b1a38b6df85fe17c1dcb779358729fa707f9ee36b7b9dd9` |
| `mfr_decoder.onnx` | 30,114,937 | `fd0f92d7a012f3dae41e1ac79421aea0ea888b5a66cb3f9a004e424f82f3daed` |
| `mfr_tokenizer.json` | 39,161 | `3e2ab757277d22639bec28c9d7972e352d3d1dba223051fa674002dc5ab64df3` |

## 下载地址

原始地址：

- https://raw.githubusercontent.com/FuGui666-alt/quiz-studio-models/models/mfr_encoder.onnx
- https://raw.githubusercontent.com/FuGui666-alt/quiz-studio-models/models/mfr_decoder.onnx
- https://raw.githubusercontent.com/FuGui666-alt/quiz-studio-models/models/mfr_tokenizer.json

镜像地址：

- https://gh-proxy.com/https://raw.githubusercontent.com/FuGui666-alt/quiz-studio-models/models/mfr_encoder.onnx
- https://gh-proxy.com/https://raw.githubusercontent.com/FuGui666-alt/quiz-studio-models/models/mfr_decoder.onnx
- https://gh-proxy.com/https://raw.githubusercontent.com/FuGui666-alt/quiz-studio-models/models/mfr_tokenizer.json

模型来源为 Pix2Text MFR-1.5，使用和分发请遵循上游项目许可。