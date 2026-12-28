<p align="center">
  <img src="images/banner.png" width="100%" alt="CODEC. Paste a link, keep the file. Turn it into any of 20 types.">
</p>

<h3 align="center">A fast, native media archiver and converter for Windows</h3>

<p align="center">
  <a href="https://github.com/ZOMGERZ/CODEC/releases/latest"><b>Download CODEC for Windows 10 and 11</b></a>
</p>

<p align="center">
  <a href="#save-from-a-link">Save from a link</a> ·
  <a href="#convert-your-own-files">Convert</a> ·
  <a href="#recents">Recents</a> ·
  <a href="#make-it-yours">Make it yours</a> ·
  <a href="#updates">Updates</a> ·
  <a href="#get-started">Get started</a> ·
  <a href="#questions">Questions</a>
</p>

CODEC saves videos and music from YouTube, SoundCloud, Twitter (X), TikTok, Instagram and the other sites yt-dlp supports. It also converts the videos, music and pictures already on your PC.

It's one file with nothing to install, no account and no ads. The window is drawn natively in Rust, not in a web page.

<p align="center">
  <img src="images/download.gif" width="100%" alt="A SoundCloud link goes into CODEC, its title and artwork appear, and it downloads and becomes an MP3">
</p>

## Save from a link

**Paste it, or don't.** Copy a link and open CODEC, and it's already in the box. CODEC works out which site it's from and changes color to match.

**See it before you save it.** The title, artwork, creator and length appear first. For videos you also see the best quality on offer, such as "up to 4K". For playlists you see how many items there are.

**Pick the quality.** CODEC remembers your choice for video and for sound.

<p align="center">
  <img src="images/quality.png" width="100%" alt="The video quality menu from Best to 480p, and the sound quality menu from 320 kbps to Original">
</p>

| Save as | Choices |
| --- | --- |
| MP4 video | Best the site has, 4K, 1440p, 1080p, 720p or 480p |
| MP3 | 320, 256, 192 or 128 kbps |
| Original sound | Exactly what the site has, with no converting |

**Save whole playlists.** One link gets every item, with a count as it goes. If one item fails, the rest still finish, and CODEC tells you how many didn't.

**Line up as many links as you like.** Two download at once and the rest wait their turn. The next one starts while the last is still becoming an MP3.

**Watch it happen.** Each download is a card with its artwork, percentage, speed and time left. Music fills up a sound wave. Cancel at any point and the unfinished files are cleaned up.

**Choose where files go.** CODEC can ask every time, or always use the same folder.

**Use your own login.** Some Instagram and TikTok posts only show when you're logged in. CODEC can use the login from Firefox, Chrome, Edge, Brave, Opera or Vivaldi, or from a `cookies.txt` file. This is off until you turn it on, and it's only used for those two sites. Firefox works best on Windows.

**Understand what went wrong.** Errors come in plain words with steps to try and a **Try again** button. The original error is there too, if you want it.

**Know if your VPN is on.** The corner of the window shows whether a VPN is connected, because some sites block them. CODEC only checks. It doesn't include a VPN.

<p align="center">
  <img src="images/downloads.png" width="100%" alt="Finished downloads from Instagram, TikTok, Twitter, SoundCloud and YouTube, each with its artwork">
</p>

## Convert your own files

Drop a file anywhere on the window, or choose one. CODEC shows what it is and what it can become. **Your original is never changed.**

<p align="center">
  <img src="images/converter.png" width="100%" alt="The converter with a MOV video ready to become one of 12 types">
</p>

| You have | Turn it into | Choices |
| --- | --- | --- |
| Video | MP4, MOV, MKV, WEBM, AVI, WMV | Same as original, or a smaller size from 4K down to 480p |
| Video | GIF | The first 5, 15 or 30 seconds |
| Video or music | MP3, M4A, OGG, OPUS | 320, 256, 192 or 128 kbps |
| Video or music | WAV, FLAC | Full quality |
| Picture | JPG, WEBP, AVIF | Best, Good or Small |
| Picture | PNG, BMP, TIFF | Full quality |
| Picture | ICO | A Windows icon, with 256, 48, 32 and 16 pixel sizes inside |

It opens many more types than it makes, including iPhone photos (HEIC), M4V, FLV, 3GP, MPG, VOB, WMA, AIFF, AAC and TGA.

The details it takes care of:

- **No needless quality loss.** If the video or sound already fits the new type, CODEC moves it over as it is instead of making it again.
- **Your graphics card helps.** When a video has to be made again as H.264, CODEC tries your graphics card first, then your processor.
- **Subtitles and extra sound tracks** come along to MP4, MOV and MKV, when they're text subtitles.
- **Cover art** stays on MP3, FLAC and M4A.
- **HDR video** gets colors that look right on a normal screen when it's made again.
- **iPhone colors** are kept or converted, so photos don't look washed out.
- **Fair warnings.** CODEC tells you when a WAV won't sound better than the MP3 it came from, or when see-through parts will turn white.

New files go next to the original, or in a folder you pick. If the name is taken, the new file gets a number, so nothing is overwritten. Conversions run beside your downloads, and CODEC remembers the last type and quality you used.

## Speed

CODEC uses every core of your processor to make MP3s. In a test on a 4-core Linux machine, a 4-minute song became a 320 kbps MP3 in about 2 seconds. The version before took 4.6.

## Recents

- Your last 150 downloads and conversions stay in the list, with artwork.
- Click a site's icon to see only what came from there.
- **Open folder** takes you straight to the file.
- Right-click an item to take it off the list, or clear the whole list. Your files stay where they are.

## Make it yours

<p align="center">
  <img src="images/schemes.png" width="100%" alt="One CODEC window sliced into its seven color schemes: Black, Deep red, Ocean, Forest, Ember, Violet and Snow">
</p>

- **Seven color schemes:** Black, Deep red, Ocean, Forest, Ember, Violet and Snow. The app's icon changes with them.
- **Your name and picture** on the home screen.
- **Your own site icons.** Drag them into any order. Right-click one to unpin it, and right-click the strip to bring it back. Links from unpinned sites still work.

<p align="center">
  <img src="images/settings.png" width="100%" alt="The Settings page with color schemes, browser login, download engine and About">
</p>

## Updates

**CODEC updates itself.** It tells you when a new version is out, and one click gets it. The download is checked and test-started before it replaces your copy.

**The download engine stays current too.** Sites change often, so CODEC looks for a new yt-dlp each time it opens and uses it right away. If a new one causes trouble, **Reset updates** goes back to the one CODEC came with.

The full change log is in Settings, and on the [releases page](https://github.com/ZOMGERZ/CODEC/releases).

## Get started

1. Download `CODEC.exe` from the [latest release](https://github.com/ZOMGERZ/CODEC/releases/latest).
2. Open it. The first start takes a little longer, while CODEC unpacks its tools.
3. Paste a link, or drop in a file.

> [!NOTE]
> Windows may say it protected your PC, because CODEC is new and unsigned. Click **More info**, then **Run anyway**.

To check your download first, run this in the folder it's in and compare the result with `SHA256SUMS.txt` from the same release:

```
certutil -hashfile CODEC.exe SHA256
```

## Questions

**Is it open source?** No. This page has the finished app, not CODEC's own code. The FFmpeg source code that its license asks for is attached to every release.

**Does it work on Mac or Linux?** Not today. CODEC is made for Windows 10 and 11.

**Where does it keep its things?** Settings are in `%APPDATA%\CODEC` and the download tools are in `%LOCALAPPDATA%\CODEC`.

**Something broke?** [Open an issue](https://github.com/ZOMGERZ/CODEC/issues) with your CODEC version and what you saw. Issues are public, so leave out private links.

## Use it lawfully

CODEC is for lawful archiving. Use it only for media you have the right to save. It isn't affiliated with or endorsed by any of these sites.

## Credits

CODEC runs [yt-dlp](https://github.com/yt-dlp/yt-dlp), [FFmpeg](https://ffmpeg.org), [Deno](https://deno.com) and [QuickJS-ng](https://github.com/quickjs-ng/quickjs) as separate, unchanged programs. FFmpeg is used under the LGPLv3, and its source is attached to every release. The window is made with [Slint](https://slint.dev). All licenses are in the app, under Settings, Licenses.

The screenshots use sample downloads and the maker's own artwork. The song in the clip is [soemthin or other research and development](https://soundcloud.com/skrtty/soemthin-or-other-research-and) by RADDICAL.

<p align="center"><b>RADDICAL TECHNOLOGIA 2027</b></p>
