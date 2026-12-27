---
title: 小米互联 AI server 内存泄露实录：排查过程与开源复刻平替方案
date: 2026-12-27 15:10:00
tags: [小米, HyperConnect, Windows, 开源, 内存泄露]
categories: 记录
---

最近发现电脑上的小米互联（小米互联服务 / HyperConnect）常驻了一个 AI server 进程，内存会持续增长不回落。这篇帖子完整记录我这次排查它的过程：组件定位、内存实测数据、官方修复现状，以及我最终的解决方案——改用第三方开源复刻实现，文末把它们一并罗列出来，供同样被这个问题困扰的朋友参考。

---

## 1. 问题现象

电脑端小米互联（Windows 版）装完后，任务管理器里会出现一组 `MI` 开头的进程。其中 AI 相关的常驻进程内存只涨不跌：开机时几百 MB，用一段时间后涨到数 GB，且**没有官方配置项可以关掉它**。搜索了一圈，也没找到小米官方关于这个问题的修复公告或补丁——官方客户端闭源，社区也没人能给它打补丁。

## 2. 组件定位：AI server 到底是哪个进程

先摸清官方互联在系统里的部署结构。服务本体和 AI 组件是分开装的：

```
C:\Program Files\MI\HyperConnect\2.0.6.644\   ← 互联主程序（Electron UI + 原生服务）
C:\Program Files\MI\AIService\2.3.0.677\      ← AI server 组件（本次问题主角）
C:\ProgramData\MI\                             ← 运行数据与日志（Lyra / DistClipboard / XiaoaiAgent 等）
```

用 CIM 查服务详情：

```powershell
Get-CimInstance Win32_Service -Filter "Name='micont_service'"
```

```
Name      : micont_service
Display   : XiaoMi Continuity Service
State     : Running (StartMode Auto)
Account   : LocalSystem
PathName  : "C:\Program Files\MI\HyperConnect\2.0.6.644\resources\native-interconnect\win32\micont_service.exe" --model=0
```

`AIService` 目录里的关键文件暴露了它的真实体量：

| 文件 | 作用 |
| --- | --- |
| `AIService.exe` | SYSTEM 权限的调度 stub（常驻仅约 2MB） |
| `AIBroker.exe` | **AI 常驻代理**，加载推理运行时，内存增长的主角 |
| `MiAIHost.exe` | 按需拉起的推理宿主 |
| `MiLLM.dll` / `MiLLMSystem.dll` | 本地 LLM 推理 |
| `sd_inference.dll` | Stable Diffusion 图像推理 |
| `openvino*.dll` 系列 | Intel OpenVINO GenAI 运行时 |

也就是说，为了互联里那几个 AI 跨设备能力（AI 对话框里同步手机通知、传照片之类），小米在电脑上塞了一整套本地推理栈，而 `AIBroker.exe` 就是它的常驻代理。另外注意：**这组进程没有注册任何自启动项**（Run 键、计划任务里都搜不到），由服务/互联 UI 按需拉起——所以有时候你在任务管理器里看不到它，打开一次互联它就回来了。

## 3. 内存实测

监控方法很简单：每 60 秒采样一次目标进程的工作集（WS）和私有内存（PM），追加写 CSV。脚本核心如下（完整脚本见文末仓库链接）：

```powershell
$pattern = '(?i)^(AIService|AIBroker|MiAIHost|micont_service|hyperConnect)'
while ($sw.Elapsed.TotalSeconds -lt $DurationSec) {
  Get-Process | Where-Object { $_.ProcessName -match $pattern } | ForEach-Object {
    '{0},{1},{2},{3},{4}' -f (Get-Date -Format 'yyyy-MM-dd HH:mm:ss'), $_.Id, $_.ProcessName,
      [math]::Round($_.WorkingSet64/1MB,1), [math]::Round($_.PrivateMemorySize64/1MB,1)
  } | Add-Content mem_log.csv
  Start-Sleep -Seconds 60
}
```

实测环境：HyperConnect `2.0.6.644` + AIService `2.3.0.677`，Windows 11 Pro，物理内存 15.7 GB。14:58:49 打开互联 UI 拉起全家桶后开始记录，AIBroker 的完整曲线如下：

| 时间 | AIBroker 私有内存（PM） | 阶段 |
| --- | --- | --- |
| 14:58:44 | 41.8 MB | 空闲常驻：进程已存活 18.7 分钟，互联 UI 未打开 |
| 14:59:44 | 672.4 MB | 打开互联 UI 后约 1 分钟 |
| 15:00:45 | 899.6 MB | UI 打开后 2 分钟 |
| 15:01:45 | **6688.1 MB** | UI 打开后 3 分钟，1 分钟内 +5.8 GB |
| 15:02:45 | **7164.5 MB** | UI 打开后 4 分钟，仍在增长 |
| 15:03:30 左右 | **8778.2 MB** | 手动读数（终止观测前） |
| 结束进程后 | 41.7 MB | 服务立刻重拉的新实例，回到空闲基线 |

监控期间的其余进程全部稳定：`hyperConnect`（UI，7 个进程）私有内存合计约 0.6 GB、`AIService`（SYSTEM 调度 stub）2.2 MB、`micont_service` 18 MB——**增长全部来自 AIBroker**。系统侧：15:02 时整机可用物理内存仅剩 **0.2 GB**，其余应用被大量换出页面文件，机器已经接近不可用。

结论很清晰：

- **空闲基线 42 MB**：AIBroker 在互联 UI 未打开时只是个轻量常驻代理（被杀重拉后同样是 41.7 MB，两次基线一致）；
- **打开互联 UI 是爆发的扳机**：UI 起来后 5 分钟内 42 MB → 8.8 GB（约 210 倍），最快时 1 分钟 +5.8 GB；
- **增长不回落**：观测期内没有任何平台或回收迹象；因物理内存耗尽（剩 0.2 GB）为保护系统主动终止了观测，未能确认它最终是否封顶——但无论机制是「本地模型一次性加载后常驻不释放」还是「无界泄露」，对用户的实际影响就是那 8 GB+ 被占住再也不回来；
- **普通权限杀不掉**：`taskkill /F` 与 `Stop-Process` 均报「拒绝访问」（进程属主是当前用户，但完整性级别更高），必须 UAC 提权结束；且结束后 `micont_service` **秒级重拉新实例**，所以「结束进程」只能止血，重新打开互联又会重演一遍。

## 4. 官方修复现状

截至本文发布（2026-12-27）：

- 小米官方无任何关于该问题的公告、补丁或配置开关；
- 互联服务版本 `2.0.6.644` / AIService `2.3.0.677` 仍随新装机默认部署；
- 临时缓解只有**以管理员权限**结束 `AIBroker.exe` 进程（普通权限报「拒绝访问」），且服务会立刻重拉新实例（回到约 42 MB 基线），治标不治本。

## 5. 我的解决方案：改用第三方开源复刻

既然官方栈绕不开，思路就换成：**协议既然已经被社区逆向，用第三方独立实现来替代官方客户端**——它们没有 AI server 这个组件，泄露问题天然不存在。

这里要先澄清一个概念：这些项目不是给官方客户端「打补丁」，而是把小米 HyperConnect / Lyra 协议**独立重写**了一遍，直接与 HyperOS 手机的原生「小米互传 / 妙享桌面 / 跨设备剪贴板」能力通信，手机端**不需要安装任何伴侣 App，也不需要 ADB**。

### 5.1 方案罗列

| 项目 | 平台 | 协议/许可证 | 功能覆盖 | 活跃度 |
| --- | --- | --- | --- | --- |
| [CakeAL/mi-connect-lite](https://github.com/CakeAL/mi-connect-lite) | Windows 11 / macOS 14+ | Rust，MIT | 小米互传、跨设备剪贴板、通知同步、妙享桌面（投屏 + 应用独立窗口 + 键鼠）、手机相机 | v0.3.0，持续更新 |
| [YunZiA/xiaomi-interconnect](https://github.com/YunZiA/xiaomi-interconnect) | Linux / Windows / macOS | Rust + GPUI，AGPL-3.0 | 双向剪贴板（文本/富文本/图片，Wi-Fi 断时 BLE 兜底）、小米互传、通知流转、妙享投屏、响铃查找、设备状态感知 | 持续更新 |
| [noah0932 的 Linux 移植](https://blog.noah0932.top/posts/HyperConnect-Linux) | Linux | Rust 从零重写守护进程 | 小米互传、跨设备剪贴板、妙享桌面 | 博客记录 |

三个项目全部是**独立原创实现，不含任何小米专有二进制**；通信全部走局域网直连（mDNS / KCP / TCP），不经云服务器中转。

**功能覆盖最全的是 mi-connect-lite**，也是我最终选择的方案。资源占用对比（README 自测数据）非常直观：安装体积 **12.4 MB**（官方 617.2 MB）、空闲内存 **约 22 MB**（官方约 600 MB）——差的这一大截，基本就是官方那套 AI 推理栈和相关服务。

### 5.2 安装记录（Windows）

mi-connect-lite 在 GitHub Releases 提供绿色版，安装就是「下载 → 校验 → 解压」三步：

```bash
# 1. 下载 v0.3.0 Windows x64 包与校验文件
curl -LO https://github.com/CakeAL/mi-connect-lite/releases/download/v0.3.0/MiConnectLite-0.3.0-windows-x86_64.zip
curl -LO https://github.com/CakeAL/mi-connect-lite/releases/download/v0.3.0/SHA256SUMS.txt

# 2. 校验 SHA256（与 SHA256SUMS.txt 中 x86_64 条目比对）
sha256sum MiConnectLite-0.3.0-windows-x86_64.zip
# 023279a238d350054aabf2605df9c0a245a9330da19295e8c2155ee88b8a2b16

# 3. 解压即用（单文件 MiConnectLite.exe，约 24.7MB）
unzip MiConnectLite-0.3.0-windows-x86_64.zip -d "$LOCALAPPDATA/Programs/MiConnectLite"
```

**重要注意事项：mi-connect-lite 与官方客户端不能同时常驻**——两者会抢 mDNS 发现/端口，README 明确要求运行前先退出官方「小米互联服务」。我的用法是：平时继续用官方（毕竟功能更全、和手机侧联动更深），AIBroker 内存涨到难受时，退出官方互联、切 mi-connect-lite 顶班；它目前还在 v0.3 早期阶段（剪贴板暂只支持短文本、Windows ARM64 构建为实验性），完整替代官方还需要观察。

## 6. 结语

- 官方 AI server 的内存问题实测确实存在，且没有官方修复渠道；
- 第三方开源复刻是当前最干净的出路：协议已通、功能可用、资源占用低一个数量级；
- 保守策略是「官方为主、复刻顶班」，激进策略是直接全量切复刻——取决于你对妙享桌面完整度的依赖程度。

监控脚本完整逻辑已内嵌上文第 3 节，原始 CSV 采样数据较长就不整篇贴出了，需要的话评论区喊我。

如果你也被这个问题困扰，欢迎在评论区交流你的实测数据。
