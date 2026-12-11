---
title: 翻滚计数器（rollCounter）
tags:
  - variable
  - intended
  - vanilla
socialDescription: 《雨世界》身法之一
---
<div class="hidden-alts">
mvcntr
movecounter
rollcntr
</div>

## 描述
rollCounter 是一个变量，它会把蛞蝓猫的动量锁定在某个方向，使所有方向输入都无法影响它。

## 备注
 例外的是抓住杆子、以及按住前进方向做[[wallpounce|蹬墙飞扑]]这类情况。蛞蝓猫仍然会受到[[throwboost|投掷加速]]与实体碰撞的影响。该变量设有 5 秒的保险机制：一旦超过 200 就会被清除；它每刻加 1，并在每次初始动画切换时被应用。在 5 秒保险触发前取消动画只会让它失效，并不会重置；但再次应用时它会被重置。

## 用于
[[slidespin|滑翻]]、[[slide|滑行]]、[[roll|翻滚]]、[[slideinstantspin|滑行瞬间翻转]]

## 可实现
[[concussionclimb|震荡攀爬]]


___
# 动图
## 合集
![[{{title}}_0.gif]]
![[{{title}}_1.gif]]
![[{{title}}_2.gif]]
![[{{title}}_3.gif]]
![[{{title}}_4.gif]]
![[{{title}}_5.gif]]
![[{{title}}_6.gif]]
![[{{title}}_7.gif]]
![[{{title}}_8.gif]]
![[{{title}}_9.gif]]
