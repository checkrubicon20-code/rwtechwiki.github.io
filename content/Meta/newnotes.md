---
title: 添加新页面
socialImage:
socialDescription: 《雨世界》维基之一
---
如果你想为维基添加新页面，有几点很重要需要注意。
通用排版格式可以从其他页面中学到（在 Obsidian 里打开看看即可），但最重要的一点——Frontmatter（元数据）——需要专门说明。

每个笔记的顶部、标题正下方，就是该笔记的 Frontmatter。若在 Obsidian 中以源码模式打开笔记，可以看到它由三根短横线开始、再由三根短横线结束。

每个笔记的 Frontmatter 都极其重要：它不仅为 Obsidian 保存笔记信息，其格式对 Quartz 也有严格要求。

## 通用结构
我们建议在源码模式下编辑 Frontmatter。
```
---
title: Title
tags:
  - tag1
  - tag2
  - tag3
socialImage: embedHeaders/techname_header.gif
socialDescription: 《雨世界》身法之一
---
```

title 会显示在页面顶部，也会显示在页面左侧的目录树中。tags 把性质相近的笔记相互关联。social image 是在 Discord 等平台上分享时显示的预览图（非常重要！**永远不要删除这个字段，若不需要预览图就留空**），description 则是预览图下方的文字（目前统一保持为 "One of the moves in Rain World 3"）。

当你新增一张*头部*（header）gif 时，请务必不仅放进 `content/Files`，还要放进 `quartz/static/embedHeaders`，因为 `socialImage` 字段会去那里查找。


## 别名
我们尽量让笔记名与页面标题使用某个身法最"学术"的名称。但社区往往并不使用这个名称，这会让搜索变得麻烦。若你想给某个身法添加别名，请参照 [[turnflip]] 等笔记顶部的写法。

```
<div class="hidden-alts">
name1
name2
</div>
```

这里写入的内容在站点上不可见，但只要有人在搜索框里搜索它，就会显示该笔记。注意 div 闭合后要留一个空行，否则会影响到下方的头部图片。
