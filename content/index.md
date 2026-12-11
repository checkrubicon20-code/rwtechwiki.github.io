---
title: 欢迎！
socialImage: embedHeaders/home_header.gif
socialDescription: 《雨世界》维基之一
---
这里是《雨世界》各种技术（tech）的综合整理与讲解，目前涵盖身法，之后还会加入漏洞利用、策略与攻略！（大量内容仍在施工中）

# [开始入门](slide.md)


## 维基结构
本维基用 TPS（每秒刻数）来描述大多数身法所需的输入操作。
《雨世界》同时存在图形帧率与物理刻率；物理刻率要稳定得多，通常固定为 40 TPS，但在某些情况下会发生变化（例如靠近回响时）；而未作限制的图形帧率则可能每秒浮动几百帧。文中凡涉及之处都会明确写出 FPS。
注意：刻率取自 `RainWorldGame.framesPerSecond`；虽然该变量名为 "framesPerSecond"，但为避免与图形帧率混淆，本维基统一使用"每秒刻数"或"刻"。

输入说明的格式为
```
[输入]~[按住刻数]
```
其中输入的含义是
```
F(forwards aka direction scug is facing)
B(backwards aka opposite of direction sucg is facing)
R(right)
L(left)
D(down)
U(up)
J(jump)
T(throw)
G(grab)
M(map)
```
例如
```
FDJ~2
F~10
```
表示滑行输入：向下 + 前进 + 跳跃按住 2 刻，随后前进按住 10 刻。

