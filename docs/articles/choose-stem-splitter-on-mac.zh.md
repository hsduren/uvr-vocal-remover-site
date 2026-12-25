# Mac 音轨分离软件怎么选？两轨与多轨的输出检查

[English](choose-stem-splitter-on-mac.en.md)

这份操作说明面向手头已有本地音频的 Mac 用户。先确定需要的输出，而不是先比较模型名称。

| 任务 | 需要的文件 |
| --- | --- |
| 练唱、制作伴奏 | 人声 + 伴奏 |
| 单独练鼓、练贝斯 | 对应乐器独立于其他音轨 |
| 在音乐工程中编辑乐器 | 可单独试听、静音和编辑的多个音轨 |

## 两轨复现

1. 用 UVR Vocal Remover 导入已获授权的本地 WAV；示例是 HoliznaCC0 的 Make-Shift Salvation 片段。
2. 选择一个可写的输出文件夹，点击 Start Processing。
3. 等待完成，查看输出文件名。

![确认输入文件和输出目录](images/stem-choice-input.jpg)

![真实处理结果](images/stem-choice-result.jpg)

结果包含 Make-Shift-Salvation-vocals.wav 和 Make-Shift-Salvation-instrumental.wav。前者是人声，后者是其他伴奏。截图来自既有 macOS 客机 UVR 0.1.2 实录；不是对新版处理速度的测试。

把三个文件在同一播放位置、相近音量下对比，检查残留人声、乐器衰减和声音拖尾。处理完成不代表每首歌都能无损分离，伴奏中的鼓和贝斯不会自动变成独立文件。

## 多轨需求

Apple 的 [Logic Pro 音轨拆分器指南](https://support.apple.com/zh-cn/guide/logicpro/lgcp61bae908/mac) 说明，M1 或更新的苹果芯片 Mac 可以在音频区域中通过 Processing > Stem Splitter 提取鼓、贝斯等音轨。选择能独立分离目标乐器的工具。这里仅对比工作方式，未对 Logic Pro 进行同音源性能或音质测试。

只需要人声和伴奏，可参考[完整两轨操作教程](remove-vocals-from-song-on-mac.zh.md)；产品信息见 [UVR Vocal Remover 官网](https://uvrvocalremover.app/zh-cn/)。
