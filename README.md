# Whisper R3b

**在 M1 8 GB Mac 上，约 7 分钟的普通话录音用 22.43 秒转完。** 与原版 Whisper Large v3 Turbo 的 FP16 复核流程相比，本次端到端耗时减少 **69.34%**，转写吞吐量达到原来的 **3.26 倍**。同批录音的字错率从 **7.90% 降至 5.17%**。

| 同一批 9 段普通话录音 | 耗时 | 转写速度 | 字符错误 | 字错率 ↓ |
| --- | ---: | ---: | ---: | ---: |
| 原版 Whisper Large v3 Turbo · whisper.cpp FP16 | 73.18 秒 | 5.73 倍实时 | 104 | 7.90% |
| **R3b · MLX** | **22.43 秒** | **18.70 倍实时** | **68** | **5.17%** |

**发布包复测**　全新环境连续运行三轮，中位数为 **25.76 秒**，较上述原版记录仍节省约 **65%** 的时间。三轮的所有文字和字幕均与研发版逐字节一致。

这组对照包含 6 段短朗读和 3 段拼接长录音，共 419.56 秒、1,316 个参考字。两个入口各运行一轮，均计入进程启动、加载模型、识别和写出 TXT、SRT。耗时反映整套推理流程的差异。字错率改善主要来自一段长录音避免了复读，剔除该段后 R3b 合计多错 6 字。[查看逐段统计与复测](MODEL_CARD.md#performance)

**在 Apple 芯片 Mac 上离线转写普通话和耳语，输出简体中文 TXT 和带时间轴的 SRT 字幕。**

R3b 是 Whisper Large v3 Turbo 的中文适配模型。它根据声音特征自动切换普通话和耳语权重，支持按停顿拆分长录音，检查疑似复读并抑制部分无语音误输出。推理使用 MLX，已在 8 GB 内存的 M1 Mac 上测试。

[模型卡与评测](MODEL_CARD.md) · [下载页](https://github.com/liychng5/Whisper-R3b/releases) · [数据和第三方许可](THIRD_PARTY_NOTICES.md)

## 安装

下载并解压 [R3b-MLX.zip](https://github.com/liychng5/Whisper-R3b/raw/refs/heads/main/R3b-MLX.zip)。压缩包包含三组训练好的适配权重、抗噪分流器、模型清单和推理源码。请在解压后的 `R3b-MLX` 目录中打开终端。推荐使用原生 arm64 Python 3.13。

```bash
bash install.sh
.venv/bin/python transcribe.py "录音.wav"
```

初次安装会创建独立环境，下载约 1.62 GB 的[原版 Whisper 权重](https://huggingface.co/ggerganov/whisper.cpp/blob/0b364b566045a405be7225ee1e415a073e04da77/ggml-large-v3-turbo.bin)，自动合并增量并逐文件校验。合并后的五个文件共约 1.55 GB。建议安装时预留 5 GB 磁盘空间。已有对应的 FP16 原版文件可使用 `bash install.sh --original "/完整路径/ggml-large-v3-turbo.bin"`。

## 转写

安装完成后双击 `R3b.command` 选择一个或多个文件。命令行也支持多文件、输出目录和临时术语。转写过程无需联网，无需教师模型或 API 密钥。

```bash
.venv/bin/python transcribe.py -o 输出 --terms "语音识别、声学模型" "采访.m4a" "讲座.mp4"
.venv/bin/python rebuild.py --check
```

- 16 kHz 单声道 PCM16 WAV 可直接识别。处理其他常见音视频格式需要 FFmpeg，可通过 `brew install ffmpeg` 安装。
- 结果默认保存在原文件旁。用 `--raw` 保留原字形和标点。要保留停顿或关闭复读重试，分别使用 `--keep-pauses` 和 `--keep-repeats`。
- 不超过 30 秒的文件只判断一次发声方式。长录音按可用的停顿分组，一个窗口内只能使用一种发声方式。强噪声、连续耳语、重叠说话和专有名词仍可能产生错误。

## 实测范围

| 录音 | 样本量 | 字错率 |
| --- | ---: | ---: |
| 真人普通话耳语 | 48 段 | 27.30% |
| 同句正常朗读 | 48 段 | 2.15% |
| 普通话降音量加噪 | 12 段 | 6.25% |

耳语测试含两位说话人各读 24 句。错误统计涵盖替换、删除和插入。结果来自同集复测，适用于这批录音。更多训练细节、分流成绩、端到端耗时和限制见[模型卡](MODEL_CARD.md)。

## English

On a 419.56-second Mandarin batch, R3b took **22.43 s vs 73.18 s** for the FP16 whisper.cpp reference on an 8 GB M1 Mac. Character error rate was **5.17% vs 7.90%**. The gain in accuracy largely came from one repetition-heavy clip.

Whisper R3b is a local Mandarin ASR model for Apple Silicon. The [compact package](https://github.com/liychng5/Whisper-R3b/raw/refs/heads/main/R3b-MLX.zip) contains trained short and long decoder adapters, a whispered speech encoder adapter, a noise-aware router and the Python inference source. Unzip it, enter `R3b-MLX`, and run `bash install.sh` with native arm64 Python 3.13. Installation reconstructs and verifies the inference weights from the pinned Whisper base. Audio stays on the Mac. The individual adapters require the included MLX runtime.
