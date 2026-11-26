# bstool-models

**非官方模型镜像**，用于给「国网标书转双层」专家包提供稳定、可校验的 OCR 模型下载源。本仓库不代表 Datalab / indra-ocr 官方，也未获其背书。

## 内容

| 项 | 说明 |
|---|---|
| 上游 | `datalab-to/indra-ocr` tag `v1.1.0`（Hugging Face） |
| 上游代码许可 | Apache-2.0（`indra_ocr` Python 包） |
| 上游权重许可 | **modified OpenRAIL-M**（全文见 `LICENSE-OpenRAIL-M.txt`） |
| 本仓库改动 | 仅将上游 11 个模型文件重新打包为单个 zip，并生成 `manifest.json`（逐文件 SHA256）。**未修改、未量化、未重训任何权重** |
| Release 资产 | `indra_models_v1.1.0.zip` |

## 文件信息

```
文件名   indra_models_v1.1.0.zip
大小     53342503 字节（约 53.3 MB）
SHA256   8acb0a019c187650ab683caba187db4003752d9dfe5d65ebcede7f2ad4ad009b
内部结构 manifest.json + det.onnx / rec.onnx / rec_cjk.onnx / rec_world.onnx /
         rec_rtl.onnx / order.onnx / orient.onnx / script.onnx / meta.json /
         lm.npz / lm_world.npz
```

下载后可自行校验：

```bash
certutil -hashfile indra_models_v1.1.0.zip SHA256      # Windows
sha256sum indra_models_v1.1.0.zip                      # Linux / macOS
```

## 怎么用

专家包内（有网）：

```bash
python scripts/获取内核.py --download
```

指定本源：

```bash
python scripts/获取内核.py --download --url https://github.com/<owner>/bstool-models/releases/download/indra-v1.1.0/indra_models_v1.1.0.zip
```

或直接设环境变量 `BSTOOL_MODEL_URL` 指向上面的直链。脚本会依次尝试多个源，并用整包 SHA256 + 包内逐文件 SHA256 双重校验，不符即拒绝安装。

## 许可与义务

本仓库随附 `LICENSE-OpenRAIL-M.txt`（上游原文本）。下载、复制、分发或使用本模型，即视为接受该协议。其中 **Use Restrictions** 条款对用途有明确限制，商业使用前请自行通读；再分发时必须：

1. 保留本许可全文与 `NOTICE`；
2. 保留来源与修改说明；
3. 不得移除或放宽原有使用限制；
4. 不得暗示 Datalab 对本仓库或你的产品提供担保。

权重按「现状」提供，不附带任何明示或默示担保。

## 联系

问题或校验不符：zyg917@163.com
