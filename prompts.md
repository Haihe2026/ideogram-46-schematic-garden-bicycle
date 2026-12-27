# Garden bicycle · Field notes / 单车试验笔记

## Art direction / 原创画面提示词

> Frame a late-summer garden at the edge of a lavender field. Park a vermilion step-through bicycle in profile on a honey-colored gravel lane. Let the front basket hold a curious black kitten. Set a weathered green gate close to the viewer so its planks break up the rear wheel. Keep the camera still. Slide the gate away while a monarch-colored butterfly crosses the bell tower and lands on the kitten’s nose. The kitten squeezes its eyes shut for a beat.

> 在夏末薰衣草田旁的花园里，侧面拍一辆朱红色低跨自行车，车轮停在蜜色碎石路上。车篮里探出一只黑猫。近处绿色旧栅门的木条把后轮分成几段。机位固定，栅门滑开，一只橙色蝴蝶飞过钟楼，停在猫鼻尖。小猫短暂地眯起眼睛。

## Target for a separate image experiment / 单独图像试验的目标

Use [the closed gate](before.png) as the input. For an authorized experiment with [Ideogram 4.6 Schematic LoRA](https://huggingface.co/MatatabiAI/ideogram-4.6-schematic-lora), follow the author’s instructions for the two segmentation workflows. Keep their respective instruction templates. Change only the target description. The art direction above is for staging the scene.

> the single red bicycle on the gravel path, including its attached wicker basket, rear carrier, kickstand, chain guard, and both spoked wheels, excluding the kitten

> 碎石路上唯一的红色自行车，包含固定在车上的藤篮、后架、脚撑、链罩和两个辐条轮，不包含小猫

如有相应使用权限，可在作者提供的两种分割工作流中使用同一张关门图和同一个目标描述，仅替换各自模板中的目标。开门图用来核对，勿作为第二张输入。前面的场景提示词仅用于创作构图。

## A check you can repeat without a model / 无需模型的自检

In the offline page, press **First frame** and save all three masks. Verify that the visible and hidden masks have no white pixels in common. Their union should match the whole mask. The page thresholds the bicycle and gate layers separately at alpha 128. The edge count can vary slightly by browser.

In our Chrome render at 0% gate opening, **82,428 visible + 35,074 hidden = 117,502 whole**. At 26%, only 12,022 bicycle pixels remain hidden. At 100%, none do. These are counts from our drawing, not a model score.

回到第一帧，导出三张蒙版。可见部分与遮挡部分的白色像素不能重叠，两者合并应恰好等于完整蒙版。绘图程序对车和门分别按透明度 128 分界，浏览器对边缘的处理可能略有不同。栅门开到 26% 时，本地实测还有 12,022 个车身像素被挡。上述数字只衡量这幅原创绘图。
