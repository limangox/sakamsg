<h1 align="center">SAKAMSG · v2.0.0</h1>

<p align="center">
  <a href="https://github.com/limangox/sakamsg/releases"><img alt="Version 2.0.0" src="https://img.shields.io/badge/version-2.0.0-8246af"></a>
  <img alt="Code Remake" src="https://img.shields.io/badge/edition-Code%20Remake-db719d">
  <img alt="Windows x64" src="https://img.shields.io/badge/Windows-x64-268ccc">
  <img alt="License: EULA" src="https://img.shields.io/badge/license-EULA-yellow">
</p>

<div align="center">
<pre>
███████╗ █████╗ ██╗  ██╗ █████╗ ███╗   ███╗███████╗ ██████╗
██╔════╝██╔══██╗██║ ██╔╝██╔══██╗████╗ ████║██╔════╝██╔════╝
███████╗███████║█████╔╝ ███████║██╔████╔██║███████╗██║  ███╗
╚════██║██╔══██║██╔═██╗ ██╔══██║██║╚██╔╝██║╚════██║██║   ██║
███████║██║  ██║██║  ██╗██║  ██║██║ ╚═╝ ██║███████║╚██████╔╝
╚══════╝╚═╝  ╚═╝╚═╝  ╚═╝╚═╝  ╚═╝╚═╝     ╚═╝╚══════╝ ╚═════╝
</pre>
</div>

<p align="center">
  <strong>保存坂道与 Yodel 消息、已发送信件和坂道博客，随时离线阅读。</strong><br><br>
  努力、感謝、笑顔、うちらは 上り坂46！！ | 幽ฅ´ω`ฅ
</p>

<p align="center">
  <a href="https://github.com/limangox/sakamsg/releases">下载</a> ·
  <a href="README.md">English</a> ·
  <strong>简体中文</strong> ·
  <a href="#阅读器预览">阅读器预览</a> ·
  <a href="https://github.com/limangox/sakamsg/issues">问题反馈</a>
</p>

## 快速开始

从 [Releases](https://github.com/limangox/sakamsg/releases) 下载 Windows x64 压缩包，解压后在 `sakamsg.exe` 所在目录打开 Windows 终端（Windows Terminal）、命令提示符（CMD）或 PowerShell。打包版无需安装 Python。若程序文件名不同，请将下方命令中的文件名替换为实际名称。

### 终端命令格式

Windows Terminal 可以运行 CMD 或 PowerShell，请根据当前使用的 Shell 选择命令格式。

| 终端环境 | 启动及下载示例 | 启动阅读器 |
| --- | --- | --- |
| CMD（包括 Windows Terminal 中的 CMD） | `sakamsg -r "YOUR_REFRESH_TOKEN"` | `sakamsg -reader` |
| PowerShell（包括 Windows Terminal 中的 PowerShell） | `./sakamsg -r "YOUR_REFRESH_TOKEN"` | `./sakamsg -reader` |

CMD 中不要使用 `./sakamsg` 或 `./sakamsg.exe`，否则可能出现“'.' 不是内部或外部命令”的错误。本文后续命令默认采用 CMD 格式；若使用 PowerShell，将命令开头的 `sakamsg` 改为 `./sakamsg` 即可，所有参数保持一致。

**已有本地消息？** 直接运行 `sakamsg -reader`，打开 [本地消息阅读器](http://127.0.0.1:4646/)，无需令牌。列表为空时，在设置中选择原来的 `MSG` 根目录。

**第一次下载？** 把 `YOUR_REFRESH_TOKEN` 换成你自己在对应 App 的 refresh token。下面三条命令依次查询订阅、保存田村真佑的消息、启动阅读器：

**CMD / Windows Terminal（CMD）**

```text
sakamsg -r "YOUR_REFRESH_TOKEN" -q
sakamsg -r "YOUR_REFRESH_TOKEN" -m 田村真佑
sakamsg -reader
```

**PowerShell / Windows Terminal（PowerShell）**

```text
./sakamsg -r "YOUR_REFRESH_TOKEN" -q
./sakamsg -r "YOUR_REFRESH_TOKEN" -m 田村真佑
./sakamsg -reader
```

阅读时保持终端运行，按 `Ctrl+C` 结束服务。分享截图、日志或提交问题前，请先隐藏令牌。

## 选择 App

每次只指定一个 App，不加参数时默认为乃木坂46。成员名使用 App 中的日文写法，姓和名之间不留空格。

| App | 参数 | 消息 | 博客 |
| :--- | :--- | :---: | :---: |
| 乃木坂46 · Nogizaka46 | 默认 | ✓ | ✓ |
| 日向坂46 · Hinatazaka46 | `-hn` | ✓ | ✓ |
| 櫻坂46 · Sakurazaka46 | `-s` | ✓ | ✓ |
| 齋藤飛鳥 · Asuka Saito | `-a` | ✓ | — |
| 山下美月 · Mizuki Yamashita | `-y` | ✓ | — |
| 白石麻衣 · Mai Shiraishi | `-mai` | ✓ | — |
| Yodel | `-ydl` | ✓ | — |

## 消息、信件与图片

| 用途 | CMD 命令 | PowerShell 命令 |
| --- | --- | --- |
| 全部订阅成员 | `sakamsg -r "YOUR_REFRESH_TOKEN"` | `./sakamsg -r "YOUR_REFRESH_TOKEN"` |
| 其他 App 的指定成员 | `sakamsg -hn -r "YOUR_REFRESH_TOKEN" -m 大野愛実` | `./sakamsg -hn -r "YOUR_REFRESH_TOKEN" -m 大野愛実` |
| 已发送信件 | `sakamsg -r "YOUR_REFRESH_TOKEN" -l` | `./sakamsg -r "YOUR_REFRESH_TOKEN" -l` |
| 发给指定成员的信件 | `sakamsg -r "YOUR_REFRESH_TOKEN" -m 田村真佑 -l` | `./sakamsg -r "YOUR_REFRESH_TOKEN" -m 田村真佑 -l` |
| 头像、官方照及来电图片等资源 | `sakamsg -s -r "YOUR_REFRESH_TOKEN" -p` | `./sakamsg -s -r "YOUR_REFRESH_TOKEN" -p` |
| 查询订阅 | `sakamsg -s -r "YOUR_REFRESH_TOKEN" -q` | `./sakamsg -s -r "YOUR_REFRESH_TOKEN" -q` |
| Yodel 组织或入口 | `sakamsg -ydl -r "YOUR_REFRESH_TOKEN" -m "TARGET"` | `./sakamsg -ydl -r "YOUR_REFRESH_TOKEN" -m "TARGET"` |
| Yodel 已发送信件 | `sakamsg -ydl -r "YOUR_REFRESH_TOKEN" -l` | `./sakamsg -ydl -r "YOUR_REFRESH_TOKEN" -l` |
| Yodel 图片资源 | `sakamsg -ydl -r "YOUR_REFRESH_TOKEN" -p` | `./sakamsg -ydl -r "YOUR_REFRESH_TOKEN" -p` |
| Yodel 订阅 | `sakamsg -ydl -r "YOUR_REFRESH_TOKEN" -q` | `./sakamsg -ydl -r "YOUR_REFRESH_TOKEN" -q` |

省略 `-m` 时处理全部适用订阅。指定多位成员时重复使用 `-m`。使用 Yodel 时，把 `TARGET` 换成组织名可处理组织下有权访问的入口；只下载一个入口时，填写入口名。`-q` 和 `-p` 分开执行，不与 `-m` 或 `-l` 组合。

## 时间线起始日期

`-t YYMMDD` 从指定日期的 UTC 零点开始，仅影响时间线消息。历史消息、已发送信件和博客不受影响，也不会删除本地已有文件。

```text
sakamsg -r "YOUR_REFRESH_TOKEN" -m 田村真佑 -m 井上和 -t 260325
sakamsg -r "YOUR_REFRESH_TOKEN" -m 田村真佑 -t 260325 -m 井上和 -t 260401
```

第一条命令让两位成员都从 2026 年 3 月 25 日开始；第二条让田村真佑从 3 月 25 日开始，井上和从 4 月 1 日开始。写在第一个 `-m` 之前的日期是未单独指定日期的成员的默认值。省略 `-m` 可让全部订阅共用日期。

## 本地消息阅读器

```text
sakamsg -reader
sakamsg -reader -update-index
```

第一条命令启动阅读器。你可以搜索正文、按日期跳转、分类浏览图片、视频和语音，以及查看已发送信件。消息按日本时间（UTC+9）显示。成员头像可自定义。设置用户昵称后，成员消息里的 `%%%` 会显示为该昵称。界面支持中文、日文和英文。

第二条命令用于更新索引。例如，已有 2024 至 2026 年的消息，把 2022 至 2024 年的旧文件放进同一成员目录后，执行第二条命令或重启阅读器，再刷新网页即可，无需删除索引。页面直达、浏览器前进与后退、阅读位置恢复仍为试验功能。

## 坂道博客

```text
sakamsg -blog -m 遠藤さくら
sakamsg -blog -hn -m ポカ
sakamsg -blog -s -m 森田ひかる
sakamsg -blog -sc -m 遠藤さくら
```

无需令牌。下载后直接打开团体或成员的 HTML 文件，例如 `BLOG/乃木坂46/乃木坂46.html`。博客使用独立浏览页。

已有完整存档时，加 `-sc` 可跳过旧文章检查，只更新新内容；要补查旧文章和图片，去掉它再运行。首次下载仍会正常保存。乃木坂46 还可尝试 `3期生`、`4期生`、`新4期生`、`5期生`，日向坂46 可使用 `ポカ`，以官网当前列表为准。乃木坂46 官网验证可能导致下载失败。本版不支持欅坂46 博客。

## 存档与故障处理

```text
MSG/
├── 乃木坂46/田村真佑/
│   ├── 140397_20251105-003422.txt
│   ├── 140397_20251105-003422.jpg
│   └── letters/
├── 齋藤飛鳥/
├── yodel/
│   └── ORGANIZATION/CHANNEL/
└── image/
BLOG/
└── 乃木坂46/遠藤さくら/
```

- 请保留原文件名。消息文件名使用 UTC 时间。阅读器支持 TXT、JPG、MP4 和 M4A，消息与信件图片只索引 `.jpg`。
- 每位成员最多同时下载 3 条消息或信件。成员依次处理，切换成员或入口时静默等待 0.5～2 秒。消息及已发送信件均会继续查询后续记录，即使一页未满或本页文件已经全部保存，也会继续检查，直至对应记录列表为空才正常结束。
- 下载中断后，保留成员目录下的 `task.json`，重新执行原命令，程序会检查已有文件并补存仍可访问的内容。任务完成后自动清理任务记录。媒体先写入 `.part` 临时文件，保存失败会静默重试，最终失败才报错。
- **401**：确认 App 与令牌匹配、令牌仍然有效。**429**：稍后重试。查看完整参数可运行 `sakamsg -h`。

## 阅读器预览

**本地消息阅读器** — 点击查看大图。

<table>
  <tr>
    <td align="center" valign="top">
      <strong>乃木坂46</strong><br>
      <a href="https://github.com/user-attachments/assets/59f1de8b-0c99-4d26-bc70-2d04b72ff189"><img src="https://github.com/user-attachments/assets/59f1de8b-0c99-4d26-bc70-2d04b72ff189" width="220" alt="Nogizaka46 home"></a>
    </td>
    <td align="center" valign="top">
      <strong>櫻坂46</strong><br>
      <a href="https://github.com/user-attachments/assets/436c5010-6dcd-4149-9b5f-fab4daebcb51"><img src="https://github.com/user-attachments/assets/436c5010-6dcd-4149-9b5f-fab4daebcb51" width="220" alt="Sakurazaka46 home"></a>
    </td>
    <td align="center" valign="top">
      <strong>日向坂46</strong><br>
      <a href="https://github.com/user-attachments/assets/cbdccd6b-dfe4-47d9-acb7-d195894ca84d"><img src="https://github.com/user-attachments/assets/cbdccd6b-dfe4-47d9-acb7-d195894ca84d" width="220" alt="Hinatazaka46 home"></a>
    </td>
  </tr>
  <tr>
    <td align="center" valign="top">
      <strong>Yodel</strong><br>
      <a href="https://github.com/user-attachments/assets/52754c8f-5844-4354-a3a5-60be0d883bfd"><img src="https://github.com/user-attachments/assets/52754c8f-5844-4354-a3a5-60be0d883bfd" width="220" alt="Yodel home"></a>
    </td>
    <td align="center" valign="top">
      <strong>独立成员 App</strong><br>
      <a href="https://github.com/user-attachments/assets/a29b016e-2cf3-4dc0-ac4a-53b7bc3088f3"><img src="https://github.com/user-attachments/assets/a29b016e-2cf3-4dc0-ac4a-53b7bc3088f3" width="220" alt="Solo Apps home"></a>
    </td>
    <td align="center" valign="top">
      <strong>消息流</strong><br>
      <a href="https://github.com/user-attachments/assets/2bc441e8-045a-4346-9d64-cf6ad0bb74e1"><img src="https://github.com/user-attachments/assets/2bc441e8-045a-4346-9d64-cf6ad0bb74e1" width="220" alt="Message timeline"></a>
    </td>
  </tr>
  <tr>
    <td align="center" valign="top">
      <strong>图片</strong><br>
      <a href="https://github.com/user-attachments/assets/e88648ba-4003-47c8-9a63-aa2f00004e3b"><img src="https://github.com/user-attachments/assets/e88648ba-4003-47c8-9a63-aa2f00004e3b" width="220" alt="Picture gallery"></a>
    </td>
    <td align="center" valign="top">
      <strong>视频</strong><br>
      <a href="https://github.com/user-attachments/assets/a7ccb4a9-7a4f-41d6-8218-acf14e6362b8"><img src="https://github.com/user-attachments/assets/a7ccb4a9-7a4f-41d6-8218-acf14e6362b8" width="220" alt="Video gallery"></a>
    </td>
    <td align="center" valign="top">
      <strong>语音</strong><br>
      <a href="https://github.com/user-attachments/assets/d9fa9c71-3c48-4724-aed7-4150f61d6fa9"><img src="https://github.com/user-attachments/assets/d9fa9c71-3c48-4724-aed7-4150f61d6fa9" width="220" alt="Voice message library"></a>
    </td>
  </tr>
</table>

**博客浏览页**

![本地博客浏览页](/img/blog_aya.jpg)

## 文件命名

| 类型 | 格式 |
| --- | --- |
| 普通成员 | `msg_id_YYYYMMDD-HHMMSS.ext` |
| 公共群组 | `msg_id-group_id-member_id_YYYYMMDD-HHMMSS.ext` |

Yodel 组织本身就是消息入口时，文件可直接保存在组织目录下。

## 支持作者

sakamsg 为非开源项目，本仓库用于提供使用说明和发布版本。

[Buy Me a Coffee](https://www.buymeacoffee.com/limangox) · [爱发电](https://afdian.com/a/limangox)
