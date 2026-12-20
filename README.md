# phrolova · 国服卫月插件库

| 插件 | 名称 | 打开指令 |
| --- | --- | --- |
| <img src="icons/BlueBook.png" width="64" alt="蓝金魔法书"> | 青魔法图鉴 | `/bluebook` |
| <img src="icons/SGuide.png" width="64" alt="红金狩猎兽首"> | S 怪触发手册 | `/sguide` |
| <img src="icons/PhroGames.png" width="64" alt="phro-games"> | phro-games | `/i-ching` |

在卫月设置的「实验性功能」中，将以下地址添加到自定义插件仓库，点击加号并保存。

```text
https://raw.githubusercontent.com/ConralNoy/DalamudPlugins/main/repo.json
```

打开插件安装器，刷新后搜索「青魔法图鉴」或「S 怪触发手册」。如果之前通过开发插件路径加载过同名插件，请先停用开发版，以免重复加载。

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

## S 怪触发手册 · SGuide

适配国服 Dalamud API 15。收录 2.0～7.0 的 47 只常规 S 和 3 只特殊 SS，支持按版本、怪名、地图和触发方式查询，可收藏并复制条件。

| 指令 | 用途 |
| --- | --- |
| `/sguide` | 打开或关闭手册 |
| `/sguide 7.0` | 查看指定版本 |
| `/sguide 红玉海` | 查询地图 |
| `/sguide SS` | 查看特殊恶名精英 |
| `/sguide 收藏` | 打开收藏列表 |

本手册供离线查询，不追踪刷新冷却和击杀进度。已通过离线界面测试，尚未在游戏内实测。

[狩猎资料](https://ff14.huijiwiki.com/wiki/怪物狩猎) · [S 怪触发指南](https://ff14.huijiwiki.com/wiki/用户笔记:S级恶名精英狩猎与触发指南)
