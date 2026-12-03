# JEI Commands Wiki

为 JEI 添加快捷命令，直接在游戏内打开配方、用途与 JEED 效果描述界面。作者：B站@小逸檬。许可证：MIT。

## 支持版本

| 版本线 | 加载器 | 仓库分支 |
|---|---|---|
| 1.20.1 | Forge | [`1.20.1`](https://github.com/XioYim/JEI_Commands/tree/1.20.1) |
| 1.21.1 | NeoForge | [`1.21.1`](https://github.com/XioYim/JEI_Commands/tree/1.21.1) |

## 安装

1. 安装对应版本的 Forge / NeoForge。
2. 安装 JEI（客户端必需；JEI 19.76 起还需 `mezz_config`）。
3. 将本模组 jar 放入客户端 `mods` 目录；需要效果描述页时另装 JEED。
4. 服务端按需安装：服务端只负责命令注册与权威状态，JEI 为客户端侧依赖。

## 快速开始

| 命令 | 作用 |
|---|---|
| `/jeiitemr minecraft:diamond` | 打开物品配方（R）页 |
| `/jeiitemu minecraft:diamond` | 打开物品用途（U）页 |
| `/jeiiteme minecraft:teleport` | 打开 JEED 效果描述页 |

可与 `/tellraw` 点击点击事件配合，例如：

```
tellraw @a [{"text":"查看钻石来源","clickEvent":{"action":"run_command","value":"/jeiitemr minecraft:diamond"}}]
```

## 文档

- [指令一览](https://github.com/XioYim/JEI_Commands/wiki/指令一览) — 全量命令、权限与参数，以源码为准。
- [功能联动手册](https://github.com/XioYim/JEI_Commands/wiki/功能联动手册) — 功能规则、子系统对照、各版本线状态与跨模组契约。
- [通用对接手册](https://github.com/XioYim/JEI_Commands/wiki/通用对接手册) — 服务端↔客户端协议、KubeJS、JEED、铁魔法、Healthy Diets 对接与排障。

## 约定

所有文档以源码为准。指令注册、协议包数、lang 键数变更时必须同步更新对应页面。权限等级按原版 OP 等级：`[全员]` = 任意玩家，`[OP2]` = OP 2 级；纯客户端命令在本地执行，无权限概念。
