[English](README.md) | **中文**

# 愿你一直开心

一张在网页浏览器里打开的互动 3D 圣诞剪纸贺卡。

**玩法文件：** [`wishing-you-keep-happy-christmas.html`](wishing-you-keep-happy-christmas.html)

## 这是什么

这是一张互动立体圣诞剪纸（kirigami）贺卡，做成一个单独的 HTML 文件。用桌面浏览器在本地打开，就能看到午夜圣诞舞台，并亲手翻开这张卡片。

示例贺卡使用水彩圣诞树封面，以及七张内页人像。四种封面都已打进这个 HTML，也放在 [`covers/`](covers/) 里供选择。

## 怎么使用

1. 下载 [`wishing-you-keep-happy-christmas.html`](wishing-you-keep-happy-christmas.html)。
2. 用桌面浏览器打开它（双击文件，或把文件拖进浏览器窗口）。
3. 点击贺卡，或按 **O**，把卡片打开。
4. 拖动，或按 **T**，翻到背面。
5. 卡片打开之后，点击一处镂空，或一张漂浮的照片，就可以上传你自己的图片。图片只保存在这个浏览器的 localStorage 里。
6. 要换封面，点击页面底部的四枚封面缩略图。选择会记在这个浏览器里。也可以用这样的链接打开：`wishing-you-keep-happy-christmas.html?cover=cover-01-santa-lantern`。

GitHub 的文件预览不会播放这段 3D 互动。请下载 HTML，在本地打开。

**手机：** 请下载这个 HTML，用浏览器打开（GitHub 的文件预览看不到 3D 效果）。竖屏时，贺卡翻开之后，完整的两页展开会留在屏幕上，整封信也能看见（Dear, / Wishing you keep happy. / Love, Sara.）。打开时两侧装饰会隐藏。点按翻开和上传照片仍然可用。桌面布局保持原样。

## 选择封面

示例默认使用 **圣诞树**（`covers/cover-03-christmas-tree.jpg`）。四种水彩封面都已打进 HTML，用页面底部的缩略图切换：

| 文件 | 封面 |
| --- | --- |
| [`covers/cover-01-santa-lantern.jpg`](covers/cover-01-santa-lantern.jpg) | 提着灯笼走在雪林里的圣诞老人 |
| [`covers/cover-02-puppy-gifts.jpg`](covers/cover-02-puppy-gifts.jpg) | 围红围巾的金毛小狗，身边是礼物 |
| [`covers/cover-03-christmas-tree.jpg`](covers/cover-03-christmas-tree.jpg) | 月光下装饰好的圣诞树（默认） |
| [`covers/cover-04-sleigh-reindeer.jpg`](covers/cover-04-sleigh-reindeer.jpg) | 圣诞老人的雪橇与驯鹿飞过冬林 |

[`covers/`](covers/) 里是同样的 5:7 JPEG，也可以用在别处。

## 内文

```
Dear,
Wishing you keep happy.
Love, Sara.
```

## 预览

合上的正面，午夜圣诞舞台。

![合上的贺卡正面：深绿色午夜舞台，左侧圣诞树，上方月亮，右侧金色饰品，飘雪，中央是水彩圣诞树封面](preview/01-closed-front-christmas-stage.png)

正面漆面迎着光。

![贺卡正面倾斜，圣诞树画面迎着月光](preview/02-front-paint-catching-light.png)

打开后的剪纸内页，弹出的树与雪花。

![打开的剪纸内页：左侧圆形、椭圆和星形镂空，弹出的树与雪花，右侧手写内文](preview/03-opened-kirigami-interior.png)

打开之后，拍立得和金色相框浮在页面上。

![卡片打开后，拍立得与金色圆形相框浮在内页上](preview/04-opened-floating-photos.png)

背面。

![贺卡浅粉色背面，写着 Wishing you keep happy](preview/05-back.png)

## 特点

- 午夜圣诞舞台：圣诞树、金色饰品、飘雪、月亮
- 可折叠的 3D 贺卡，漆面会迎光
- 剪纸内页，弹出的树和雪花
- 打开后漂浮的拍立得与金色相框
- 页面上可切换的四种封面
- 没有花环

## 致谢

在 Ann Nguyen 的互动贺卡技能上扩展而成：[interactive-greeting-card-skill](https://github.com/annnguyentt/interactive-greeting-card-skill)。

致谢 Ann Nguyen：<https://x.com/ann_nnng>

采用 [MIT](LICENSE) 许可证。
