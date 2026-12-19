<h2 align="center">Hi, I'm Simon Zhang 👋</h2>

<p align="center">
  <b>Filmmaker & Indie Developer</b> · Local, privacy-first tools for real-world video production & post-production.
  <br />
  <sub>影视创作者 & 独立开发者 · 专注本地运行、隐私优先、不碰原素材的实战影视与后期工具</sub>
</p>

<p align="center">
  <a href="https://github.com/simonzhang-film/footage-rescue/releases/tag/v0.4.0"><img src="https://img.shields.io/badge/Download-Footage_Rescue_v0.4.0-0071E3?style=for-the-badge&logo=apple&logoColor=white" alt="Download Footage Rescue v0.4.0" /></a>
  <a href="https://www.filmgearmedia.com/"><img src="https://img.shields.io/badge/Website-FilmGear_Media-111111?style=for-the-badge&logo=safari&logoColor=white" alt="FilmGear Media" /></a>
  <a href="https://ifdian.net/a/simonzhangfilm"><img src="https://img.shields.io/badge/Sponsor-%E7%88%B1%E5%8F%91%E7%94%B5-946CE6?style=for-the-badge&logo=githubsponsors&logoColor=white" alt="爱发电 Sponsor" /></a>
  <a href="https://github.com/simonzhang-film/footage-rescue/issues"><img src="https://img.shields.io/badge/Contact-Issues_%26_Licensing-2DA44E?style=for-the-badge&logo=github&logoColor=white" alt="Contact and Licensing" /></a>
</p>

---

### 🎯 Built for Filmmakers — Product Matrix

<table>
  <tr>
    <td width="33.3%" valign="top">
      <h3>🎞️ <a href="https://github.com/simonzhang-film/footage-rescue">Footage Rescue</a></h3>
      <p><b>Camera power-loss footage recovery (macOS & CLI)</b></p>
      <ul>
        <li><b>Problem:</b> Unplayable Sony <code>.RSV</code>, Panasonic <code>.MDT</code>, or truncated <code>.MP4</code> clips after battery pull or overheating.</li>
        <li><b>Verified:</b> 4/4 real Sony A7S III battery-pull clips recovered (99.87%–100%) with <b>10-bit 4:2:2</b> & 1:1 <code>rtmd</code> gyro intact, zero re-encoding.</li>
        <li><b>Safe Try-First:</b> 100% read-only on source media; preview the first 6s with watermark before full lossless export.</li>
      </ul>
      <p>
        <a href="https://github.com/simonzhang-film/footage-rescue/releases/tag/v0.4.0"><b>⬇️ Download DMG (v0.4.0)</b></a> ·
        <a href="https://github.com/simonzhang-film/footage-rescue#readme">Docs</a>
      </p>
    </td>
    <td width="33.3%" valign="top">
      <h3>✂️ <a href="https://github.com/simonzhang-film/CutPilot">CutPilot</a> <sub>for macOS</sub></h3>
      <p><b>Local AI rough-cut & subtitle workbench</b></p>
      <ul>
        <li><b>Problem:</b> Slow interview transcription & rough-cut assembly when unreleased client footage cannot be uploaded to cloud AI.</li>
        <li><b>Workflow:</b> On-device Apple Silicon speech transcription, word-level timecode alignment, smart segmentation, and FCPXML / SRT / MP4 export.</li>
        <li><b>Privacy:</b> 100% offline local inference — raw footage never leaves your Mac.</li>
      </ul>
      <p>
        <a href="https://github.com/simonzhang-film/CutPilot/releases"><b>⬇️ Preview Builds</b></a> ·
        <a href="https://github.com/simonzhang-film/CutPilot#readme">Docs</a>
      </p>
    </td>
    <td width="33.3%" valign="top">
      <h3>🎬 <a href="https://github.com/simonzhang-film/minimax-h3-comfyui-workflows">MiniMax H3 Workflows</a></h3>
      <p><b>Native ComfyUI Ref2VA multi-reference pipelines</b></p>
      <ul>
        <li><b>Problem:</b> Complex multi-reference video+audio generation setups and high VRAM barriers.</li>
        <li><b>Ready to Run:</b> 100% native 6-slot ComfyUI workflows — includes <b>RTX 3060 12GB 8-step Turbo</b> and <b>A100 / Colab G4 10s Flagship</b>.</li>
        <li><b>Open Source:</b> Free for personal & commercial AI video pipelines under MIT.</li>
      </ul>
      <p>
        <a href="https://github.com/simonzhang-film/minimax-h3-comfyui-workflows#readme"><b>📖 Workflows & Colab</b></a>
      </p>
    </td>
  </tr>
</table>

---

### 🛡️ Safety & Engineering Promises

- **Strict Read-Only on Source Media**：All recovery & editing tools open original camera files strictly read-only and always write to a new output path — your original card and clips are never altered.
- **100% Local & Offline-First**：No uploading multi-gigabyte commercial footage to third-party servers.
- **Clean-Room & Real-Camera Tested**：Core container/bitstream parsers are written from public ISO/ITU specs and verified against real camera failure samples with frame-by-frame decode checks.

---

### 📜 Licensing & Commercial Use

> We explicitly distinguish **Source-Available** (noncommercial free, source code public for inspection) from **OSI Open Source** so terms stay transparent for studios and developers:

| Project | Model | License | Personal / Noncommercial | Commercial / Studio Use |
| :--- | :--- | :--- | :---: | :--- |
| **[Footage Rescue](https://github.com/simonzhang-film/footage-rescue)** | Source-Available | [PolyForm Noncommercial 1.0.0](https://github.com/simonzhang-film/footage-rescue/blob/main/LICENSE) | ✅ Free | Contact via [FilmGear Media](https://www.filmgearmedia.com/) or [Issues](https://github.com/simonzhang-film/footage-rescue/issues) |
| **[CutPilot](https://github.com/simonzhang-film/CutPilot)** | Source-Available | [PolyForm Noncommercial 1.0.0](https://github.com/simonzhang-film/CutPilot/blob/main/LICENSE) | ✅ Free | Contact via [FilmGear Media](https://www.filmgearmedia.com/) or [Issues](https://github.com/simonzhang-film/CutPilot/issues) |
| **[MiniMax H3 ComfyUI Workflows](https://github.com/simonzhang-film/minimax-h3-comfyui-workflows)** | Open Source | [MIT License](https://github.com/simonzhang-film/minimax-h3-comfyui-workflows/blob/main/LICENSE) | ✅ Free | ✅ Free (MIT) |

---

<p align="center">
  🌐 <a href="https://www.filmgearmedia.com/">filmgearmedia.com</a> &nbsp;·&nbsp;
  ❤️ <a href="https://ifdian.net/a/simonzhangfilm">Support on 爱发电 (Afdian)</a> &nbsp;·&nbsp;
  💬 <a href="https://github.com/simonzhang-film/footage-rescue/issues">Bug Reports & Licensing Inquiries</a>
</p>
