---
title: 滑行
tags:
  - fundamentals
  - intended
  - slide
  - move
  - initiator
  - vanilla
socialImage: embedHeaders/slide_header.gif
socialDescription: 《雨世界》身法之一
---
<div class="hidden-alts">
dash
</div>

![[slide_header.gif]]
## 描述
大致同时按下向下键、前进方向与跳跃键即可滑行；跳跃键可以稍晚按下，但不能提前。若全程按住前进方向，这段动画会持续 17 刻，期间存在多个可以接续其他动作的窗口。

## 备注
在第 3 刻按跳跃键，可以进入[[slideinstantpounce|瞬时滑跳]]或[[slideinstantspin|瞬时回弹]]的窗口。

在第 14 至 16 刻按跳跃键，可以进入[[slidepounce|滑行前扑]]或[[slidespin|滑行回弹]]的窗口。

在第 11 至 16 刻向后投掷武器类物品，可以把滑行延展为[[extendedslide|超级滑行]]。

在第 11 至 16 刻向前投掷物品，可以[[slidethrow|滑行投掷]]。

在滑行接触墙面的瞬间按跳跃键，可以做出[[slideparkour|滑行跑酷]]。

滑行开头的 3 刻之后，蛞蝓猫会暂时离地；因此此时若松开跳跃键，已有的[[jumpstore|跳跃能量]]就会丢失；若继续按住跳跃键，则会因为把跳跃能量消耗掉而导致该动作失败。

如果滑行经过一个竖直隧道的入口，可以用轻点向下键的方式把动量转为向下进入隧道。时机正确时，进洞后起跳能给蛞蝓猫 8 点[[jumpstore|跳跃能量]]。

同样地，如果滑行进入一个位于地面高度的水平隧道入口，时机恰当的跳跃也能给蛞蝓猫 8 点[[jumpstore|跳跃能量]]。

也可以从趴下状态起手滑行：先输入上方向、前进与跳跃恰好 1 刻，再切换为向下、前进与跳跃。这样能让滑行保留趴下姿势下的[[runstore|跑步能量存储]]与[[turnstore|急转能量存储]]等状态。

滑行使用 bellySlide 动画与[[rollcounter|翻滚计数器]]变量；由于跳跃输入有 1 刻延迟，它们会在滑行的第 2 刻才被应用。

## 前置动作
[[run|奔跑]]、[[stand|站立]]、[[rollslide|翻滚接滑行]]

## 可实现
[[slidethrow|滑行投掷]]

## 可接续至
 [[extendedslide|超级滑行]]、[[slideinstantspin|瞬时回弹]]、[[slideinstantpounce|瞬时滑跳]]、[[slidepounce|滑行前扑]]、[[slidespin|滑行回弹]]、[[slideparkour|滑行跑酷]]

___
# 动图
## 趴下变式
![[slide_crouch.gif]]
## 合集
![[slide_0.gif]]
![[slide_1.gif]]
![[slide_2.gif]]
![[slide_3.gif]]
![[slide_4.gif]]
![[slide_5.gif]]
![[slide_6.gif]]
![[slide_7.gif]]
![[slide_8.gif]]
![[slide_9.gif]]