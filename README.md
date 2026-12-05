<!-- Banner -->
<p align="center">
  <img src="https://capsule-render.vercel.app/api?type=waving&height=210&color=0:0d1117,55:0b3d2e,100:00ff9c&text=Senuth%20Dintharu&fontColor=e6edf3&fontSize=54&fontAlignY=38&desc=root@moratuwa:~%23%20whoami&descAlignY=60&descSize=18&animation=fadeIn" alt="Senuth Dintharu" width="100%" />
</p>

<!-- Typing animation -->
<p align="center">
  <a href="https://github.com/Senuth2004">
    <img src="https://readme-typing-svg.demolab.com?font=Fira+Code&weight=500&size=20&duration=3200&pause=900&color=00FF9C&center=true&vCenter=true&width=640&height=48&lines=%3E+IT+undergrad+%40+University+of+Moratuwa;%3E+Cybersecurity+%7C+CTFs+%7C+secure+by+design;%3E+Linux+%7C+kernel+drivers+%7C+DKMS;%3E+Now+shipping%3A+Tunegrab+v0.4.0+%2B+CubePilot+(Rubik%27s+Cube+solver)" alt="Typing intro" />
  </a>
</p>

<p align="center">
  <a href="mailto:dintharu2023@gmail.com"><img src="https://img.shields.io/badge/Email-dintharu2023%40gmail.com-1a7f37?style=for-the-badge&logo=gmail&logoColor=00ff9c&labelColor=0b2214" alt="Email" /></a>
</p>

---

### `$ cat about.txt`

```bash
┌──(senuth㉿moratuwa)-[~]
└─$ whoami --verbose
  name      : Senuth Dintharu
  studying  : Faculty of Information Technology, University of Moratuwa
  focus     : cybersecurity · CTFs · secure software engineering
  exploring : software engineering with AI agents · Linux kernel drivers
  recently  : got a broken USB webcam working on Linux by patching the
              uvcvideo kernel driver, then packaged the fix with DKMS
  motto     : "trust, but verify — then write a test for it"

└─$ ls ./interests
  web-security/   ctf/   linux/   kernel-drivers/   automation/   ai-agents/
```

### `$ ls ./stack`

<p align="center">
  <img src="https://skillicons.dev/icons?i=c,py,java,spring,maven,ts,nextjs,tailwind,html&theme=dark" alt="Languages and frameworks" />
  <br />
  <img src="https://skillicons.dev/icons?i=linux,fedora,bash,docker,git,github,githubactions,vscode&theme=dark" alt="Tools" />
</p>

### `$ ls ./projects --featured`

<table>
  <tr>
    <td colspan="3" valign="top">
      <h4><a href="https://github.com/Senuth2004/hik-uvc-webcam-fix">📷 HIK 1080P webcam fix for Linux</a></h4>
      The HIK 1080P USB camera (<code>2bdf:0280</code>) freezes on Linux machines with USB 3 ports, because it
      can't handle back-to-back USB control requests. I traced the kernel errors to a fix proposed on the
      Linux kernel mailing list by Kuangyi Chiang, which isn't merged yet. I rebuilt Fedora's
      <code>uvcvideo</code> driver with that fix and tested it (1080p at 30 fps). Then I packaged it with DKMS so
      it installs on Ubuntu/Kubuntu, Fedora and Arch and rebuilds itself after every kernel update.
      <br /><br />
      <img src="https://img.shields.io/badge/C-Linux%20kernel-1a7f37?style=flat-square&labelColor=0d1117" alt="C, Linux kernel" />
      <img src="https://img.shields.io/badge/DKMS-auto%20rebuild-1a7f37?style=flat-square&labelColor=0d1117" alt="DKMS" />
      <img src="https://img.shields.io/github/stars/Senuth2004/hik-uvc-webcam-fix?style=flat-square&color=1a7f37&labelColor=0d1117" alt="Stars" />
    </td>
  </tr>
  <tr>
    <td colspan="3" valign="top">
      <h4><a href="https://github.com/Senuth2004/CubePilot">🧊 CubePilot: Rubik's Cube solver</a></h4>
      A local web app that solves a real 3×3 Rubik's Cube. Scan the six faces with a laptop webcam (guided steps,
      auto capture, colour calibration with CIEDE2000) or enter them by hand. It checks the cube can physically exist,
      solves it with Kociemba's two-phase algorithm, and walks you through every turn on an animated 3D cube.
      Runs fully offline with one command on Windows, macOS and Linux.
      <br /><br />
      <img src="https://img.shields.io/badge/React-TypeScript-1a7f37?style=flat-square&labelColor=0d1117" alt="React, TypeScript" />
      <img src="https://img.shields.io/badge/FastAPI-OpenCV-1a7f37?style=flat-square&labelColor=0d1117" alt="FastAPI, OpenCV" />
      <img src="https://img.shields.io/badge/three.js-3D-1a7f37?style=flat-square&labelColor=0d1117" alt="three.js" />
      <img src="https://img.shields.io/github/stars/Senuth2004/CubePilot?style=flat-square&color=1a7f37&labelColor=0d1117" alt="Stars" />
    </td>
  </tr>
  <tr>
    <td width="33%" valign="top">
      <h4><a href="https://github.com/Senuth2004/tunegrab">🎧 Tunegrab</a></h4>
      Cross-platform desktop app (Python · Qt · yt-dlp) for audio and video from YouTube, Facebook and
      Instagram, with cover art, a download archive, YouTube-Mix music suggestions and a safe in-app updater.
      <br /><br />
      <a href="https://github.com/Senuth2004/tunegrab/releases/latest"><img src="https://img.shields.io/github/v/release/Senuth2004/tunegrab?style=flat-square&color=1a7f37&labelColor=0d1117&label=release" alt="Latest release" /></a>
    </td>
    <td width="33%" valign="top">
      <h4><a href="https://github.com/Senuth2004/portfolio">🛡️ Portfolio</a></h4>
      Personal site built with Next.js 14, TypeScript and Tailwind CSS, showcasing cybersecurity projects,
      CTF work and technical skills.
    </td>
    <td width="33%" valign="top">
      <h4><a href="https://github.com/Senuth2004/PDF_Merger">📄 PDF Merger</a></h4>
      A simple desktop application for merging PDF files.
      <br /><br />
      <img src="https://img.shields.io/github/stars/Senuth2004/PDF_Merger?style=flat-square&color=1a7f37&labelColor=0d1117" alt="Stars" />
    </td>
  </tr>
</table>

### `$ tail -f /var/log/contributions`

<p align="center">
  <picture>
    <source media="(prefers-color-scheme: dark)" srcset="https://raw.githubusercontent.com/Senuth2004/Senuth2004/output/github-snake-dark.svg" />
    <source media="(prefers-color-scheme: light)" srcset="https://raw.githubusercontent.com/Senuth2004/Senuth2004/output/github-snake.svg" />
    <img alt="Contribution snake" src="https://raw.githubusercontent.com/Senuth2004/Senuth2004/output/github-snake-dark.svg" />
  </picture>
</p>

<!-- Footer -->
<p align="center">
  <img src="https://capsule-render.vercel.app/api?type=waving&height=110&section=footer&color=0:00ff9c,45:0b3d2e,100:0d1117" alt="" width="100%" />
</p>
