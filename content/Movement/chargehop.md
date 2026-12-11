---
title: 蓄力前扑
tags:
  - fundamentals
  - intended
  - move
  - variant
  - vanilla
socialImage: embedHeaders/chargehop_header.gif
socialDescription: 《雨世界》身法之一
---
<div class="hidden-alts">
pounce
chargepounce
superjump
</div>

![[chargehop_header.gif]]
## 描述
趴下时按住跳跃键至少 20 刻，蛞蝓猫会弓起背部，并且在松开跳跃键之前，水平方向输入会受到限制。随后蛞蝓猫会以比普通跳跃更长的弧线向前跃出，从而越过更远的缺口。

## 备注
游戏通过 superLaunchJump 这个变量来判断玩家能否执行前扑：趴下并按住跳跃键时，该变量每刻加 1，最高到 20。该动作不使用固定的弧线，因此从起跳的最开始就按住前进方向键，对最大化位移距离非常重要。当 superLaunchJump 的值为 11 或更高时，可以安全地按住任意水平方向输入，因为游戏只在松开跳跃键之后才开始读取输入。过早松开跳跃键只会让你原地做一次小跳；在 11 刻之前按住任意方向输入，或在 11 刻之后按住任意竖直方向输入，都会让 superLaunchJump 每刻减 1，所以只要数值低于 11，时机正确时也能一边蓄力一边移动，不过由于速度极慢，这样做通常毫无意义。

与所有[[hoptype|小跳类]]动作一样，可以在空中按上方向键来[[airorient|调整空中姿态]]，让蛞蝓猫进入站立状态。这样可以接出[[ledgepullup|边缘上爬]]或[[polebounce|杆跳（横杆）]]，有助于完成某些远距离跳跃。

## 前置动作


## 可实现
[[airorient|空中定向]]

## 可接续至
[[chargehopcoyote|蓄力高跳]]、[[momentumhop|预输入跳存储动量]]

___
# 动图
## 合集
![[chargehop_0.gif]]
![[chargehop_1.gif]]
![[chargehop_2.gif]]
![[chargehop_3.gif]]
![[chargehop_4.gif]]
![[chargehop_5.gif]]
![[chargehop_6.gif]]
![[chargehop_7.gif]]
![[chargehop_8.gif]]
![[chargehop_9.gif]]