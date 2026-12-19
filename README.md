# 国服卫月插件库

在卫月设置的「实验性功能」中，将以下地址添加到自定义插件仓库，点击加号并保存。

```text
https://raw.githubusercontent.com/ConralNoy/DalamudPlugins/main/repo.json
```

打开插件安装器，刷新后搜索「青魔法图鉴」。如果之前通过开发插件路径加载过同名插件，请先停用开发版，以免重复加载。

## 青魔法图鉴 · BlueBook

适配国服 Dalamud API 15。按青魔法书编号收录 001～124，显示当前角色的收集进度、学习地点、目标和方法。窗口打开时自动刷新，未能读取的项目显示为未知。

| 指令 | 用途 |
| --- | --- |
| `/bluebook` | 打开或关闭窗口 |
| `/bluebook 未学习` | 筛选尚未学会的技能 |
| `/bluebook 已学习` | 筛选已学会的技能 |
| `/bluebook 092` | 查询指定编号 |
| `/bluebook 天狼星灯塔` | 按地点搜索 |

插件在本地读取角色状态，不上传进度。已做离线界面与数据映射测试，真实角色的学习状态尚待游戏内验证。

[版本与下载](https://github.com/ConralNoy/DalamudPlugins/releases) · [学习资料](https://thewakingsands.github.io/blue-mage/) · [青魔法清单](https://eorzea-weather.com/zh/blue-mage)
