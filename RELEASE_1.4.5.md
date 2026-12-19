# KinkTag 1.4.5 公开版（Windows）

本版本的 Windows 公开包包含：

- PixAI FP16-MHA：`model_fp16_mha.onnx`
- PixAI FP32：`model.onnx`
- CLIP 模型：`clip-vit-b-32-laion2b.bin`
- 干净的初始数据库：无媒体、无文件夹、无人工标签、无上传记录、无 API key

公开包不包含私人版 `data\` 中的媒体索引、缩略图、WebView 用户数据、运行日志、窗口偏好或任何个人媒体。

## 下载

到本仓库的 Releases 页面下载 `KinkTag 1.4.5 公开版（FP32 + FP16-MHA）` 附件的全部 3 个分卷：

```text
KinkTag_1.4.5_Public.7z.001
KinkTag_1.4.5_Public.7z.002
KinkTag_1.4.5_Public.7z.003
```

把 3 个文件下载到同一个文件夹，然后右键 `.7z.001`，用 7-Zip 解压到当前文件夹。不要单独解压 `.002` 或 `.003`。

解压后双击 `KinkTag_Portable_1.4.5\KinkTag.exe` 即可运行。详细功能和使用方法见随包的 `README.md`。

## SHA-256

```text
6ab1a5ce87e8fc8530f383889f01133b83394a78d2a9c7211346b17ab4eb8cab  KinkTag_1.4.5_Public.7z.001
ec43e043ee28a30455bee089ce6ce1e52a26e02407002349812309f05378d607  KinkTag_1.4.5_Public.7z.002
6cab49b3f78364ffb05ecc69af3fc8b0b94129ab552e7e2c6f543eae81f959fe  KinkTag_1.4.5_Public.7z.003
```

1.4.5 公开包同时包含 FP32 和 FP16-MHA 双模型。
