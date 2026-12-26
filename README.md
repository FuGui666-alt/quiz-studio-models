# Quiz Studio Models

本仓库是 Quiz Studio 的公开离线模型分发仓，提供离线公式识别所需的 **Pix2Text MFR-1.5 量化 ONNX** 模型文件（三个文件合计约 51 MB），仅包含模型权重和分词器，不包含用户数据或题库。

## 关于 Quiz Studio

Quiz Studio 是一款本地优先、离线可用的开源学习工具：把 Word、Excel、PPT、PDF、图片与扫描件整理成可作答、可判分、可复习的交互题库。应用本体不内置题库源文件，题库与学习记录默认只保存在本机；公式识别模型采用按需下载，下载后可在手机或电脑本地完全离线地把公式图片转成 LaTeX。

- 项目介绍：[PROJECT_INTRO.md](https://github.com/FuGui666-alt/quiz-studio-releases/blob/main/PROJECT_INTRO.md)
- 更新日志：[CHANGELOG.md](https://github.com/FuGui666-alt/quiz-studio-releases/blob/main/CHANGELOG.md)
- 安装包与更新清单：[quiz-studio-releases](https://github.com/FuGui666-alt/quiz-studio-releases/releases)

## 更新记录

| 日期 | 内容 |
| --- | --- |
| 2026-12-26 | 首次公开 Pix2Text MFR-1.5 量化 ONNX 三文件（encoder、decoder、tokenizer），供 Quiz Studio 在「设置 → 离线公式识别（可选）」中按需下载并在本机校验大小与 SHA-256。 |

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
