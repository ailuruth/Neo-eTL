<p align="center">
  <picture>
    <source media="(prefers-color-scheme: dark)" srcset="docs/header-dark.svg">
    <img src="docs/header-light.svg" width="282" height="66" alt="Neo eTL">
  </picture>
</p>

<p align="center">
  <a href="#install">Install</a> &ensp;·&ensp;
  <a href="#privacy-and-safety">Privacy and safety</a> &ensp;·&ensp;
  <a href="#credits">Credits</a>
</p>

<br>

**Neo eTL** is a browser extension that gives SNU myETL a new interface. It runs locally in your browser and only on `myetl.snu.ac.kr`.

The dashboard collects courses, deadlines, and recent feedback. Each course has views for assignments, announcements, files, modules, grades, and syllabus. Themes, card styles, fonts, and wallpaper are saved in your browser.

![Neo eTL dashboard](docs/demo.png)

## Install

In Chrome, Edge, Brave, or Whale:

1. Open `chrome://extensions` and turn on **Developer mode**.
2. Select **Load unpacked** and choose this repository's `extension` folder.
3. Sign in to myETL as usual.

## Privacy and safety

- Runs only on `https://myetl.snu.ac.kr`, with no server, analytics, or remotely hosted code.
- Uses the existing myETL session. Its only write marks an announcement as read when you open it.
- Stores preferences, deadline ticks, and pictures in this browser only.
- Skips quiz and external tool pages. Embedded exams open as the normal myETL page.
- Does not change submissions, quizzes, or grades.

## Credits

Fonts in `extension/fonts`:

- Pretendard, copyright 2021 Kil Hyung-jin, under the SIL OFL 1.1 (see `OFL.txt`), Reserved Font Name Pretendard.
- NanumSquare, copyright 2016 NAVER Corporation, drawn by Sandoll Communications. Free to use and redistribute, not to sell.

The SNU emblem is included for personal use. Check SNU's UI guidelines before redistributing the extension.
