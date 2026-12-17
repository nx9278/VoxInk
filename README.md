# VoxInk · 声墨

Windows x64 本地音视频转写工具。把录音或视频拖入队列，可批量转成带时间轴的文稿，在浏览器里点句子回听、校对。

**[下载 v1.5.1 便携包](https://github.com/nx9278/VoxInk/releases/download/v1.5.1/VoxInk-1.5.1-Windows-x64.7z)**　·　[发布说明与校验值](https://github.com/nx9278/VoxInk/releases/tag/v1.5.1)

## 开始使用

1. 在 Releases 的 Assets 中下载 `VoxInk-1.5.1-Windows-x64.7z`（约 1.95 GiB）。GitHub 自动生成的 Source code 压缩包只含仓库说明。
2. 使用 [7-Zip](https://www.7-zip.org/) 将整个压缩包解压到可写的本地文件夹。解压后约 2.56 GiB，建议预留 6 GB 空间。
3. 打开 `VoxInk` 文件夹，双击 `VoxInk.exe`。所有子目录都要保留。
4. 先拖入一段自己的短录音，选择场景和输出格式，点击“开始转写”。双击完成的文件即可打开默认校对网页。

## 使用建议

- 自带 SenseVoice、Fun-ASR-Nano 和 Qwen3-ASR，可用 CPU 离线识别。默认启用 Nano 和自动热词，想快速出稿可切换到 SenseVoice。
- 内置金融、学习、会议、科研四个场景。名词库可记录专名和别名，校对时请回听确认人名、股名和数字。
- 可选网页、Markdown、Word、TXT、SRT 等格式。视频默认使用第一条音轨，也可另存 MP3。
- 识别在本机完成。导出的校对网页包含文字和本机媒体路径，分享前请检查。请只处理有权使用的音视频。

## 系统与校验

适用于 Windows x64，需 .NET Framework 4.8。若系统提示缺少运行库，可从微软获取 [Visual C++ x64 运行库](https://aka.ms/vs/17/release/vc_redist.x64.exe)。已内置 Python，无需另行安装。程序未做数字签名，请核对来源与校验值。

在下载目录打开 PowerShell，运行以下命令，将结果与发布页的 SHA-256 对照。

```powershell
Get-FileHash -Algorithm SHA256 -LiteralPath .\VoxInk-1.5.1-Windows-x64.7z
```

## 组件与致谢

本仓库用于提供 Windows 便携版及使用说明。各第三方组件、模型与字体保留原作者的权利和许可。包内的《组件来源.txt》列出了版本与来源。

- 识别运行库来自 [sherpa-onnx](https://github.com/k2-fsa/sherpa-onnx)，预训练模型来自其 [ASR 发布页](https://github.com/k2-fsa/sherpa-onnx/releases/tag/asr-models)。
- 阿里巴巴集团 [SenseVoiceSmall](https://github.com/QwenAudio/SenseVoice) 和 [Paraformer](https://github.com/modelscope/FunASR)，参见 [FunASR 模型开源协议](https://github.com/modelscope/FunASR/blob/main/MODEL_LICENSE)。
- [Fun-ASR-Nano](https://huggingface.co/FunAudioLLM/Fun-ASR-Nano-2512) 与 [Qwen3-ASR](https://huggingface.co/Qwen/Qwen3-ASR-0.6B) 使用 INT8 模型。ONNX 转换工作来自 [Wasser1462](https://github.com/Wasser1462) 等贡献者。
- 语音检测与说话人分组采用 [Silero VAD](https://github.com/snakers4/silero-vad) 和 [3D-Speaker](https://github.com/modelscope/3D-Speaker)。拼音数据来自 [pypinyin](https://github.com/mozillazg/python-pinyin)。
- 采用 [Python](https://www.python.org/)、[NumPy](https://numpy.org/)、[PyAV](https://github.com/PyAV-Org/PyAV) 及其动态链接的 [FFmpeg 9.1](https://ffmpeg.org/releases/ffmpeg-9.1.tar.xz) 库（[LGPL v3 或更高版本](https://www.gnu.org/licenses/lgpl-3.0.html)）。
- 界面使用 HarmonyOS Sans，Copyright 2021 Huawei Device Co., Ltd.，许可见包内 `fonts/LICENSE.txt`。

