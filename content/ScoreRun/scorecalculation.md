---
title: 得分计算
tags:
  - score
  - spoilers
socialImage: 
socialDescription: 《雨世界》身法之一
---
在[[huntermode|得分流程]]结束时，玩家的得分按以下公式计算：

```
Final Score = (1 + Passages) * {  
    (1*Food) + (10*Survives) + ((-3)*Deaths) + ((-3)*Quits) + ((-1)*Minutes) + 
    KillScore + ((100)*(Delivered Payload?) + ((40)*(Helped Pebbles?)) + ((300)*(Ascended?))
}
```

简化来说：先把大括号内的所有内容相加，再乘以"1 加上本次流程中获得的通道数量"。公式中的每一项解释如下。

- [[passages|通道（Passages）]]：玩家在本次流程中取得的通道数量。
- 食物（Food）：玩家在本次流程中吃下的食物总量。
- 存活（Survives）：玩家在本次流程中成功完成的雨循环数量。
- 死亡（Deaths）：玩家在本次流程中死亡的次数。
- 退出（Quits）：玩家在本次流程中退出游戏的次数。
- 分钟（Minutes）：总游戏时长（以分钟计，不含菜单）。
- [[pointstable|击杀分（KillScore）]]：本次流程中通过击杀生物获得的总分。
- [[hunterobjectives|送达货物？]]：若玩家把绿色神经元交给了望月（Looks to the Moon），取值为 1，否则为 0。
- [[hunterobjectives|帮助了卵石？]]：若玩家向五卵石（Five Pebbles）展示了绿色神经元，取值为 1，否则为 0。
- [[hunterobjectives|已飞升？]]：若玩家成功进入虚空海并飞升，取值为 1，否则为 0。

总之，击杀生物、进食、存活雨循环、取得通道与完成剧情目标都会提高玩家得分，而死亡、退出游戏与耗时过长则会降低得分。
