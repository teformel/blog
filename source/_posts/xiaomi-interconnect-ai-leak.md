---
title: 小米互联 5 分钟吃掉 8.8 GB 内存：一次完整实测和我的开源平替
date: 2026-12-27 15:45:00
tags: [小米, HyperConnect, Windows, 开源, 内存泄露]
categories: 记录
---

15.7 GB 内存的笔记本，打开小米互联 5 分钟后，一个叫 `AIBroker.exe` 的后台进程占掉 8.8 GB，整个系统只剩 0.2 GB 可用，其他应用全被挤进页面文件。

这不是夸张，是我今天在自己机器上每 60 秒采样一次记下来的曲线。这篇文章讲清楚三件事：这个内存是谁吃的、它涨得多快、以及我为什么最终换用了一个把小米 HyperConnect 协议独立重写的开源项目。换完之后实测剪贴板双向同步正常，运行内存 94.5 MB，只有官方全家桶的零头。

## 任务管理器里那 8 GB 是谁：AIBroker.exe

先说结论：官方小米互联（HyperConnect）在系统里不是一个进程，是两套东西。互联主程序装在 `C:\Program Files\MI\HyperConnect\2.0.6.644\`，AI 组件单独装在 `C:\Program Files\MI\AIService\2.3.0.677\`，后者就是问题源头。

用这条命令能查到服务的真身：

```powershell
Get-CimInstance Win32_Service -Filter "Name='micont_service'"
```

```text
Name      : micont_service
Display   : XiaoMi Continuity Service
State     : Running (StartMode Auto)
Account   : LocalSystem
PathName  : "C:\Program Files\MI\HyperConnect\2.0.6.644\resources\native-interconnect\win32\micont_service.exe" --model=0
```

`AIService` 目录里的文件暴露了它的真实体量：

| 文件 | 作用 |
| --- | --- |
| `AIService.exe` | SYSTEM 权限的调度 stub，常驻仅 2.2 MB |
| `AIBroker.exe` | AI 常驻代理，加载推理运行时，本文的问题主角 |
| `MiAIHost.exe` | 按需拉起的推理宿主 |
| `MiLLM.dll` / `MiLLMSystem.dll` | 本地 LLM 推理 |
| `sd_inference.dll` | Stable Diffusion 图像推理 |
| `openvino*.dll` 系列 | Intel OpenVINO GenAI 运行时 |

也就是说，为了互联里那几个 AI 跨设备能力（AI 对话框里同步手机通知、传照片这类），小米在你电脑上放了一整套本地推理栈。

排查时有个细节值得单独说：这组进程没有注册任何自启动项，我把 Run 键和计划任务翻了个遍都没有。它们由服务和互联 UI 按需拉起，所以你有时在任务管理器里看不到它，打开一次互联它就回来了。这也解释了为什么这个问题容易被当成「偶发」。

## 实测：42 MB 到 8.8 GB 只用了 5 分钟

方法不复杂：写个脚本，每 60 秒采样一次目标进程的工作集（WS）和私有内存（PM），追加写 CSV。核心逻辑如下：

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

环境：HyperConnect `2.0.6.644` + AIService `2.3.0.677`，Windows 11 Pro，物理内存 15.7 GB。14:58:49 打开互联 UI，AIBroker 的曲线如下：

| 时间 | AIBroker 私有内存（PM） | 阶段 |
| --- | --- | --- |
| 14:58:44 | 41.8 MB | 空闲常驻，进程已存活 18.7 分钟，UI 未打开 |
| 14:59:44 | 672.4 MB | 打开互联 UI 后约 1 分钟 |
| 15:00:45 | 899.6 MB | UI 打开后 2 分钟 |
| 15:01:45 | 6688.1 MB | UI 打开后 3 分钟，1 分钟内 +5.8 GB |
| 15:02:45 | 7164.5 MB | UI 打开后 4 分钟，仍在增长 |
| 15:03:30 左右 | 8778.2 MB | 手动读数，终止观测前 |
| 结束进程后 | 41.7 MB | 服务立刻重拉的新实例，回到基线 |

同期对照组全部稳定：`hyperConnect` UI 的 7 个进程合计约 0.6 GB，`AIService` 2.2 MB，`micont_service` 18 MB。增长全部来自 AIBroker。

原始采样共 44 行，一行未删，作为附件随帖发布：[mem_log_20261227.csv](/files/mem_log_20261227.csv)。列含义依次为：采样时间、进程 ID、进程名、工作集 WS（MB）、私有内存 PM（MB）、进程存活分钟数、句柄数、线程数；`n/a` 表示 SYSTEM 进程的启动时间读不到。监控在我终止观测时停止，之后的两次手动读数（8778.2 MB 和重拉后的 41.7 MB）没经过采样脚本，只在上面表格里。

两个基线数字说明这不是启动预热：UI 未打开时空闲 41.8 MB（当时进程已存活 18.7 分钟），被我强制结束后服务重拉的新实例也是 41.7 MB。也就是说 8.8 GB 全部是「打开互联 UI」这个动作触发的。

我原以为它涨到某个高度会封顶，比如把模型一次性加载完就停下。没有。观测期内没有任何平台期或回收迹象，涨速最快时 1 分钟 +5.8 GB。到 15.7 GB 物理内存只剩 0.2 GB 时我停手了，所以它最终能不能封顶我没有答案；能确认的是，这 8 GB+ 一旦涨上去就不会回来。

## 杀不掉的进程，和官方的沉默

内存吃紧时我当然想直接结束它，然后踩了今天第二个坑：`taskkill /F` 和 `Stop-Process` 都报「拒绝访问」。进程属主就是当前用户，但完整性级别更高，普通权限动不了，必须 UAC 提权。

提权结束之后，`micont_service` 秒级重拉了一个新实例，回到 41.7 MB 基线。所以「结束进程」只能止血：内存立刻释放，但你下一次打开互联，同样的增长会再来一遍。

至于官方：截至本文发布（2026-12-27），没有公告、没有补丁、没有配置开关能关掉这套 AI 组件。临时缓解只有提权杀进程这一条路。

## 解法：不修官方，换掉官方

官方客户端闭源，社区没人能给它打补丁。但另一条路是通的：HyperConnect / Lyra 协议已经被社区逆向出来，有人把这套互联能力独立重写了。这类复刻项目不含任何小米专有二进制，直接与 HyperOS 手机的原生「小米互传 / 妙享桌面 / 跨设备剪贴板」能力通信，手机端不用装任何伴侣 App，也不用 ADB。复刻实现里没有 AI server 这个组件，泄露问题从根上就不存在。

目前活跃的两个项目：

| 项目 | 平台 | 许可证 | 功能覆盖 |
| --- | --- | --- | --- |
| [CakeAL/mi-connect-lite](https://github.com/CakeAL/mi-connect-lite) | Windows 11 / macOS 14+ | Rust，MIT | 小米互传、跨设备剪贴板、通知同步、妙享桌面（投屏 + 应用独立窗口 + 键鼠）、手机相机 |
| [YunZiA/xiaomi-interconnect](https://github.com/YunZiA/xiaomi-interconnect) | Linux / Windows / macOS | Rust + GPUI，AGPL-3.0 | 双向剪贴板（文本/富文本/图片，Wi-Fi 断时 BLE 兜底）、小米互传、通知流转、妙享投屏、响铃查找 |

另外还有博主 [noah0932 把 HyperConnect 从零移植到了 Linux](https://blog.noah0932.top/posts/HyperConnect-Linux)，说明协议层面被啃下来的不止一家。

资源占用的差距不需要任何形容词：mi-connect-lite 安装体积 12.4 MB（官方 617.2 MB），空闲内存约 22 MB（官方约 600 MB）。我选它做主力方案，理由就是功能覆盖最全加上 MIT 许可证。

## mi-connect-lite 实测：从安装到连上手机

它在 GitHub Releases 提供绿色版，安装就是下载、校验、解压三步：

```bash
curl -LO https://github.com/CakeAL/mi-connect-lite/releases/download/v0.3.0/MiConnectLite-0.3.0-windows-x86_64.zip
curl -LO https://github.com/CakeAL/mi-connect-lite/releases/download/v0.3.0/SHA256SUMS.txt

# 与 SHA256SUMS.txt 中 x86_64 条目比对
sha256sum MiConnectLite-0.3.0-windows-x86_64.zip
# 023279a238d350054aabf2605df9c0a245a9330da19295e8c2155ee88b8a2b16

unzip MiConnectLite-0.3.0-windows-x86_64.zip -d "$LOCALAPPDATA/Programs/MiConnectLite"
```

解压出来只有一个 24.7 MB 的 `MiConnectLite.exe`。连接实测我走完了全流程：

1. 先彻底退出官方互联：结束 UI 进程，管理员权限停掉 `micont_service` 服务。这一步必须做，复刻版和官方会抢 mDNS 发现和端口。
2. 启动 MiConnectLite，日志确认它绑定了 UDP 5353，无冲突。
3. 手机亮屏、打开互传开关后约 49 秒，日志出现「发现 1 台附近设备」，mDNS 找到了手机。
4. 配对全程没弹配对码：小米账号互信，同账号设备直接建立连接，日志里是「设备已连接：CCB56B5B（同账号）」。
5. 剪贴板双向实测通过：电脑复制一段标记文本，手机长按粘贴成功；手机上复制两个字，电脑剪贴板实时收到。

运行时内存 94.5 MB，其中还挂着 mDNS、互传接收服务和剪贴板同步链路。日常切换的命令记在这里：用官方时，退出 MiConnectLite 然后管理员权限 `sc start micont_service`；用复刻时，停掉官方服务再启动 MiConnectLite。

## 已知限制：什么时候你还需要官方

说完好话也得说清楚边界，不然这篇文章就成软文了：

* mi-connect-lite 还在 v0.3 早期，剪贴板暂只支持短文本（3072 字节以内），图片和超长文本要按需拉取且尚未完善；
* Windows ARM64 构建是实验性的，没做过完整端到端验收；
* 部分 HyperOS 3 机型（如小米 13）的独立剪贴板同步待复测；
* 官方独占的 AI 跨设备能力（AI 对话框里同步通知、传照片）复刻版没有，这是设计使然：你少的就是那套推理栈，也就少了那 8 GB。

我的用法是官方为主、复刻顶班：平时功能全的时候用官方，AIBroker 内存涨到难受、或者干脆不需要 AI 能力的日子，切复刻。等 mi-connect-lite 过了 1.0，这个平衡大概会反过来。

两个项目的仓库都在持续更新，如果你也被这个问题困扰，欢迎在评论区贴你的实测数据，尤其是有没有人观察到它最终封顶。
