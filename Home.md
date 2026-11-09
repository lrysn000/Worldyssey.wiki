# Worldyssey Wiki
Worldyssey 是一款 3D 网格推箱子解谜游戏：每一关由最多四个季节世界叠在一起，目标箱子在所有世界同步存在，墙和传送箱子只属于某一个世界。玩家借助成对的传送箱子在世界之间穿梭，把箱子推到终点。

这里记录游戏的规则设计和主要系统的实现思路。项目概况、操作和运行方法见仓库 [README](https://github.com/lrysn000/Worldyssey)。

<img width="1300" height="800" alt="mainMenu" src="https://github.com/user-attachments/assets/ff8689f1-4dec-4fd7-ad5d-d85683639900" />

![Worldyssey 春夏秋冬四季世界](https://raw.githubusercontent.com/wiki/lrysn000/Worldyssey/Media/hero.png)

## 目录

| 页面 | 内容 |
| --- | --- |
| [[玩法规则]] | 多世界推箱子的完整规则：映射、独有墙、传送、伙伴跟随、冲突、计步 |
| [[架构总览]] | 分层结构、程序集划分、各层职责和依赖方向 |
| [[规则层与数据流]] | 无状态规则入口、状态与事件、一步操作从按键到动画的完整路径 |
| [[撤销与存档]] | 整体快照撤销、个人最佳、线性解锁、存档的容错 |
| [[可解性检查]] | 编辑器里判断关卡能否通关的搜索算法与局面合并 |
| [[关卡编辑器与工具链]] | 游戏内关卡编辑器，以及生成场景、UI、内容的编辑器工具 |
| [[表现层]] | 截图式传送转场、伙伴合成、季节世界、风格化渲染 |

## 关卡选择

![关卡选择界面](https://raw.githubusercontent.com/wiki/lrysn000/Worldyssey/Media/level-select.png)

## 数字

- 12 个正式关卡，分 6 章
- Core 规则层为独立程序集，250 余个 EditMode 单元测试
- 70 余个编辑器工具脚本，场景和资源全部由工具生成
