# Duckov 三角洲击杀反馈（Kill Feedback）

《逃离鸭科夫》(Escape from Duckov) 的击杀音效模组，Steam 创意工坊 [3595527414](https://steamcommunity.com/sharedfiles/filedetails/?id=3595527414) 的归档。

> 本模组为游戏加入三角洲行动的击杀音效。图标参考大规模战场击杀场景使用 AI 设计，音效为作者在靶场亲自录制。

## 当前状态：仅有工坊页面记录，无源码 / 无产物

本仓库目前**没有可编译的 C# 源码，也没有 DLL**——作者工作区里未保存这个模组的源码或编译产物，Steam 创意工坊的下载内容也没有落到本地。

仓库先建立占位，用于：

1. 记录该模组的存在、功能与工坊链接
2. 保存工坊预览图（`assets/`）
3. 等源码 / DLL 找回后再补上

## 如果你有源码或 DLL

把编译产物放到 `KillFeedback/` 目录，结构参考其他 Mod：

```
KillFeedback/
├── KillFeedback.dll
├── info.ini
└── preview.png
```

`info.ini` 示例：

```ini
name = KillFeedback
displayName = 三角洲击杀反馈
description = 加入三角洲行动击杀音效
publishedFileId = 3595527414
```

## 相关项目

- [xvrsl/duckov_modding](https://github.com/xvrsl/duckov_modding) — 模组加载与开发约定
- 作者另有音效模组框架 [DuckovCustomSounds](https://github.com/Guducat/DuckovCustomSounds-private)（`CustomHitAndKillSounds` 模块），但那是另一套实现，**不是**本工坊项的源码

## 许可

待源码确认后补充。当前页面内容仅为事实记录。
