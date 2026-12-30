---
title: 任务栏挪到左边，宽度直接翻了三倍多
date: 2026-12-30 16:10:00
tags:
  - Windows
  - 任务栏
  - 注册表
  - 踩坑
categories:
  - 记录
cover: /img/windows-taskbar-left-wide/taskbar-left-wide-crop.png
top_img: /img/windows-taskbar-left-wide/taskbar-left-wide-crop.png
---

事情是这样的：我一直习惯把任务栏放左边，最近升级完之后发现它变得特别宽，粗看了一眼，宽度顶得上过去三条。忍了两天我给它挪回底部，好了，一切正常。这就很可疑了——同一条任务栏，横着放没事，竖着放就发疯，我第一反应是微软又在哪个 Insider 构建里塞了坨屎山。

后来在我自己的机器上量了一下，发现这事怨不着新版本，是我自己一个老设置埋的雷。

![GlomLevel=1 时的左侧任务栏，160px 宽](/img/windows-taskbar-left-wide/taskbar-left-wide-crop.png)

宽度这个东西肉眼说不准，但 Windows 给了个很直接的办法：任务栏本质是一个叫 `Shell_TrayWnd` 的窗口，拿 Win32 的 `GetWindowRect` 一问就知道它的实际边界。我这台机器屏幕是 1536×864，100% 缩放，量下来横放时任务栏是 `0,816 → 1536,864`，高 48 像素，很正常；挪到左边变成 `0,0 → 160,864`，宽 160 像素。我的屏幕宽度就这么被吃掉十分之一，确实是宽。

那 48 和 160 差在哪？差在按钮上有没有文字。翻注册表（`HKCU:\Software\Microsoft\Windows\CurrentVersion\Explorer\Advanced`）看到 `TaskbarGlomLevel = 1`，对应设置页里那句「任务栏已满时才合并」。这个模式下每个按钮都会带上窗口标题，比如「排查任务栏变宽问题」这种十几个字的标题，按钮就得撑到那么宽。横着放的时候，这点宽度摊在 1536 像素的长边上毫无存在感；一旦竖过来，整条任务栏的宽度被迫对齐最长的标题。问题不在「放左边」，在「放左边之后，带标题的按钮把宽度上限顶出来了」。

![改成始终合并之后，48px 纯图标](/img/windows-taskbar-left-wide/taskbar-left-narrow-crop.png)

修法就一行注册表的事：

```powershell
Set-ItemProperty 'HKCU:\Software\Microsoft\Windows\CurrentVersion\Explorer\Advanced' -Name TaskbarGlomLevel -Type DWord -Value 0
Stop-Process -Name explorer -Force
```

`0` 是「始终合并，隐藏标签」，explorer 重启后按钮变回纯图标，再量一次 `Shell_TrayWnd`，`0,0 → 48,864`，跟底部时完全一致的粗细。不想碰注册表的话，设置 → 个性化 → 任务栏 → 任务栏行为，把「合并任务栏按钮并隐藏标签」改成「始终」，效果相同。

排查过程中倒是撞见一个更有意思的事：网上所有老教程教任务栏位置，写的都是 `TaskbarLocationLeft`、`TaskbarAl` 这类键值，我照着往 `TaskbarLocationLeft` 里写了 1，重启 explorer，纹丝不动。这版 26300 上真正生效的键是 `TaskbarLocation`，我拿 0、1、2 挨个试了一遍，每次重启后量窗口位置，对出来是 0=左、1=上、2=右、3=下。设置界面里点的其实就是这个键。老键没删、还躺在注册表里，只是不干活了，这种「键还在但换了主人」的迁移，也算微软惯例艺能。

顺带说下代价：`TaskbarGlomLevel` 是全局的，改成「始终合并」之后，底部任务栏也看不到窗口标题了。想要「底部带标题 + 左侧窄条」两头占是占不了的，同一个开关掰不到两边。我现在是彻底习惯纯图标了，标题要看 Alt+Tab 里也有。

所以复盘一下，这事的全貌是：新版把任务栏挪回左侧的支持（还带回了可拖动），而「满时才合并」这种带标题按钮的老行为在竖排下没有做好宽度约束，两边一撞就出现了「左侧巨宽」的观感。要骂微软可以骂半句——竖排放宽按钮这件事确实该有个上限；但另一半确实是我这种从旧系统一路带上来的设置养出来的坑。如果你也是任务栏一放左边就变宽，别折腾第三方工具，先看那个 GlomLevel。
