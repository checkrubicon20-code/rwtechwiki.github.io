---
title: 跳跃能量（JS）
tags:
  - unintended
  - storage
  - move
  - vanilla
socialImage:
socialDescription: 《雨世界》身法之一
---
<div class="hidden-alts">
jumpstorage
js
</div>
## 描述
jump-boost 是游戏代码中的一个数值：在某些动作开始时，它依据跳跃键被按住的时间来决定高度。对大多数动作而言，蛞蝓猫离地时它会被设成一个非零值，随后只要跳跃键仍被按住，每一帧都会被"兑现"为向上的速度。

有些动作会让蛞蝓猫带着速度离地，却不会给 jump-boost 赋值。因此，提前把 jump-boost 储存起来，就能显著提升这些动作的高度。

只要做一个会设置 jump-boost、但随后并不离地的动作，就能储存 jump-boost 值，也就是跳跃能量。

## 备注


## 前置动作
[[hopcancel|小跳取消]]、[[jumpcancel|跳跃取消]]、[[slidetunnelentry|滑行入洞]]

## 可实现
[[jumpstoredboost|跳跃能量加成]]

## 可接续至


___
# 动图
## 合集
![[jumpstore_0.gif]]
![[jumpstore_1.gif]]
![[jumpstore_2.gif]]
![[jumpstore_3.gif]]
![[jumpstore_4.gif]]
![[jumpstore_5.gif]]
![[jumpstore_6.gif]]
![[jumpstore_7.gif]]
![[jumpstore_8.gif]]
![[jumpstore_9.gif]]