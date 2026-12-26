[English](README.en.md)　·　[下载字体](https://github.com/PBlossom-Labs/PBJournal/releases/latest/download/PBJournal.zip)　·　[网页使用](#网页使用)　·　[许可](#许可)

![PBJournal Han 与 Latin 手写字样。一江明月，千里人心。](images/river.png)

# PBJournal

一套从一篇文章里长出来的中英文手写字体。

[《在答案到来以前》](https://about.pblossom.art/journal/PBJ-RIVER/)的开头，船还在江心。岸上有人等一船新米，有人等一位故人。

我们想把手写时的轻重、转折和一点不齐整留在纸上，也希望你读到下一行时，眼睛不用费力。于是有了这两款可以一起用的字体。

| 字体 | 字符范围 | 下载 |
| --- | --- | --- |
| **PBJournal Han** | 《通用规范汉字表》全部 8,105 字及中文标点 | [桌面 TTF](fonts/PBJournalHan-Regular.ttf) · [网页 WOFF2](fonts/PBJournalHan-Regular.woff2) |
| **PBJournal Latin** | 551 个字符，含拉丁字母、数字、带声调的拼音及常用符号 | [桌面 TTF](fonts/PBJournalLatin-Regular.ttf) · [网页 WOFF2](fonts/PBJournalLatin-Regular.woff2) |

## 写几句话

[下载完整字体包](https://github.com/PBlossom-Labs/PBJournal/releases/latest/download/PBJournal.zip)，解压后用浏览器打开 `specimen.html`。可以直接改写例句、调节字号，无需安装，也不上传文字。

在电脑上使用时，打开 `fonts` 文件夹，双击两个 `.ttf` 文件安装。重新打开编辑器，在字体列表里搜索 **PBJournal**。两款均为常规体。中文排版时，英文字母和阿拉伯数字建议搭配 Latin。

## 网页使用

把 `fonts.css` 和整个 `fonts/` 文件夹放在网页旁边，保留相对路径。

```html
<link rel="stylesheet" href="./fonts.css">
<p class="pbjournal">春江花月夜 · Chūn jiāng huā yuè yè</p>
```

样式表优先使用 Latin 排西文和数字，汉字由 Han 接续。表格里需要数字等宽时，可以加上 `font-variant-numeric: tabular-nums`。带声调的字母请优先使用 NFC 预组字符。

## 关于这套字

字形从笔画的中心线开始，用曲线描出笔势。Han 的笔画有提按，Latin 在连续书写两个 l、o、s 或 t 时会轻微变化。支持上下文替换的应用可以显示这些细节。

PBlossom Labs 负责设计与审校，制作中使用了 AI 辅助绘制与检查。字表覆盖完整，逐字审校还在继续。若发现错笔、缺字或字母粘连，欢迎[告诉我们](https://github.com/PBlossom-Labs/PBJournal/issues/new)。请附上出问题的字或短句、使用的软件和字号，有局部截图更好。

## 许可

两款字体采用 [SIL Open Font License 1.1](OFL.txt)，可用于个人和商业作品。使用字体排出的文章、海报和视频无需采用同一许可。

重新分发字体时请保留版权与许可说明，不可将字体单独出售。修改版须沿用 OFL，未经许可请另取字体名。保留名称为 **PBJournal Han** 和 **PBJournal Latin**。

本仓库提供可安装和网页嵌入的字体文件、试写页与样式表。字体许可范围不含品牌标志、文章及插画。
