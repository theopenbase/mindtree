---
title: "利用Obsidian Web Clipper实现网页剪藏"
source: "https://mp.weixin.qq.com/s/kijC9z3LEj5gad0Pgrx0TQ"
author:
  - "[[微信公众平台]]"
published:
created: 2025-12-07
description:
tags:
  - "clippings"
---
![[d422c7aaab826f4849931293e07d7f1e_MD5.jpg]]

[Re221](https://mp.weixin.qq.com/s/) *2025年4月16日 20:13*

本文介绍的是利用Obsidian Web Clipper插件在进行网页剪藏至Obsidian时进行网文内容进行总结提炼等预处理，其工作内容如下：

- Obsidian Web Clipper，将Deepseek嵌入其属性设置，并对网页剪藏内容进行预处理；
- Local Images Plus，在于将Obsidian中剪藏网页的图片转为本地存储；
- GridExplore，以卡片视图的模式呈现Obsidian文件，直观漂亮。

  

1\. 在浏览器中安装Obsidian Web Clipper扩展。

Obsidian Web Clipper是 Obsidian在浏览器（Safari/Chrome/Firefox）的插件，用以剪藏网页至OB的指定文件夹中。

因我使用Safari浏览器，就以Safari为例进行说明。

点击 Safari 浏览器左上角，展开“Safari浏览器扩展”进入找到Obsidian Web Clipper，安装即可。

![图片](https://mp.weixin.qq.com/s/www.w3.org/2000/svg'%20xmlns:xlink='http://www.w3.org/1999/xlink'%3E%3Ctitle%3E%3C/title%3E%3Cg%20stroke='none'%20stroke-width='1'%20fill='none'%20fill-rule='evenodd'%20fill-opacity='0'%3E%3Cg%20transform='translate(-249.000000,%20-126.000000)'%20fill='%23FFFFFF'%3E%3Crect%20x='249'%20y='126'%20width='1'%20height='1'%3E%3C/rect%3E%3C/g%3E%3C/g%3E%3C/svg%3E)

安装后点击“Safari浏览器”→“设置”→“扩展”，勾选列表中“Obsidian Web Clipper”，使Obsidian Web Clipper图标出现在书签栏。

以后，右键点击书签栏Obsidian Web Clipper图标，选择“管理扩展”→“设置”即可进入Obsidian Web Clipper设置。

![图片](https://mp.weixin.qq.com/s/www.w3.org/2000/svg'%20xmlns:xlink='http://www.w3.org/1999/xlink'%3E%3Ctitle%3E%3C/title%3E%3Cg%20stroke='none'%20stroke-width='1'%20fill='none'%20fill-rule='evenodd'%20fill-opacity='0'%3E%3Cg%20transform='translate(-249.000000,%20-126.000000)'%20fill='%23FFFFFF'%3E%3Crect%20x='249'%20y='126'%20width='1'%20height='1'%3E%3C/rect%3E%3C/g%3E%3C/g%3E%3C/svg%3E)

  

2\. Obsidian Web Clipper的设置

进入Obsidian Web Clipper进行设置，具体内容：

常规设置：

填写Obsidian的“库”名称，如下图：

![图片](https://mp.weixin.qq.com/s/www.w3.org/2000/svg'%20xmlns:xlink='http://www.w3.org/1999/xlink'%3E%3Ctitle%3E%3C/title%3E%3Cg%20stroke='none'%20stroke-width='1'%20fill='none'%20fill-rule='evenodd'%20fill-opacity='0'%3E%3Cg%20transform='translate(-249.000000,%20-126.000000)'%20fill='%23FFFFFF'%3E%3Crect%20x='249'%20y='126'%20width='1'%20height='1'%3E%3C/rect%3E%3C/g%3E%3C/g%3E%3C/svg%3E)

解释器

主要是设置Deepseek模型的API及网址等，点击进入“解释器”：

![图片](https://mp.weixin.qq.com/s/www.w3.org/2000/svg'%20xmlns:xlink='http://www.w3.org/1999/xlink'%3E%3Ctitle%3E%3C/title%3E%3Cg%20stroke='none'%20stroke-width='1'%20fill='none'%20fill-rule='evenodd'%20fill-opacity='0'%3E%3Cg%20transform='translate(-249.000000,%20-126.000000)'%20fill='%23FFFFFF'%3E%3Crect%20x='249'%20y='126'%20width='1'%20height='1'%3E%3C/rect%3E%3C/g%3E%3C/g%3E%3C/svg%3E)

点击提供商的“编辑”进行设置，分别为“提供商”、“基础URL”、“API密钥”进行设置，完成后“保存”：

![图片](https://mp.weixin.qq.com/s/www.w3.org/2000/svg'%20xmlns:xlink='http://www.w3.org/1999/xlink'%3E%3Ctitle%3E%3C/title%3E%3Cg%20stroke='none'%20stroke-width='1'%20fill='none'%20fill-rule='evenodd'%20fill-opacity='0'%3E%3Cg%20transform='translate(-249.000000,%20-126.000000)'%20fill='%23FFFFFF'%3E%3Crect%20x='249'%20y='126'%20width='1'%20height='1'%3E%3C/rect%3E%3C/g%3E%3C/g%3E%3C/svg%3E)

编辑“模型”，分别为“提供商”、“模型名称”、“模型ID”进行设置，完成后“保存”：

![图片](https://mp.weixin.qq.com/s/www.w3.org/2000/svg'%20xmlns:xlink='http://www.w3.org/1999/xlink'%3E%3Ctitle%3E%3C/title%3E%3Cg%20stroke='none'%20stroke-width='1'%20fill='none'%20fill-rule='evenodd'%20fill-opacity='0'%3E%3Cg%20transform='translate(-249.000000,%20-126.000000)'%20fill='%23FFFFFF'%3E%3Crect%20x='249'%20y='126'%20width='1'%20height='1'%3E%3C/rect%3E%3C/g%3E%3C/g%3E%3C/svg%3E)

新建模版

为Obsidian Web Clipper设置触动及处理文件的模版。点击“新建模版”，进入“编辑模版”页面，模版名称自定（本人给模版起名“Obsidian”）：

![图片](https://mp.weixin.qq.com/s/www.w3.org/2000/svg'%20xmlns:xlink='http://www.w3.org/1999/xlink'%3E%3Ctitle%3E%3C/title%3E%3Cg%20stroke='none'%20stroke-width='1'%20fill='none'%20fill-rule='evenodd'%20fill-opacity='0'%3E%3Cg%20transform='translate(-249.000000,%20-126.000000)'%20fill='%23FFFFFF'%3E%3Crect%20x='249'%20y='126'%20width='1'%20height='1'%3E%3C/rect%3E%3C/g%3E%3C/g%3E%3C/svg%3E)

“行为”项选择设为：创建新笔记

“笔记名称”项设置：{{"本文的中文标题"}}

- 注：该设置执行后，为Deepseek为网文起的新标题。

  

“笔记位置”项网页剪藏后在Obsidian中的存储文件夹或路径

“保管库”项同前面的\*\*常规设置\*\*中的“库”名称

“模版触发器”项，因目前网页剪藏多为微信公众号文章，故设置为：https://mp.weixin.com/

\- 这样，遇到网址为https://mp.weixin.com/者，即启动该模版。

\- 其它启动规则也如是设置，每行一个启动规则。

“属性”项可如下图设置：

![图片](https://mp.weixin.qq.com/s/www.w3.org/2000/svg'%20xmlns:xlink='http://www.w3.org/1999/xlink'%3E%3Ctitle%3E%3C/title%3E%3Cg%20stroke='none'%20stroke-width='1'%20fill='none'%20fill-rule='evenodd'%20fill-opacity='0'%3E%3Cg%20transform='translate(-249.000000,%20-126.000000)'%20fill='%23FFFFFF'%3E%3Crect%20x='249'%20y='126'%20width='1'%20height='1'%3E%3C/rect%3E%3C/g%3E%3C/g%3E%3C/svg%3E)
- title：{{title}} \[Deepseek 给该网页总结概括的新题目\]
- alise：{{title}} \[网页的原名称\]
- source：{{url}} \[网页的链接\]
- created：{{date}} {{HH:mm}} \[网页剪藏的时间\]
- author： \[作者，或微信公众号\]
- description：{{"本文的中文摘要，1句话提取核心内容"}} \[Deepseek 对该网文的内容总结\]
- tags：可以自设标签，如：

{{"如果内容为发布的建筑设计竞赛信息，则为：competition\_竞赛信息"}}

也可以自己添加字段。我更多剪藏的是建筑作品的网页，因此添加：

- designer：{{"建筑设计师或建筑事务所，如没有则空缺"}} \[这样，Deepseek会自动添加该网页相关的建筑设计师或建筑事务所\]

“笔记内容”项可如下图设置：

![图片](https://mp.weixin.qq.com/s/www.w3.org/2000/svg'%20xmlns:xlink='http://www.w3.org/1999/xlink'%3E%3Ctitle%3E%3C/title%3E%3Cg%20stroke='none'%20stroke-width='1'%20fill='none'%20fill-rule='evenodd'%20fill-opacity='0'%3E%3Cg%20transform='translate(-249.000000,%20-126.000000)'%20fill='%23FFFFFF'%3E%3Crect%20x='249'%20y='126'%20width='1'%20height='1'%3E%3C/rect%3E%3C/g%3E%3C/g%3E%3C/svg%3E)

摘要：{{" 本文的中文摘要，1 句话提取核心内容，以及 3 个关键点，用有序列表展示 "}} \[Deepseek对网文的总结\]

\*\*\* \[MD语法分割线\]

\## {{title}} \[网文原题目，同属性的“alise”\]

{{content}} \[网文内容\]

  

3\. Obsidian Web Clipper的剪藏

设置完毕，打开准备剪藏的网页，点击“Obsidian Web Clipper”插件图标即开始网页预整理及网页剪藏的运行。

运行中显示：

![图片](https://mp.weixin.qq.com/s/www.w3.org/2000/svg'%20xmlns:xlink='http://www.w3.org/1999/xlink'%3E%3Ctitle%3E%3C/title%3E%3Cg%20stroke='none'%20stroke-width='1'%20fill='none'%20fill-rule='evenodd'%20fill-opacity='0'%3E%3Cg%20transform='translate(-249.000000,%20-126.000000)'%20fill='%23FFFFFF'%3E%3Crect%20x='249'%20y='126'%20width='1'%20height='1'%3E%3C/rect%3E%3C/g%3E%3C/g%3E%3C/svg%3E)

预整理完毕，“deepseek-chat”一行变成绿色，并显示所用的时间。

![图片](https://mp.weixin.qq.com/s/www.w3.org/2000/svg'%20xmlns:xlink='http://www.w3.org/1999/xlink'%3E%3Ctitle%3E%3C/title%3E%3Cg%20stroke='none'%20stroke-width='1'%20fill='none'%20fill-rule='evenodd'%20fill-opacity='0'%3E%3Cg%20transform='translate(-249.000000,%20-126.000000)'%20fill='%23FFFFFF'%3E%3Crect%20x='249'%20y='126'%20width='1'%20height='1'%3E%3C/rect%3E%3C/g%3E%3C/g%3E%3C/svg%3E)

  

然后，点击“添加到 Obsidian”，就可以将预整理后的网页存入Obsidian了。

![图片](https://mp.weixin.qq.com/s/www.w3.org/2000/svg'%20xmlns:xlink='http://www.w3.org/1999/xlink'%3E%3Ctitle%3E%3C/title%3E%3Cg%20stroke='none'%20stroke-width='1'%20fill='none'%20fill-rule='evenodd'%20fill-opacity='0'%3E%3Cg%20transform='translate(-249.000000,%20-126.000000)'%20fill='%23FFFFFF'%3E%3Crect%20x='249'%20y='126'%20width='1'%20height='1'%3E%3C/rect%3E%3C/g%3E%3C/g%3E%3C/svg%3E)

上图为网页剪藏完成的样子，左侧为网页内容，右侧为网页属性。

  

另外，如果在选定网文内容后直接点击“Obsidian Web Clipper”插件图标，这样就只保存选定的内容，保存后看上去非常干净。

如果在“笔记内容”中加入以下内容：

{{" 如果内容为发布的设计竞赛信息、会议举办信息等事件，则显示“时间：”，回车换行后用待办事项列出该事件的关键时间节点（设计竞赛信息列出报名截止、成果提交 2 个时间节点；会议举办信息列出摘要提交、成果提交 2 个时间节点），各时间节点前均附加“- \[ \] 事件名称（如：第 60 届“中央玻璃”国际建筑设计竞赛）”，格式参考：- \[ \] 事件名称（如：第 60 届“中央玻璃”国际建筑设计竞赛）+20250416 周三 报名截止 "}}

Deepseek就会针对发布设计竞赛信息、会议举办信息等事件的网页进行时间节点的信息提取，直接在 checklist 插件中直接列出时间与待办事项。

![图片](https://mp.weixin.qq.com/s/www.w3.org/2000/svg'%20xmlns:xlink='http://www.w3.org/1999/xlink'%3E%3Ctitle%3E%3C/title%3E%3Cg%20stroke='none'%20stroke-width='1'%20fill='none'%20fill-rule='evenodd'%20fill-opacity='0'%3E%3Cg%20transform='translate(-249.000000,%20-126.000000)'%20fill='%23FFFFFF'%3E%3Crect%20x='249'%20y='126'%20width='1'%20height='1'%3E%3C/rect%3E%3C/g%3E%3C/g%3E%3C/svg%3E)

而把事项列在时间之前，也是为了将同一事件的待办事项列在一起：

![图片](https://mp.weixin.qq.com/s/www.w3.org/2000/svg'%20xmlns:xlink='http://www.w3.org/1999/xlink'%3E%3Ctitle%3E%3C/title%3E%3Cg%20stroke='none'%20stroke-width='1'%20fill='none'%20fill-rule='evenodd'%20fill-opacity='0'%3E%3Cg%20transform='translate(-249.000000,%20-126.000000)'%20fill='%23FFFFFF'%3E%3Crect%20x='249'%20y='126'%20width='1'%20height='1'%3E%3C/rect%3E%3C/g%3E%3C/g%3E%3C/svg%3E)

  

4\. Local Images Plus

Obsidian Web Clipper剪藏笔记中的图片仍然是网络外链的形式，可以通过Obsidian的第三方插件Local Images Plus，将网络剪裁中的图片文件自动转化为本地图片文件，永久保存。

该插件安装后简单设置启用即可。

随着 Obsidian Web Clipper 将网页剪藏完毕，Local Images Plus 自动执行将图片地址由网络地址转变为本地存储，基本不用管它。

网页图片是否能够全数下载本地，还与网络情况有关。

不过，我自己发现，在Safari浏览器加载网页时，如果加载两遍，基本就能够全数下载图片。我猜可能加载两遍，是使Safari浏览器完全加载了网页内容。也许只是个人网络的特例，遇到这种情况不妨试一下。

  

5\. GridExplore

这是一个为 Obsidian设计的网格视图插件，旨在提供一种更直观的方式来浏览和管理笔记和文件夹。

可以视作是网页剪裁后的一种呈现方式。

插件安装后，其选项界面如下，设置也非常简单直接：

![[f6d9648a1a54ee189ea0bfd1f72a1efa_MD5.png]]

完成设置后，在Obsidian左侧工具栏会出现一个网格状的图标，点击执行如下图。

![[17f8c8089aa4c4a60b564df5386f6772_MD5.png]]

其中的缩略图，就是剪藏网页文件中的第一张图。

希望大家能够喜欢这种页面预览模式。

  

  

继续滑动看下一个

Re221

向上滑动看下一个

Re221