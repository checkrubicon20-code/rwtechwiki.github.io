---
title: 维基结构
socialImage:
socialDescription: 《雨世界》维基之一
---
如果你只想编辑维基里的页面，那么你需要的东西全都在 `content` 文件夹里。把 `content` 作为仓库（vault）在 Obsidian 中打开即可开始。

如果你要新增页面或更换页面的头部 gif，请务必把新的头部 gif 放进 `static/embedHeaders`，因为所有预览图的引用都来自这里！

如果你想预览自己的改动，事情会稍微技术性一些，你可以跳过接下来两段，直接看[[#本地构建维基]]。

## Quartz 相关要点
接下来这部分技术性更强，但会解释维基的内部运作方式。

本维基由 [Quartz](https://quartz.jzhao.xyz/) 构建，它把 Markdown 仓库转换为网页。在 `wiki` 仓库根目录中，有几处需要重点关注：
1. `content` 文件夹，所有最终成为站点的页面都在这里
2. `quartz` 文件夹，Quartz 的所有内部实现都在这里，其中最值得注意的是 `quartz/static`（存放所有站点静态图片，即预览图与 favicon）与 `quartz/styles`（存放维基的全部样式 css，你通常只需要编辑 `custom.scss`）
3. `quartz.config.ts`，这里声明站点的两套主题（亮色与暗色）、字体与整体页面信息，以及各种插件（正是 Quartz 的"魔法配方"，页面所有酷炫之处都来自它们）
4. `quartz.layout.ts`，很少需要改动，其中包含页脚链接

眼尖的你大概会注意到到处都是 Node 的痕迹。Quartz 自带若干极其实用的命令，可用于与主仓库同步改动，以及在本地构建并测试维基（这非常酷！）。

## 本地构建维基
如果你想做的不仅是编辑维基页面，或者想在本地预览页面改动，你首先需要 [Node](https://nodejs.org/en)（至少 22 版）与 npm（至少 10.9.2 版，通常随 Node 一并安装）。

装好这两个软件后，需要在终端中打开仓库根目录 `wiki` 文件夹；如果你在 Windows 上，可以在文件资源管理器中打开该文件夹，在空白处右键并选择"在终端中打开"。如果你用 Linux，我相信你能找到办法。

在终端中输入 `npm i`。这会安装真正构建 Quartz 所需的全部依赖包。
完成后输入 `npx quartz build --serve`，就会在本地构建网站，之后你可以在任意浏览器中打开 `http://localhost:8080/` 查看站点。

## 用 Quartz 同步
Quartz 也有直接与 Git 交互的命令。`npx quartz sync`（在运行过 `npm -i` 之后）可以轻松把你的所有改动推送到 GitHub。

