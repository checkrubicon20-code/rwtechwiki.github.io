---
title: 翻滚
tags:
  - fundamentals
  - intended
  - roll
  - move
  - vanilla
socialImage: embedHeaders/roll_header.gif
socialDescription: 《雨世界》身法之一
---
![[roll_header.gif]]
## 描述
在某些条件下按住向下键与左/右方向，就能翻滚。一次翻滚可以持续 15 至 60 刻（食用[蘑菇](https://rainworld.miraheze.org/wiki/Mushroom)时可达 140 刻）。翻滚过程中按跳跃键，会产生高度可变的[[rollpounce|翻滚接前扑]]。

## 备注
要起手翻滚，需要满足以下条件：
- 按住[[downdiagonal|下斜向]]
- 当前不在翻滚动画中
- 满足以下任一条件：
	- 速度高于 12
	- 处于[[flip|空翻]]动画中
	- 处于[[slidepounce|滑行前扑]]状态
- 撞到的是地面，而不是墙面或天花板
- allowRoll 变量大于 0
	- 若下方一格为空则会被设为 15，否则每刻减 1
- 同一个下斜向已经按住至少 7 刻（速度高于 24 时减少为 2 刻）

满足以下任一条件时，翻滚就会停止：
- 头部位于身体上方，并且满足以下任一条件：
	- 翻滚已持续超过 15 刻，且没有按住向下键
    - 翻滚已持续超过 30 刻（蘑菇效果可延长至 110 刻）
- 翻滚已持续超过 60 刻（蘑菇效果可延长至 140 刻）
- stopRollingCounter 大于 6。满足以下任一条件时该值每刻加 1，否则会被设为 0：
	- 蛞蝓猫正贴着前方的墙（但若紧邻的前方格有墙、紧邻的上方格为空，且上方前方格没有墙，则不算）
	- 蛞蝓猫没有贴地，且它下方的两格都不实心



翻滚可以爬上 1 格高的地面高度差。

在翻滚的最后一刻有一个窗口，此时按跳跃键可以做出[[rollslide|翻滚接滑行]]，而无需重新按下向下与前进方向。

## 前置动作
[[droproll|落滚]]、[[crawlturnroll|爬转翻滚]]、[[crouchtumble|取消滑行翻滚]]、[[jumptumble|跳跃跌滚]]、[[pounceroll|扑接翻滚]]、[[fliproll|空翻接滚]]

## 可实现
[[rollpickup|翻滚中途拾取]]、[[fastroll|快速翻滚]]

## 可接续至
[[rollslide|翻滚接滑行]]、[[rollpounce|翻滚接前扑]]

___
# 动图
## 合集
![[roll_0.gif]]
![[roll_1.gif]]
![[roll_2.gif]]
![[roll_3.gif]]
![[roll_4.gif]]
![[roll_5.gif]]
![[roll_6.gif]]
![[roll_7.gif]]
![[roll_8.gif]]
![[roll_9.gif]]