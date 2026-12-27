<h1 align="center">CodexMeter · AI Usage Tracker</h1>

<p align="center"><a href="README.md">简体中文</a>　·　<strong>English</strong></p>

<p align="center">Track AI quotas and token usage across your Macs and Windows PCs.</p>

<p align="center">
  <a href="https://github.com/xiedingan315-svg/CodexMeter-Releases/releases/download/v2.27.0/CodexMeter-2.27.0-macOS.zip"><strong>Download for macOS</strong></a>　·　<a href="https://github.com/xiedingan315-svg/CodexMeter-Releases/releases/download/v2.27.0/CodexMeter-2.27.0-Windows-x64.zip"><strong>Windows x64</strong></a>　·　<a href="https://github.com/xiedingan315-svg/CodexMeter-Releases/releases/download/v2.27.0/CodexMeter-2.27.0-Windows-ARM64.zip"><strong>Windows ARM64</strong></a>
</p>

<picture>
  <source media="(prefers-color-scheme: dark)" srcset="media/v2.26.0/desktop-dark.png">
  <img alt="Small and medium Codex widgets showing weekly quota, tokens used today, daily limit progress, and a live usage chart" src="media/v2.26.0/desktop.png" width="100%">
</picture>

<p align="center"><a href="https://github.com/xiedingan315-svg/CodexMeter-Releases/releases/tag/v2.27.0">What’s new in 2.27.0 (Chinese)</a>　·　<a href="https://github.com/xiedingan315-svg/CodexMeter-Releases/releases/download/v2.27.0/QuotaReader-1.3.0.zip">Optional browser extension</a>　·　<a href="https://github.com/xiedingan315-svg/CodexMeter-Releases/releases">All releases</a></p>

## Get started

1. **Download and unzip the app.** The macOS package runs on both Apple silicon and Intel Macs with macOS 14 or later. On Windows, choose x64 for Intel or AMD processors and ARM64 for Arm processors.
2. **Open CodexMeter.** On a Mac, move `Codex 用量计 2.app` to Applications and open it. On Windows, run `CodexMeter.exe` from the extracted folder. Keep the original filename so the updater can find the app.
3. **Pick your platforms.** Choose one or more. The first platform you select becomes your default. To switch platforms or accounts, click the platform name at the top of **Usage Overview** (用量概览).

**Upgrading?** Check for updates under **Settings → General** (设置 → 通用). Your paired devices, history and alerts carry over. If you sync data from a web page, update QuotaReader separately.

![Choose from 25 platforms. The first selection becomes your home view.](media/v2.27.0/platforms.png)

## Which computer uses the most Codex quota?

In **Usage Overview** (用量概览), click **Add Device** (添加设备). Enter the pairing code on another computer signed in to the same Codex account. Compare token shares and estimated quota use by device or group. Switch between live usage, today, 7 days, and 30 days to spot peaks.

<picture>
  <source media="(prefers-color-scheme: dark)" srcset="media/v2.26.0/overview-dark.png">
  <img alt="Usage by device for five sample computers, with a breakdown of token shares and a chart of the last 30 minutes" src="media/v2.26.0/overview.png" width="100%">
</picture>

Codex reports your **remaining weekly quota**. CodexMeter estimates **this computer’s weekly usage** from its share of the tokens used. For project details, hourly totals, or CSV export, go to **Usage Analysis → This Device** (用量分析 → 本机).

## System widgets

**Home Usage** (首页用量) follows the platform and account on your home screen. **Pinned Subscription** (固定订阅) stays on the account you choose in **Settings → Multi-platform Usage → Subscriptions**. Both support small, medium, and large sizes. Keep CodexMeter running to update the local data. The system schedules refreshes.

**macOS 14 or later**　Move CodexMeter to Applications and open it. Right-click the desktop, choose **Edit Widgets**, and search for **用量计**. The Mac download includes the widgets.

<picture>
  <source media="(prefers-color-scheme: dark)" srcset="media/v2.26.0/mac-widgets-dark.png">
  <img alt="Small, medium, and large macOS widgets with sample data" src="media/v2.26.0/mac-widgets.png" width="100%">
</picture>

**Windows 11 22H2 or later · Preview**　To use the Win + W board, install the optional extension for your processor. Add **首页用量** or **固定订阅** from the board. The floating desktop cards work without the extension.

[x64 widget preview](https://github.com/xiedingan315-svg/CodexMeter-Releases/releases/download/v2.27.0/CodexMeter-Widgets-2.27.0-Windows-x64-preview.zip) · [ARM64 widget preview](https://github.com/xiedingan315-svg/CodexMeter-Releases/releases/download/v2.27.0/CodexMeter-Widgets-2.27.0-Windows-ARM64-preview.zip)

The preview is unsigned and has not been verified on a Windows PC. Use it only on a test machine. It requires [Windows App Runtime 1.8](https://learn.microsoft.com/en-us/windows/apps/windows-app-sdk/downloads-archive#windows-app-sdk-18) and administrator access. Installation affects all users of the PC. Read the included 小组件安装说明.txt before installing.

![Simulated Windows 11 widgets showing example Codex and Gemini data](media/v2.26.0/windows-widgets.png)

## Floating desktop cards

Go to **Settings → Multi-platform Usage → Subscriptions** (设置 → 多平台用量 → 订阅). Click **Manage** (管理) next to an account, enable **Desktop Widget** (桌面卡片), choose a size, and save.

- **Small** shows the platform, account alias, and main metric. Balances and credits appear in the provider’s own units.
- **Medium** adds a chart covering the last 30 minutes on this computer for Codex, or the last 7 days of recorded usage for other platforms.

Keep up to six widgets on your desktop. Drag to reposition them, or click the arrow in the upper-right corner to open CodexMeter. The widgets close when you quit the app.

![Six desktop widgets showing remaining quotas, balances, usage trends, and daily limits for different subscriptions](media/v2.26.0/subscriptions.png)

## Usage and quota sources for all 25 platforms

| Platform | Usage and quota sources |
| --- | --- |
| Codex | Local logs, paired devices, and account readings for both 5-hour and weekly limits. |
| Claude Code, GitHub Copilot | Local CLI logs. Claude Code can report quota through its status line. Copilot can use a compatible local CLI quota cache. |
| Gemini, Antigravity CLI | Local CLI logs. Connect Gemini separately for per-model quotas. You can also add the Gemini web app as its own account. |
| OpenCode, Hermes Agent | Local records. Link a subscription from the provider that bills you. |
| DeepSeek Harness, ZCode | Local records. Supply the corresponding API key to check a DeepSeek balance or ZCode plan limits. |
| WorkBuddy, Cursor, TRAE | Available local records. Cursor can import its official CSV export. TRAE International can use an existing Tokscale cache. |
| Doubao (豆包) | Connect the Doubao or Doubao Work (豆包工作) usage page, or enter the figures manually. |
| Kimi Code, Qwen Code | Local CLI usage records. Connect a Kimi membership for plan limits or link Qwen to the account that pays for your calls. |
| Qoder, CodeBuddy, Cline, OpenClaw | Token counts from local logs, task records or databases. The OpenClaw reader skips compressed events. |
| MiniMax M Plan, GLM Coding Plan, OpenRouter | Official API or usage page. Choose the mainland China or international site for MiniMax and GLM. OpenRouter shows your balance in USD. |
| Windsurf, Kiro, Alibaba Cloud Bailian Coding Plan | Connect the provider’s usage page to read supported limits, credits or request counts. |

For any subscription except built-in Codex, you can import up to 30 days of CSV data with a date and a token total, such as `Date,Total Tokens`. The app keeps the larger of the imported and existing totals for each day. Credits, request counts and balances keep their original units.

<details>
<summary>How do I sync quotas from a provider’s usage page?</summary>

1. Download and unzip [QuotaReader 1.3.0](https://github.com/xiedingan315-svg/CodexMeter-Releases/releases/download/v2.27.0/QuotaReader-1.3.0.zip). In a Chromium browser that supports Manifest V3, open the extensions page, enable **Developer mode**, and choose **Load unpacked**. Select the extracted `QuotaReader` folder.
2. In CodexMeter, set **Remaining quota** (剩余额度) to **Automatic browser lookup** (浏览器自动查询) for the subscription. Save, click **Connect usage page** (连接用量页), and copy the connection code.
3. Sign in to the provider’s usage page. Open the extension, check the values and units, paste the code, and click **Start automatic sync** (开启自动同步). Keep the tab open. Disconnect before switching accounts.

The extension checks about every 5 minutes while your browser is awake. You can enter missing or unrecognized values manually. You can skip the extension if you only use local records.

</details>

## Data and licensing

- Usage records for other platforms stay on this computer. Only Codex participates in device sync. CodexMeter tracks usage without forwarding model requests. Available quotas, reset periods, and token details vary by provider.
- Download the app from [Releases](https://github.com/xiedingan315-svg/CodexMeter-Releases/releases). Each package includes a user guide. The macOS build uses an ad hoc signature. The Windows executables do not carry a commercial code-signing certificate.
- This repository hosts downloads and documentation. [MITNC-1.0](LICENSE) covers the project’s own work. Third-party components and icons retain their [original licenses](THIRD-PARTY-NOTICES.txt).

_All screenshots use sample data. The Windows 11 preview uses a simulated layout._
