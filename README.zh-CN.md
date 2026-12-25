# 最后一片枫叶

![南瓜皮卡驶过秋日果园，枫叶停在小狗鼻尖。](preview.gif)

[无声短片](demo.mp4) · [结尾插画](example.png) · [English](README.md) · [两套提示词](prompts.md)

路边两棵树先后掠过。车轮慢下来，小狗的耳朵也垂下来。你能赶在它前面找到枫叶吗？

## 离线试做

下载仓库 ZIP 并解压，用桌面浏览器打开 **index.html**。按 **Play** 播放，在第 120 帧按 **Split**，左右移动第二根滑杆。看太阳、叶片和车窗能否跨过分界线对齐。

- **Frame PNG** 保存当前画面，分屏时也能保存。
- **Structure MP4** 导出全长灰阶结构稿，简化明暗并去掉纸纹。这是绘画引导素材，不含测量深度。
- **Paint MP4** 导出同一动作的彩色片。两路均从零开始导出，完成后回到原帧。视频编码需要浏览器支持 WebCodecs 和 H.264，建议用新版桌面 Chrome。若不支持，可导出静帧或下载[现成影片](demo.mp4)。

本片、插画和交互均由 Teruns 用 Canvas 代码制作，供 [PixRenderer](https://huggingface.co/Enderfga/PixRenderer) 输入练习。未运行模型，影片展示手工编程的目标画面。

## 单独试跑模型

1. 导出 **Structure MP4**，配上[彩色首帧](after.png)。[灰稿](before.png)与彩稿均为第 0 帧，可先叠放检查。结尾图不适合作首帧。
2. 按[作者说明](https://github.com/Enderfga/PixRenderer)另装渲染器。把 structure.mp4、after.png 放入其根目录，将[第一段英文提示词](prompts.md)单独存成 leaf.txt。[英文说明](README.md)附可选命令。上游列出的流式版需要 24 GB 显存的 CUDA 显卡，初次下载模型及文本编码器约 21 GB，另按上游许可使用。
3. 两路均为 1280 × 704、24 帧每秒、189 帧，共 7.875 秒。按[流式说明](https://github.com/Enderfga/PixRenderer/blob/main/docs/streaming.md)可拆成首批 9 帧及后续 15 批各 12 帧。检查两次遮挡后前爪是否仍搭在窗沿，再看第 120 帧至 188 帧叶片位置。模型实际输出可能有差异。

把两张首帧换入 [Teruns 双图工作室](https://teruns.com/before-after-studio?utm_source=github&utm_medium=last_leaf&utm_campaign=before-after-studio&utm_content=before-after-studio)，选并排显示与完整适配，制作静图对照。完整动画在本地运行。[继续试做更多动效](https://github.com/Haihe2026/awesome-ai-motion-examples)。

原创文件采用 [MIT](LICENSE)，复用请保留声明。外部软件和模型另按各自许可使用。
