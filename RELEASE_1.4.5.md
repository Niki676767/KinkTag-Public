# KinkTag 首次公测版（Windows + Android）

## Windows 公开包

公开包包含：

- PixAI FP16-MHA：`model_fp16_mha.onnx`
- PixAI FP32：`model.onnx`
- CLIP 模型：`clip-vit-b-32-laion2b.bin`
- 干净的初始数据库：无媒体、无文件夹、无人工标签、无上传记录、无 API key

公开包不包含私人版 `data\` 中的媒体索引、缩略图、WebView 用户数据、运行日志、窗口偏好或任何个人媒体。

### 下载与解压

到公开仓库 [KinkTag-Public 的 Releases 页面](https://github.com/sillypenguin213-max/KinkTag-Public/releases/tag/public-beta-1) 下载全部 Windows 分卷：

```text
KinkTag_Public_Beta1.7z.001
KinkTag_Public_Beta1.7z.002
KinkTag_Mobile.apk
SHA256SUMS.txt
```

把两个 Windows 分卷下载到同一个文件夹，然后右键点击 `.7z.001`，用 7-Zip 解压到当前文件夹。不要单独解压 `.002`。

解压后双击 `KinkTag.exe` 即可运行。详细功能和使用方法见公开仓库的 `README.md`。

### Android 客户端

`KinkTag_Mobile.apk` 是独立的 Android 手机端，配合 Windows 版做局域网手机同步。手机端需要与电脑端配对后使用，具体见 README 的手机同步说明。

## SHA-256

```text
65078bab93eff9f17550a64be7dad6545ed23a02aec4be74656e42ac9f5cc7df  KinkTag_Public_Beta1.7z.001
0a9f9a5461a4cb25b0d70877153ad40ae7ae86dd721dd8236e0f22aabaa9839d  KinkTag_Public_Beta1.7z.002
7e1018a2d99754e0e6f5b772fd3324fe5635ba5d687ff7c449663a7ba296abc7  KinkTag_Mobile.apk
```

本版本同时包含 FP32 和 FP16-MHA 双模型。公开版界面不显示内部版本号。
