<h1 align="center">AI 用量计 · CodexMeter</h1>

<p align="center"><strong>简体中文</strong>　·　<a href="README.en.md">English</a></p>

<p align="center">在 Mac 和 Windows 上查看 AI 额度、Token 趋势和多台电脑的用量。</p>

<p align="center">
  <a href="https://github.com/xiedingan315-svg/CodexMeter-Releases/releases/download/v2.28.1/CodexMeter-2.28.1-macOS.pkg"><strong>macOS 安装包</strong></a>　·　<a href="https://github.com/xiedingan315-svg/CodexMeter-Releases/releases/download/v2.28.1/CodexMeter-2.28.1-Windows-Setup.exe"><strong>Windows 安装程序</strong></a>
</p>
<p align="center">
  ZIP 版　<a href="https://github.com/xiedingan315-svg/CodexMeter-Releases/releases/download/v2.28.1/CodexMeter-2.28.1-macOS.zip">macOS</a>　·　<a href="https://github.com/xiedingan315-svg/CodexMeter-Releases/releases/download/v2.28.1/CodexMeter-2.28.1-Windows-x64.zip">Windows x64</a>　·　<a href="https://github.com/xiedingan315-svg/CodexMeter-Releases/releases/download/v2.28.1/CodexMeter-2.28.1-Windows-ARM64.zip">Windows ARM64</a>
</p>

<picture>
  <source media="(prefers-color-scheme: dark)" srcset="media/v2.26.0/desktop-dark.png">
  <img alt="Codex 小号和中号桌面卡片，显示周额度、今日 Token、每日限额与实时趋势" src="media/v2.26.0/desktop.png" width="100%">
</picture>

<p align="center"><a href="https://github.com/xiedingan315-svg/CodexMeter-Releases/releases/tag/v2.28.1">2.28.1 更新说明</a>　·　<a href="https://github.com/xiedingan315-svg/CodexMeter-Releases/releases/download/v2.28.1/QuotaReader-1.3.0.zip">可选浏览器扩展</a>　·　<a href="https://github.com/xiedingan315-svg/CodexMeter-Releases/releases">历史版本</a></p>

## 第一次使用

1. **安装用量计。** macOS 14 及以上双击打开 PKG 安装包，在「应用程序」中打开「Codex 用量计 2」。Windows 运行安装程序，它会自动选择 x64 或 ARM64 版。安装后从开始菜单打开。
2. **也可以直接解压使用。** 如选 ZIP 版，Mac 请把应用移到「应用程序」，Windows 请完整解压后运行 `CodexMeter.exe`。保留原文件名以便更新。
3. **选择平台。** 可以多选，先选的平台会作为首页。只用 Codex 就勾选 Codex。之后点「用量概览」顶部的平台名称即可切换。

**已有用户**　在「设置 → 通用 → 软件更新」检查更新。原有配对、历史记录和提醒设置会保留。若仍在使用 2.12，请先手动升级一次。

**Mac 小组件一片空白？** 更新到 2.28.1 并打开用量计。新版会检查升级后残留的旧扩展，重新注册当前小组件并请求刷新。原有卡片可保留在桌面上。

![在 25 个平台中选择常用服务，首次勾选的服务将作为首页](media/v2.27.0/platforms.png)

## 哪台电脑用了最多额度？

在「用量概览」里按设备或分组查看 Token 占比和额度估算。点「添加设备」生成配对码，在同一 Codex 账号的另一台电脑上输入即可。要找出用量高峰，可切换实时、今天、7 天或 30 天。

<picture>
  <source media="(prefers-color-scheme: dark)" srcset="media/v2.26.0/overview-dark.png">
  <img alt="五台演示设备的用量排行、占比分布和最近 30 分钟的趋势" src="media/v2.26.0/overview.png" width="100%">
</picture>

**周额度剩余**来自账号读数，**本机周消耗**根据 Token 占比估算。查看项目明细、小时用量或导出 CSV，请打开「用量分析 → 本机」。

## 消息和调用分别有多少？

在「用量分析 → 调用分析」切换消息、模型调用和插件调用。可以看全部设备、一个分组或一台电脑，也可以看最近 7 天、30 天或自定日期。要汇总其他设备，请在每台电脑的「设置 → 通用 → 跨设备共享」中开启「共享调用趋势」并保存。

消息按本地日志中的用户发送记录统计，模型调用按响应 ID 去重。一条消息可能触发多次调用。日志覆盖范围、统计起点和时区会影响结果，数字可能与账号分析页不同。

<picture>
  <source media="(prefers-color-scheme: dark)" srcset="media/v2.28.0/trends-dark.png">
  <img alt="三台示例设备近七天的模型调用，按使用端分类" src="media/v2.28.0/trends.png" width="100%">
</picture>

Antigravity 的用量可单独查看。如需跨设备汇总，请在同一设置页打开「共享 Antigravity 用量」。

## 查看模型指纹

在「指纹检测」里选模型，快速检测用 3 道题，多轮复核用 9 道题。自动检测会使用所选服务的额度，Gemini 可通过已登录的 Antigravity 命令行 `agy` 检测。也可以粘贴已有回答，在本机生成报告。报告展示回答特征的相似性，仅供参考。

<picture>
  <source media="(prefers-color-scheme: dark)" srcset="media/v2.28.0/detector-dark.png">
  <img alt="指纹检测的模型选择、快速检测和多轮复核" src="media/v2.28.0/detector.png" width="100%">
</picture>

## 设置启动与提醒

在「设置 → 通用」里选择是否登录时自动启动。Mac 还可以独立授权「保持后台活动」，让系统在应用退出后定期刷新本机用量和 Codex 小组件。两项默认关闭。

新安装的每日限额默认为周额度的 5%，周额度剩余 40%、30%、20%、10%、5% 时分别提醒。打开「限额与预警」可修改。若版本检查、下载或重启安装失败，可在「软件更新」中导出最近 200 条更新日志。

<picture>
  <source media="(prefers-color-scheme: dark)" srcset="media/v2.28.0/settings-dark.png">
  <img alt="通用设置中的启动选项、限额提醒和更新日志" src="media/v2.28.0/settings.png" width="100%">
</picture>

## 系统小组件

**首页用量**跟随当前平台和账号。**固定订阅**始终显示指定账号，可在「设置 → 多平台用量 → 订阅」中切换。两种小组件都提供小、中、大三种尺寸。用量计运行时更新本地数据，具体刷新时间由系统决定。

**macOS 14 及以上**　将用量计放入「应用程序」并打开。右键点击桌面，选择「编辑小组件」，搜索「用量计」。系统小组件已包含在 Mac 下载包中。

<picture>
  <source media="(prefers-color-scheme: dark)" srcset="media/v2.26.0/mac-widgets-dark.png">
  <img alt="macOS 三种尺寸的用量计小组件示例" src="media/v2.26.0/mac-widgets.png" width="100%">
</picture>

**Windows 11 22H2 及以上 · 测试版**　需要在 Win + W 面板查看用量时，可另装与主程序架构一致的扩展。安装后在面板中添加「首页用量」或「固定订阅」。原有桌面卡片无需安装扩展。

[小组件 x64 预览包](https://github.com/xiedingan315-svg/CodexMeter-Releases/releases/download/v2.28.1/CodexMeter-Widgets-2.28.1-Windows-x64-preview.zip) · [小组件 ARM64 预览包](https://github.com/xiedingan315-svg/CodexMeter-Releases/releases/download/v2.28.1/CodexMeter-Widgets-2.28.1-Windows-ARM64-preview.zip)

预览扩展尚未签名，未在 Windows 真机验证，仅供测试。需要 [Windows App Runtime 1.8](https://learn.microsoft.com/en-us/windows/apps/windows-app-sdk/downloads-archive#windows-app-sdk-18) 和管理员权限，安装会影响本机所有用户。请先阅读包内的「小组件安装说明.txt」。

![Windows 11 小组件模拟预览，使用 Codex 和 Gemini 示例数据](media/v2.26.0/windows-widgets.png)

## 把常用订阅放到桌面

打开「设置 → 多平台用量 → 订阅」，点对应账号的「管理」，勾选「桌面卡片」，选择尺寸并保存。最多可放六张，拖动调整位置，点击右上角箭头回到用量计。应用退出后卡片随之关闭。

- **小号**显示平台、账号别名和主要指标。只有余额或积分的平台直接显示原单位。
- **中号**增加趋势图。Codex 显示本机近 30 分钟的用量，其他平台显示最近 7 天有记录的用量。

![六张桌面卡片分别显示额度、余额、用量和每日限额](media/v2.26.0/subscriptions.png)

## 25 个平台如何获取数据

| 平台 | 用量记录与额度来源 |
| --- | --- |
| Codex | 本机记录、账号额度和已配对设备。支持 5 小时及周额度。 |
| Claude Code、GitHub Copilot | 读取本机 CLI 记录。Claude Code 可启用状态栏接入，Copilot 可读取支持的额度缓存。 |
| Gemini、Antigravity CLI | 从本机 CLI 记录统计用量。Gemini 模型额度需另行连接，网页版可单独添加。 |
| OpenCode、Hermes Agent | 读取本机记录，按实际计费服务关联已有订阅。 |
| DeepSeek Harness、ZCode | 读取本机记录。查询账户余额或套餐额度需要相应的访问密钥。 |
| WorkBuddy、Cursor、TRAE | 读取可用的本机记录。Cursor 可导入官方 CSV，TRAE 国际版支持已有的 Tokscale 用量缓存。 |
| 豆包 | 连接豆包或豆包工作的用量页，或手动填写。 |
| Kimi Code、Qwen Code | 读取 CLI 记录。Kimi 可连接会员额度，Qwen 可关联实际计费账号。 |
| Qoder、CodeBuddy、Cline、OpenClaw | 从本机日志、任务或数据库中读取已有的 Token 计数。OpenClaw 暂不读取压缩事件。 |
| MiniMax M Plan、GLM Coding Plan、OpenRouter | 连接官方接口或官网用量页。MiniMax 与 GLM 支持选择国内站或国际站，OpenRouter 显示美元余额。 |
| Windsurf、Kiro、百炼 Coding Plan | 通过浏览器扩展读取官网可识别的额度、积分或请求次数。 |

除内置 Codex 外，订阅都支持导入最近 30 天的 CSV。表格需包含日期和 Token 总数，如 `日期,Token 合计`。同一天的记录取已有合计和导入合计中的较大值。积分、请求次数和金额保留原单位。

<details>
<summary>如何从官网用量页同步额度？</summary>

1. 下载并解压 [QuotaReader 1.3.0](https://github.com/xiedingan315-svg/CodexMeter-Releases/releases/download/v2.28.1/QuotaReader-1.3.0.zip)。在支持 Manifest V3 的 Chromium 浏览器扩展管理页，开启开发者模式，加载解压后的 `QuotaReader` 文件夹。
2. 在用量计中将该订阅的「剩余额度」设为「浏览器自动查询」，保存后点「连接用量页」。
3. 登录官方用量页，打开扩展，核对要同步的数字和单位。粘贴连接码后开启同步，保留此标签页。切换账号前先断开连接。

扩展约每 5 分钟检查一次，浏览器休眠可能延迟更新。用量页没有显示或无法识别的数据可手动录入。仅使用本机统计时无需安装扩展。

</details>

## 数据与许可

- Codex 之外，仅 Antigravity 支持按需共享用量统计，默认关闭。其他平台的记录保存在本机。会话内容和工具参数不参与设备同步。
- 请从本仓库的 [Releases](https://github.com/xiedingan315-svg/CodexMeter-Releases/releases) 下载。macOS 应用使用本地签名，PKG 未签名，均未公证。Windows 应用与安装程序未签名。系统可能提示安全警告。
- 项目自有内容采用 [MITNC-1.0](LICENSE)，第三方组件和图标适用各自的[许可声明](THIRD-PARTY-NOTICES.txt)。此仓库用于发布应用和使用说明。

_以上示例均使用模拟数据。Windows 11 系统小组件为模拟预览。_
