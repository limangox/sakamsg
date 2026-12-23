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
  <strong>Save Sakamichi and Yodel messages, sent letters, and Sakamichi blogs. Read them offline.</strong><br>
  <br>
  努力、感謝、笑顔、うちらは 上り坂46！！ | 幽ฅ´ω`ฅ
</p>

<p align="center">
  <a href="https://github.com/limangox/sakamsg/releases">Download</a> ·
  <strong>English</strong> ·
  <a href="README_CN.md">简体中文</a> ·
  <a href="#preview">Reader preview</a> ·
  <a href="https://github.com/limangox/sakamsg/issues">Issues</a>
</p>

## Quick start

Download the Windows x64 build from [Releases](https://github.com/limangox/sakamsg/releases), extract the archive, and open Windows Terminal, Command Prompt (CMD), or PowerShell in the folder containing `sakamsg.exe`. The packaged build does not require Python. If your executable has a different name, substitute it in the examples.

### Terminal command syntax

Windows Terminal can run either CMD or PowerShell. Choose the syntax for your current shell.

| Shell | Download example | Launch the reader |
| --- | --- | --- |
| CMD (including CMD in Windows Terminal) | `sakamsg -r "YOUR_REFRESH_TOKEN"` | `sakamsg -reader` |
| PowerShell (including PowerShell in Windows Terminal) | `./sakamsg -r "YOUR_REFRESH_TOKEN"` | `./sakamsg -reader` |

Do not use `./sakamsg` or `./sakamsg.exe` in CMD, as CMD may report that '.' is not recognized as a command. The remaining examples use CMD syntax by default. In PowerShell, replace the leading `sakamsg` with `./sakamsg` and keep all arguments unchanged.

**Already have a local archive?** Run `sakamsg -reader` and open [the local reader](http://127.0.0.1:4646/). No token is needed. If the list is empty, select your existing `MSG` folder in Settings.

**First download?** Replace `YOUR_REFRESH_TOKEN` with your own refresh token for the selected app. These commands list subscriptions, save one member’s messages, then start the reader:

**CMD / Windows Terminal (CMD)**

```text
sakamsg -r "YOUR_REFRESH_TOKEN" -q
sakamsg -r "YOUR_REFRESH_TOKEN" -m 田村真佑
sakamsg -reader
```

**PowerShell / Windows Terminal (PowerShell)**

```text
./sakamsg -r "YOUR_REFRESH_TOKEN" -q
./sakamsg -r "YOUR_REFRESH_TOKEN" -m 田村真佑
./sakamsg -reader
```

Keep the terminal open while reading. Press `Ctrl+C` to stop the server. Never include your token in screenshots, logs, or issues.

## Choose an app

Use one app flag per command. With no flag, sakamsg uses Nogizaka46. Use the Japanese spelling shown by the app, without spaces between family and given names.

| App | Flag | Messages | Blog |
| :--- | :--- | :---: | :---: |
| 乃木坂46 · Nogizaka46 | Default | ✓ | ✓ |
| 日向坂46 · Hinatazaka46 | `-hn` | ✓ | ✓ |
| 櫻坂46 · Sakurazaka46 | `-s` | ✓ | ✓ |
| 齋藤飛鳥 · Asuka Saito | `-a` | ✓ | — |
| 山下美月 · Mizuki Yamashita | `-y` | ✓ | — |
| 白石麻衣 · Mai Shiraishi | `-mai` | ✓ | — |
| Yodel | `-ydl` | ✓ | — |

## Messages, letters, and images

| Task | CMD command | PowerShell command |
| --- | --- | --- |
| All subscribed members | `sakamsg -r "YOUR_REFRESH_TOKEN"` | `./sakamsg -r "YOUR_REFRESH_TOKEN"` |
| Members in another app | `sakamsg -hn -r "YOUR_REFRESH_TOKEN" -m 大野愛実` | `./sakamsg -hn -r "YOUR_REFRESH_TOKEN" -m 大野愛実` |
| Sent letters | `sakamsg -r "YOUR_REFRESH_TOKEN" -l` | `./sakamsg -r "YOUR_REFRESH_TOKEN" -l` |
| Letters to one member | `sakamsg -r "YOUR_REFRESH_TOKEN" -m 田村真佑 -l` | `./sakamsg -r "YOUR_REFRESH_TOKEN" -m 田村真佑 -l` |
| Profile and call images | `sakamsg -s -r "YOUR_REFRESH_TOKEN" -p` | `./sakamsg -s -r "YOUR_REFRESH_TOKEN" -p` |
| Subscriptions | `sakamsg -s -r "YOUR_REFRESH_TOKEN" -q` | `./sakamsg -s -r "YOUR_REFRESH_TOKEN" -q` |
| Yodel organization or channel | `sakamsg -ydl -r "YOUR_REFRESH_TOKEN" -m "TARGET"` | `./sakamsg -ydl -r "YOUR_REFRESH_TOKEN" -m "TARGET"` |
| Yodel sent letters | `sakamsg -ydl -r "YOUR_REFRESH_TOKEN" -l` | `./sakamsg -ydl -r "YOUR_REFRESH_TOKEN" -l` |
| Yodel images | `sakamsg -ydl -r "YOUR_REFRESH_TOKEN" -p` | `./sakamsg -ydl -r "YOUR_REFRESH_TOKEN" -p` |
| Yodel subscriptions | `sakamsg -ydl -r "YOUR_REFRESH_TOKEN" -q` | `./sakamsg -ydl -r "YOUR_REFRESH_TOKEN" -q` |

Omit `-m` to process all applicable subscriptions. Repeat it to select multiple members. For Yodel, replace `TARGET` with an organization name to process its accessible channels, or use a channel name to select just that channel. Use `-q` and `-p` separately, without `-m` or `-l`.

## Timeline start date

`-t YYMMDD` starts at 00:00 UTC on the specified date. It does not filter historical messages, sent letters, or blogs. It does not remove existing files.

```text
sakamsg -r "YOUR_REFRESH_TOKEN" -m 田村真佑 -m 井上和 -t 260325
sakamsg -r "YOUR_REFRESH_TOKEN" -m 田村真佑 -t 260325 -m 井上和 -t 260401
```

The first example starts both timelines on March 25, 2026. The second starts 井上和 on April 1 instead. A date before the first `-m` sets the default for members without a separate date. Omit `-m` to apply the date to all subscriptions.

## Local message reader

```text
sakamsg -reader
sakamsg -reader -update-index
```

Use the first command to browse messages and sent letters, search text, jump to a date, or filter the gallery by pictures, videos, and voice messages. The reader displays Japan time (UTC+9). You can customize member avatars and set a nickname to replace `%%%` in messages. The interface supports Chinese, Japanese, and English.

Use the second command after downloading more messages or copying older files into the matching member folder. Refresh the browser when indexing finishes. You do not need to delete the old index. Direct links, browser history, and reading-position restoration are experimental.

## Blogs

```text
sakamsg -blog -m 遠藤さくら
sakamsg -blog -hn -m ポカ
sakamsg -blog -s -m 森田ひかる
sakamsg -blog -sc -m 遠藤さくら
```

No token is required. Open the generated group or member HTML file, for example `BLOG/乃木坂46/乃木坂46.html`. Blogs use a separate viewer. For an existing archive, `-sc` skips checks on older posts. Omit it to check earlier content again. Special targets include `3期生`, `4期生`, `新4期生`, and `5期生` for Nogizaka46 and `ポカ` for Hinatazaka46, subject to site availability. Nogizaka46 site verification may prevent downloads. Keyakizaka46 blogs are not supported.

## Archives and recovery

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

- Keep the original filenames. Message timestamps use UTC. The reader indexes text, JPG, MP4, and M4A files. PNG and JPEG files with a `.jpeg` extension are not indexed as message pictures.
- Up to three messages or letters download concurrently for one member. Members are processed in sequence with a silent 0.5–2 second pause between them. Message and sent-letter downloads continue checking subsequent pages, even when a page is short or all of its files are already saved. A download finishes normally only when the corresponding record list is empty.
- If interrupted, rerun the same command. Keep `task.json` in place until the remaining accessible items finish. Media downloads use temporary `.part` files and retry silently before reporting failure.
- **401:** Check the app flag and refresh token. **429:** Wait before retrying. For command help, run `sakamsg -h`.

## Preview

**Local message reader** — Click an image to enlarge.

<table>
  <tr>
    <td align="center" valign="top">
      <strong>Nogizaka46</strong><br>
      <a href="https://github.com/user-attachments/assets/59f1de8b-0c99-4d26-bc70-2d04b72ff189"><img src="https://github.com/user-attachments/assets/59f1de8b-0c99-4d26-bc70-2d04b72ff189" width="220" alt="Nogizaka46 home"></a>
    </td>
    <td align="center" valign="top">
      <strong>Sakurazaka46</strong><br>
      <a href="https://github.com/user-attachments/assets/436c5010-6dcd-4149-9b5f-fab4daebcb51"><img src="https://github.com/user-attachments/assets/436c5010-6dcd-4149-9b5f-fab4daebcb51" width="220" alt="Sakurazaka46 home"></a>
    </td>
    <td align="center" valign="top">
      <strong>Hinatazaka46</strong><br>
      <a href="https://github.com/user-attachments/assets/cbdccd6b-dfe4-47d9-acb7-d195894ca84d"><img src="https://github.com/user-attachments/assets/cbdccd6b-dfe4-47d9-acb7-d195894ca84d" width="220" alt="Hinatazaka46 home"></a>
    </td>
  </tr>
  <tr>
    <td align="center" valign="top">
      <strong>Yodel</strong><br>
      <a href="https://github.com/user-attachments/assets/52754c8f-5844-4354-a3a5-60be0d883bfd"><img src="https://github.com/user-attachments/assets/52754c8f-5844-4354-a3a5-60be0d883bfd" width="220" alt="Yodel home"></a>
    </td>
    <td align="center" valign="top">
      <strong>Solo Apps</strong><br>
      <a href="https://github.com/user-attachments/assets/a29b016e-2cf3-4dc0-ac4a-53b7bc3088f3"><img src="https://github.com/user-attachments/assets/a29b016e-2cf3-4dc0-ac4a-53b7bc3088f3" width="220" alt="Solo Apps home"></a>
    </td>
    <td align="center" valign="top">
      <strong>Timeline</strong><br>
      <a href="https://github.com/user-attachments/assets/2bc441e8-045a-4346-9d64-cf6ad0bb74e1"><img src="https://github.com/user-attachments/assets/2bc441e8-045a-4346-9d64-cf6ad0bb74e1" width="220" alt="Message timeline"></a>
    </td>
  </tr>
  <tr>
    <td align="center" valign="top">
      <strong>Pictures</strong><br>
      <a href="https://github.com/user-attachments/assets/e88648ba-4003-47c8-9a63-aa2f00004e3b"><img src="https://github.com/user-attachments/assets/e88648ba-4003-47c8-9a63-aa2f00004e3b" width="220" alt="Picture gallery"></a>
    </td>
    <td align="center" valign="top">
      <strong>Videos</strong><br>
      <a href="https://github.com/user-attachments/assets/a7ccb4a9-7a4f-41d6-8218-acf14e6362b8"><img src="https://github.com/user-attachments/assets/a7ccb4a9-7a4f-41d6-8218-acf14e6362b8" width="220" alt="Video gallery"></a>
    </td>
    <td align="center" valign="top">
      <strong>Voice Messages</strong><br>
      <a href="https://github.com/user-attachments/assets/d9fa9c71-3c48-4724-aed7-4150f61d6fa9"><img src="https://github.com/user-attachments/assets/d9fa9c71-3c48-4724-aed7-4150f61d6fa9" width="220" alt="Voice message library"></a>
    </td>
  </tr>
</table>

**Blog viewer**

![Local blog viewer](/img/blog_aya.jpg)

## File names

| Type | Format |
| --- | --- |
| Member | `msg_id_YYYYMMDD-HHMMSS.ext` |
| Public group | `msg_id-group_id-member_id_YYYYMMDD-HHMMSS.ext` |

For single-channel Yodel organizations, files may be stored directly in the organization folder.

## Support

sakamsg is distributed as a closed-source application. This repository provides documentation and releases.

[Buy Me a Coffee](https://www.buymeacoffee.com/limangox) · [Afdian](https://afdian.com/a/limangox)
