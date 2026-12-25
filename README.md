# 音频设定扩展

**Xperia 1 III · Android 13**　0.2.34　|　MroSung

在索尼「音频设定」里管理播放音效，按输出设备分别保存设置，查看当前是否按原采样率播放。

适配机型：XQ-BC72 国行，固件 61.2.G.0.72A。组件：`local.xperia.audio`。

**[下载本地组装包](https://github.com/Mrosunn/Xperia-Audio/releases/download/v0.2.34/Xperia-Audio-0.2.34-kit.zip)** · [所需文件及版本校验](https://github.com/Mrosunn/Xperia-Audio/blob/v0.2.34/tools/REQUIRED.json)

此附件不能直接安装。下载同一发行页的 `assemble.py`，将自己持有的匹配文件放入 `deps` 目录，使用 Python 3 执行：

```text
python assemble.py Xperia-Audio-0.2.34-kit.zip deps output
```

组装只在电脑上进行，所有依赖及成品都要通过 SHA-256 校验，成功后安装 `output/XperiaAudio-0.2.34.apk`。

## 功能

- 分别调整输出增益、限幅、响度均衡、脉冲卷积和立体声。扬声器优化支持手动开启，也可在高音量时自动启用。
- 在「蝰蛇音效 → 输出设备」选择要调节的设备。打开「原采样率优先」后，若音效和直出冲突，蝰蛇会让出该会话；两者可共用时仍可处理。
- 下拉音乐卡片可区分开关状态与当前播放状态。原采样率标记只说明当前音频路径，不代表所有格式都支持原生直出。

## 使用

1. 先启用系统增强的索尼音频设定、系统界面、索尼音乐等相关作用域；再安装音频服务 APK 和精简驱动 ZIP，重启。
2. 在「设置 → 声音 → 音频设定」里打开蝰蛇音效，按系统提示允许音频相关权限，低音量开始播放，再展开状态卡片核对。
3. 若 360 Upmix 正在使用，请先关闭它。想恢复原厂音效时，先关闭蝰蛇和原采样输出，再停用精简驱动并重启。

配套项目：[系统增强](https://github.com/Mrosunn/Xperia-System-Enhancements) · [蝰蛇音效精简驱动](https://github.com/Mrosunn/Xperia-ViPER-Lite)

内联音效依赖 ViPERDSP。完整 APK 用于个人恢复。归档时移除了调试路径，保留原签名证书；24 个运行区段逐项比对一致。处理后的包未在手机重装。

## 实机画面

**音频设定全页**

<a href="docs/images/sound.png"><img src="docs/images/sound.png" alt="音频设定全页" width="430"></a>

**实际生效的四项处理**

<a href="docs/images/effects-live.png"><img src="docs/images/effects-live.png" alt="实际生效的四项处理" width="430"></a>

**扬声器播放：工作中**

<a href="docs/images/viper-live.png"><img src="docs/images/viper-live.png" alt="扬声器播放：工作中" width="430"></a>

**有线播放：已让出，原采样 44100 Hz**

<a href="docs/images/panel-expanded.png"><img src="docs/images/panel-expanded.png" alt="有线播放：已让出，原采样 44100 Hz" width="430"></a>

**输出增益与限制**

<a href="docs/images/limiter.png"><img src="docs/images/limiter.png" alt="输出增益与限制" width="430"></a>

**响度均衡**

<a href="docs/images/loudness.png"><img src="docs/images/loudness.png" alt="响度均衡" width="430"></a>

**脉冲卷积器**

<a href="docs/images/impulse.png"><img src="docs/images/impulse.png" alt="脉冲卷积器" width="430"></a>

**立体声**

<a href="docs/images/stereo-ui.png"><img src="docs/images/stereo-ui.png" alt="立体声" width="430"></a>
