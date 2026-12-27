# 花园门后

![玫瑰栅门滑开，露出一辆红色自行车。蝴蝶落在车篮里小猫的鼻尖上。](preview.gif)

[观看无声短片](demo.mp4) · [试验笔记](prompts.md) · [English](README.md)

隔着栅门，还能看见多少根后轮辐条？沿着轮圈找一圈，再看看蝴蝶落到了哪里。

这是用 Canvas 绘制的原创动画。车身、栅门各自独立，同一时刻可以得到可见部分、完整轮廓和被挡部分三张黑白蒙版。全部由绘图代码计算，没有运行模型。

## 离线试做

下载仓库 ZIP，解压后在浏览器打开 **index.html**。

1. 选 **Scene**，点 **First frame** 回到第一帧，观察后轮。
2. 在 **Visible**（可见）、**Whole**（完整）和 **Hidden**（遮挡）之间切换。帧和门的位置保持不动，白色表示选中的自行车像素。
3. 向左拖动画面，或将 **Gate** 调到 26%。切换到 Hidden，再点 **Open gate**。画面全黑表示没有车身被挡住。
4. **Save PNG** 保存当前视图，分辨率 1280 × 720。点 **Play** 恢复动画轨迹。短片每秒 24 帧，共 5.5 秒。

| 关门输入图 | 同一刻的开门参考图 |
| --- | --- |
| [![栅门挡住后轮](before.png)](before.png) | [![露出完整单车](after.png)](after.png) |

[查看完整蒙版](example.png)。车篮、车铃、脚撑和后架算车身，小猫和蝴蝶单独绘制。轮辐之间应留黑色空隙。

## 双图比较

在 [Teruns 双图对比](https://teruns.com/before-after-studio?utm_source=github&utm_medium=garden_bicycle&utm_campaign=before-after-studio&utm_content=before-after-studio) 依次加载上面两张图，选 **Side by side**，让两张图完整显示后导出。在线工具用于比较静帧，动画和蒙版在本地页面操作。

[更多动效练习](https://github.com/Haihe2026/awesome-ai-motion-examples)

本练习对应 [MatatabiAI 的 Ideogram 4.6 Schematic LoRA](https://huggingface.co/MatatabiAI/ideogram-4.6-schematic-lora) 中的可见分割和遮挡补全分割。适配器标注非商用，实际使用前请先核对作者及底模条款。本仓库只按 [MIT 许可](LICENSE) 提供原创代码、绘图和成片，不含外部权重、工作流或示例。
