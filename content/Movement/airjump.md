---
title: 空中跳跃
tags:
  - fundamentals
  - intended
  - movetype
  - vanilla
socialImage:
socialDescription: 《雨世界》身法之一
---
## 描述
当蛞蝓猫并非通过跳跃键离地时，在离开地面后的 4 刻（tick）内按下跳跃键即可起跳。[[walljumptype|蹬墙跳类型]]也有对应的窗口：在离开[[wallslide|墙面滑行]]状态后的 14 刻之内，蛞蝓猫仍然可以[[jump|跳跃]]。

## 备注
代码中负责判定这一机制的两个变量是 canJump 与 canWallJump。接触地面或墙面时，它们分别会被设为 5 和 15，并在之后每刻递减 1。只要它们的值仍大于 1（因为跳跃键按下后要过 1 刻才会触发跳跃），蛞蝓猫就能正常起跳。成功跳跃时，它们会被置为 0。

## 变体
[[coyotewalljump|蹬墙土狼跳]]、[[coyotejump|土狼跳]]、[[crawlturnjump|爬转跳]]、[[extendedslideairjump|超级滑行空中跳]]、[[throwdoublewalljump|投掷双蹬墙跳]]、[[extendedcoyotejump|超级滑行土狼跳]]、[[flippolemomentumjump|后空翻撑杆跳]]、[[groundeddoublewalljump|地面起手双蹬墙跳]]、[[jumppolemomentumjump|跳跃出杆跳（竖杆）]]、[[momentumwallhop|动量蹬墙小跳]]、[[poleboostpolemomentumjump|爬杆加速出杆跳（竖杆）]]、[[polecoyotejump|杆上土狼跳]]、[[polemomentumjump|出杆跳（竖杆）]]、[[slidepolemomentumjump|滑行出杆跳（竖杆）]]

___
# 动图
## 合集
![[airjump_0.gif]]
![[airjump_1.gif]]
![[airjump_2.gif]]
![[airjump_3.gif]]
![[airjump_4.gif]]
![[airjump_5.gif]]
![[airjump_6.gif]]
![[airjump_7.gif]]
![[airjump_8.gif]]
![[airjump_9.gif]]