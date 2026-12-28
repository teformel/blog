---
title: 小米互联 5 分钟吃掉 8.8 GB 内存：一次完整实测和我的开源平替
date: 2026-12-27 15:45:00
tags:
  - 小米
  - HyperConnect
  - Windows
  - 开源
  - 内存泄露
categories:
  - 记录
cover: /img/xiaomi-interconnect-ai-leak/memory-growth-chart.png
top_img: /img/xiaomi-interconnect-ai-leak/memory-growth-chart.png
---

15.7 GB 内存的笔记本，打开小米互联 5 分钟后系统只剩 0.2 GB 可用。罪魁祸首是个叫 `AIBroker.exe` 的后台进程，私有内存曲线从 41.8 MB 一路飙到 8.8 GB，中间没有任何平台期。

我每 60 秒采样一次，数据如实贴在下面。

![AIBroker 内存增长曲线](/img/xiaomi-interconnect-ai-leak/memory-growth-chart.png)

最终我换成了一个开源复刻项目，剪贴板双向同步照常工作，运行内存 94.5 MB。这篇讲三件事：内存是谁吃的、涨得多快、以及替代方案怎么跑通。

## 搞清楚 8 GB 归谁

官方小米互联在系统里不是一个进程，是两套东西。互联主程序在 `C:\Program Files\MI\HyperConnect\2.0.6.644\`，AI 组件单独装在 `C:\Program Files\MI\AIService\2.3.0.677\`。问题出在后者。

查服务真身用这条命令：

```powershell
Get-CimInstance Win32_Service -Filter "Name='micont_service'"
```

返回的 `PathName` 指向 HyperConnect 下的 `micont_service.exe`。而 AIService 目录里的文件暴露了它的真实体量：

| 文件 | 作用 |
|------|------|
| `AIService.exe` | SYSTEM 权限调度 stub，常驻 2.2 MB |
| `AIBroker.exe` | AI 常驻代理，加载推理运行时，本文主角 |
| `MiAIHost.exe` | 按需拉起的推理宿主 |
| `MiLLM.dll` / `MiLLMSystem.dll` | 本地 LLM 推理 |
| `sd_inference.dll` | Stable Diffusion 图像推理 |
| `openvino*.dll` 系列 | Intel OpenVINO GenAI 运行时 |

为了互联里几个 AI 跨设备能力（AI 对话框同步手机通知、传照片），小米在电脑上放了一整套本地推理栈。

有个细节：这组进程没有注册任何自启动项。Run 键和计划任务翻了个遍都没有。它们由服务和互联 UI 按需拉起——任务管理器里看不到它，打开一次互联它就回来了。所以这个问题容易被当成偶发。

## 采样数据

方法不复杂：写个脚本每 60 秒采样一次目标进程的工作集（WS）和私有内存（PM），追加写 CSV。核心循环如下：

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

环境：HyperConnect `2.0.6.644` + AIService `2.3.0.677`，Windows 11 Pro，物理内存 15.7 GB。

14:58:49 打开互联 UI，之后 AIBroker 的私有内存：

| 时间 | PM | 阶段 |
|------|-----|------|
| 14:58:44 | 41.8 MB | 空闲常驻，进程已存活 18.7 分钟 |
| 14:59:44 | 672.4 MB | UI 打开后约 1 分钟 |
| 15:00:45 | 899.6 MB | UI 打开后 2 分钟 |
| 15:01:45 | 6688.1 MB | UI 打开后 3 分钟，1 分钟 +5.8 GB |
| 15:02:45 | 7164.5 MB | UI 打开后 4 分钟，仍在涨 |
| 15:03:30 | 8778.2 MB | 手动读数，终止观测 |
| 杀进程后 | 41.7 MB | 服务重拉的新实例，回到基线 |

同期对照组全部稳定：`hyperConnect` UI 7 个进程合计约 0.6 GB，`AIService` 2.2 MB，`micont_service` 18 MB。增长全部来自 AIBroker。

原始采样 44 行未删，作为附件发布：[mem_log_20261227.csv](/files/mem_log_20261227.csv)。列依次为：采样时间、进程 ID、进程名、工作集 WS（MB）、私有内存 PM（MB）、进程存活分钟数、句柄数、线程数。`n/a` 表示 SYSTEM 进程启动时间读不到。

两个基线数字说明这不是启动预热：UI 未打开时空闲 41.8 MB（进程已存活 18.7 分钟），强制结束后服务重拉的新实例也是 41.7 MB。8.8 GB 全部由「打开互联 UI」这个动作触发。

我原以为它涨到某个高度会封顶，比如模型一次性加载完就停下。没有。观测期内没有任何平台期或回收迹象，涨速最快时 1 分钟 +5.8 GB。到 15.7 GB 物理内存只剩 0.2 GB 时我停手了，所以它能不能封顶我没有答案。能确认的是：这 8 GB+ 一旦涨上去就不会回来。

## 杀不掉的进程

内存吃紧时当然想结束它。`taskkill /F` 报「拒绝访问」，`Stop-Process` 同样报错。进程属主是当前用户，但完整性级别更高，必须 UAC 提权才能动。

提权结束后，`micont_service` 秒级重拉了一个新实例，回到 41.7 MB。所以「结束进程」只能止血——下一次打开互联，同样的增长会再来一遍。

截至 2026-12-27 发文，没有公告、没有补丁、没有配置开关能关掉这套 AI 组件。临时缓解只有提权杀这一条路。

## 不修官方，换掉官方

官方客户端闭源，社区打不了补丁。但 HyperConnect / Lyra 协议已经被社区逆向出来，有人把互联能力独立重写了。这类复刻项目不含小米专有二进制，直接与 HyperOS 手机的原生「小米互传 / 妙享桌面 / 跨设备剪贴板」通信，手机端不装任何伴侣 App，也不需要 ADB。复刻实现里没有 AI server 这个组件，泄露问题从根上不存在。

目前活跃的开源替代：

| 项目 | 平台 | 许可证 | 功能覆盖 |
|------|------|--------|----------|
| [CakeAL/mi-connect-lite](https://github.com/CakeAL/mi-connect-lite) | Win 11 / macOS 14+ | MIT | 互传、剪贴板、通知同步、妙享桌面（投屏+独立窗口+键鼠）、相机 |
| [YunZiA/xiaomi-interconnect](https://github.com/YunZiA/xiaomi-interconnect) | Linux / Win / macOS | AGPL-3.0 | 双向剪贴板（Wi-Fi/BLE）、互传、通知流转、投屏、响铃查找 |

另外还有 [noah0932 把 HyperConnect 从零移植到了 Linux](https://blog.noah0932.top/posts/HyperConnect-Linux)，说明协议层面被啃下来的不止一家。

资源占用的差距一张图说明问题：

![资源对比](/img/xiaomi-interconnect-ai-leak/resource-comparison.png)

mi-connect-lite 安装体积 12.4 MB（官方 617.2 MB），空闲内存约 22 MB（官方约 600 MB）。我选它做主力方案，理由是功能覆盖最全加上 MIT 许可证。

## 实际跑通 MiConnectLite 的流程

它提供 GitHub Releases 绿色版，下载、校验、解压三步：

```bash
curl -LO https://github.com/CakeAL/mi-connect-lite/releases/download/v0.3.0/MiConnectLite-0.3.0-windows-x86_64.zip
curl -LO https://github.com/CakeAL/mi-connect-lite/releases/download/v0.3.0/SHA256SUMS.txt

sha256sum MiConnectLite-0.3.0-windows-x86_64.zip
# 023279a238d350054aabf2605df9c0a245a9330da19295e8c2155ee88b8a2b16

unzip MiConnectLite-0.3.0-windows-x86_64.zip -d "$LOCALAPPDATA/Programs/MiConnectLite"
```

解压出来只有一个 24.7 MB 的 `MiConnectLite.exe`。连接实测全流程：

1. 先退出官方互联。结束 UI 进程，管理员权限停掉 `micont_service` 服务。复刻版和官方会抢 mDNS 发现和端口，这步不能省。
2. 启动 MiConnectLite，日志确认绑定 UDP 5353 无冲突。
3. 手机亮屏、打开互传开关后约 49 秒，日志出现「发现 1 台附近设备」——mDNS 找到了。
4. 配对全程没弹配对码。小米账号互信，同账号设备直接建立连接，日志写的是「设备已连接：CCB56B5B（同账号）」。
5. 剪贴板双向实测通过：电脑复制文本，手机长按粘贴成功；手机复制两个字，电脑剪贴板实时收到。

运行时内存 94.5 MB，其中还挂着 mDNS、互传接收服务和剪贴板同步链路。

日常切换命令：用官方时，退出 MiConnectLite 然后管理员 `sc start micont_service`；用复刻时，停掉官方服务再启动 MiConnectLite。

## 什么时候还得回去用官方

说完好话也要讲边界：

- mi-connect-lite 还在 v0.3 早期，剪贴板暂只支持短文本（3072 字节以内），图片和超长文本按需拉取尚未完善
- Windows ARM64 构建是实验性的，没做过完整端到端验收
- 部分 HyperOS 3 机型（如小米 13）的独立剪贴板同步待复测
- 官方独占的 AI 跨设备能力（AI 对话框里同步通知、传照片）复刻版没有。这是设计使然：少了推理栈，也就少了那 8 GB

我的用法是官方为主、复刻顶班。平时功能全的时候用官方；AIBroker 涨到难受、或者干脆不需要 AI 能力的日子，切复刻。等 mi-connect-lite 过了 1.0，这个平衡大概会反过来。

两个项目的仓库都在持续更新。如果你也被这个问题困扰，欢迎评论区贴你的实测数据——尤其是有没有人观察到它最终能封顶。
