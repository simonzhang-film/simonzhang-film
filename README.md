<h1 align="center">Simon Zhang</h1>

<p align="center">
  <b>Filmmaker &amp; Indie Developer</b>
  <br />
  Local, privacy-first macOS tools for video production &amp; post-production.
  <br />
  <sub>影像创作者 &amp; 独立开发者 · 专注打造本地运行、隐私优先的 macOS 影视后期效率工具</sub>
</p>

<p align="center">
  <a href="https://www.filmgearmedia.com/"><img alt="Website" src="https://img.shields.io/badge/Website-filmgearmedia.com-111111?style=for-the-badge&logo=safari&logoColor=white" /></a>
  <a href="https://x.com/Simon_zhang3"><img alt="X" src="https://img.shields.io/badge/X-@Simon__zhang3-000000?style=for-the-badge&logo=x&logoColor=white" /></a>
  <a href="https://github.com/simonzhang-film/footage-rescue/releases/tag/v0.4.0"><img alt="Download Footage Rescue" src="https://img.shields.io/badge/Download-Footage%20Rescue-0A84FF?style=for-the-badge&logo=apple&logoColor=white" /></a>
  <a href="https://ko-fi.com/simonzhangfilm"><img alt="Support on Ko-fi" src="https://img.shields.io/badge/Ko--fi-Support-FF5E5B?style=for-the-badge&logo=ko-fi&logoColor=white" /></a>
  <a href="https://ifdian.net/a/simonzhangfilm"><img alt="Sponsor on Afdian" src="https://img.shields.io/badge/Sponsor-%E7%88%B1%E5%8F%91%E7%94%B5-946CE6?style=for-the-badge&logo=githubsponsors&logoColor=white" /></a>
</p>

<p align="center">
  <sub>Commercial licensing, bug reports with sample files, collaboration → reach out via Website, X (@Simon_zhang3), or GitHub Issues. · 商用授权、带样本文件的问题反馈、合作洽谈 → 欢迎通过官网、X 私信或 GitHub Issues 联系。</sub>
</p>

<br />

## 🎬 Featured Projects

<table>
  <tr>
    <td width="50%" valign="top">
      <h3>🎞️ <a href="https://github.com/simonzhang-film/footage-rescue">Footage Rescue</a></h3>
      <p><b>Clean-room lossless recovery for power-loss camera footage</b><br /><sub>相机断电素材无损急救</sub></p>
      <ul>
        <li>Rescues Sony <code>.RSV</code>, Panasonic <code>.MDT</code>, and truncated <code>.MP4</code> clips without re-encoding</li>
        <li>Full <b>10-bit 4:2:2</b> H.264/HEVC Open-GOP POC rebuild + 1:1 Sony <code>rtmd</code> gyro preservation (verified on real Sony A7S III battery-pull clips)</li>
        <li>Native bilingual (中 / EN) SwiftUI macOS app: <b>6-second watermarked preview</b> for quick verification + full lossless export without watermark</li>
      </ul>
      <p><code>SwiftUI</code> · <code>Python</code> · <code>ISOBMFF</code> · <code>HEVC 10-bit</code></p>
      <p><b>v0.4.0</b> · <a href="https://github.com/simonzhang-film/footage-rescue/releases/tag/v0.4.0">⬇️ Download (macOS DMG)</a> · <a href="https://github.com/simonzhang-film/footage-rescue">Repo</a></p>
    </td>
    <td width="50%" valign="top">
      <h3>✂️ <a href="https://github.com/simonzhang-film/CutPilot">CutPilot</a> <sub>for macOS</sub></h3>
      <p><b>Local AI-powered video editing assistant for macOS</b><br /><sub>本地运行的 AI 视频剪辑助手</sub></p>
      <ul>
        <li>Intelligent local speech transcription &amp; precise subtitle timecode alignment</li>
        <li>Smart segmentation, automated rough-cut workflow, and FCPXML / SRT / MP4 export for Apple Silicon</li>
        <li>100% offline processing — raw footage never leaves your Mac</li>
      </ul>
      <p><code>macOS</code> · <code>Python</code> · <code>Local AI</code> · <code>Post-Production</code></p>
      <p><b>Beta preview</b> · Apple Silicon · macOS 15+ · <a href="https://github.com/simonzhang-film/CutPilot/releases">⬇️ Download beta</a> · <a href="https://github.com/simonzhang-film/CutPilot">Repo</a></p>
    </td>
  </tr>
  <tr>
    <td width="50%" valign="top">
      <h3>🎥 <a href="https://github.com/simonzhang-film/minimax-h3-comfyui-workflows">MiniMax H3 ComfyUI Workflows</a></h3>
      <p><b>100% native ComfyUI 6-slot multi-reference (Ref2VA) workflows for synchronized video &amp; stereo audio</b><br /><sub>纯原生 ComfyUI 节点 · 6 槽位多图参考 · 视频与立体声同步生成</sub></p>
      <ul>
        <li>Zero custom nodes required — dual presets for <b>RTX 3060 12GB</b> (<code>720p</code>, verified 107f / 4.46s @ 24fps, 8-step Turbo) and <b>A100 80GB / Colab G4 96GB</b> (<code>1344×768</code>, 10.1s, 24/8-step dual-mode)</li>
        <li>6-slot <code>&lt;Picture 1&gt;</code>–<code>&lt;Picture 6&gt;</code> multi-reference pipeline with a clean zero-overlap layout, verified RTX 3060 benchmark, and bilingual docs (EN / 中文)</li>
        <li>Includes cross-platform Hugging Face downloaders (Bash / Windows PowerShell 5.1+), one-click Colab notebook, and a bundled <b>Agent Skill</b> (<code>npx skills add simonzhang-film/minimax-h3-comfyui-workflows</code>)</li>
      </ul>
      <p><code>ComfyUI</code> · <code>MiniMax H3</code> · <code>Ref2VA</code> · <code>RTX 3060 12GB</code> · <code>Colab G4 / A100</code> · <code>Agent Skill</code></p>
      <p><b>MIT</b> (model weights follow upstream licenses) · <a href="https://colab.research.google.com/github/simonzhang-film/minimax-h3-comfyui-workflows/blob/main/notebooks/MiniMax_H3_ComfyUI_Colab_Flagship.ipynb">🚀 Open in Colab</a> · <a href="https://github.com/simonzhang-film/minimax-h3-comfyui-workflows/blob/main/skills/minimax-h3-comfyui/SKILL.md">🤖 Agent Skill</a> · <a href="https://github.com/simonzhang-film/minimax-h3-comfyui-workflows/blob/main/benchmarks/rtx3060-1ref/README.md">📊 3060 Benchmark</a> · <a href="https://github.com/simonzhang-film/minimax-h3-comfyui-workflows">Repo</a></p>
    </td>
    <td width="50%" valign="top">
      <h3>⚙️ <a href="https://github.com/simonzhang-film/antigravity-global-rules">Antigravity Global Rules</a></h3>
      <p><b>Lightweight dual-edition global rules (<code>GEMINI.md</code>) for Google Antigravity</b><br /><sub>Antigravity 轻量全局工作偏好规则双版本</sub></p>
      <ul>
        <li>Lean ~<b>600–700 tokens</b> always-on budget with zero forced browser sweeps or heavy HTML overhead — fast daily workflows without prompt bloat</li>
        <li>Dual editions: <b>With Codex CLI</b> (confirmation-gated <code>codex review</code> for medium/high-complexity changes) and <b>Standard</b> (zero external dependencies)</li>
        <li>Built-in guardrails for direct non-sycophantic feedback, interactive secret/config scripts, read-only raw media protection, cross-platform UTF-8 LF, and bilingual sync prompts</li>
      </ul>
      <p><code>Antigravity</code> · <code>GEMINI.md</code> · <code>Codex CLI</code> · <code>AI Workflow</code></p>
      <p><b>MIT</b> · <a href="https://github.com/simonzhang-film/antigravity-global-rules/blob/main/rules/GEMINI.with-codex.md">⬇️ With Codex</a> · <a href="https://github.com/simonzhang-film/antigravity-global-rules/blob/main/rules/GEMINI.standard.md">⬇️ Standard</a> · <a href="https://github.com/simonzhang-film/antigravity-global-rules">Repo</a></p>
    </td>
  </tr>
</table>

<!--
  TODO: Uncomment this section once before/after screenshot & 15s GIF are added under assets/.

<br />

## 👀 See It in Action

<p align="center">
  <img src="assets/footage-rescue-before-after.png" alt="Footage Rescue: before and after recovery" width="85%" />
  <br />
  <sub><b>Before:</b> Unplayable Sony A7S III .RSV clip → <b>After:</b> Losslessly recovered and playing in NLE with 10-bit 4:2:2 &amp; rtmd intact</sub>
</p>

<p align="center">
  <img src="assets/footage-rescue-demo.gif" alt="Footage Rescue 15-second workflow demo" width="85%" />
  <br />
  <sub>15-second workflow: drop in → 6s preview → full lossless export</sub>
</p>
-->

<br />

## 🔐 What You Can Expect

- **Local-first, offline.** Footage Rescue and CutPilot run on your Mac. Your raw footage is not uploaded anywhere. · 素材在你的 Mac 上本地处理，绝不上传。
- **Non-destructive by design.** Your original files and cards stay strictly read-only; recovered clips are written out as new files. · 原始素材与存储卡全程只读不改写，恢复结果另存为新文件。
- **No re-encoding in recovery.** Footage Rescue rebuilds the container index rather than transcoding, preserving 10-bit 4:2:2 color and Sony `rtmd` gyro metadata. · 零重编码，完整保留 10-bit 4:2:2 画质与索尼 `rtmd` 陀螺仪元数据。
- **Honest licensing.** Source-available is not the same as OSI open source. The table below states each repository's terms clearly. · 源码可见 ≠ 开源，各仓库授权范围见下表。

<br />

## 📜 Licensing at a Glance · 协议一览

| Project | License | Type | Personal / non-commercial | Commercial use |
| :--- | :--- | :--- | :--- | :--- |
| **[Footage Rescue](https://github.com/simonzhang-film/footage-rescue)** | [PolyForm Noncommercial 1.0.0](https://github.com/simonzhang-film/footage-rescue/blob/main/LICENSE) | 🟠 **Source-available** (not open source) | Free to use and try | Separate license required → [Website](https://www.filmgearmedia.com/) / [X](https://x.com/Simon_zhang3) / [Issues](https://github.com/simonzhang-film/footage-rescue/issues) |
| **[CutPilot](https://github.com/simonzhang-film/CutPilot)** | [PolyForm Noncommercial 1.0.0](https://github.com/simonzhang-film/CutPilot/blob/main/LICENSE) | 🟠 **Source-available** (not open source) | Free to use and try (beta preview) | Separate license required → [Website](https://www.filmgearmedia.com/) / [X](https://x.com/Simon_zhang3) / [Issues](https://github.com/simonzhang-film/CutPilot/issues) |
| **[MiniMax H3 ComfyUI Workflows](https://github.com/simonzhang-film/minimax-h3-comfyui-workflows)** | [MIT](https://github.com/simonzhang-film/minimax-h3-comfyui-workflows/blob/main/LICENSE) | 🟢 **Open source** | Free | Free (model weights follow upstream licenses) |
| **[Antigravity Global Rules](https://github.com/simonzhang-film/antigravity-global-rules)** | [MIT](https://github.com/simonzhang-film/antigravity-global-rules/blob/main/LICENSE) | 🟢 **Open source** | Free | Free |

<sub>Not sure whether your use counts as commercial? Ask before you ship. · 不确定是否属于商用？使用或分发前欢迎先联系确认。</sub>

<br />

## 🛠️ Focus Areas

- **Camera & Media Containers**: ISOBMFF (`MP4`/`MOV`), Sony XAVC S / HS / S-I, H.264 / H.265 bitstream parsing, `rtmd` gyro telemetry
- **Native macOS Apps**: SwiftUI, Apple Silicon media pipelines, local-first desktop workflows
- **AI for Filmmaking**: Offline speech alignment, automated rough cuts, multi-reference AI cinema workflows (ComfyUI / MiniMax H3)

<br />

## 📬 Get in Touch

- 🌐 Website: [filmgearmedia.com](https://www.filmgearmedia.com/)
- 𝕏 X: [@Simon_zhang3](https://x.com/Simon_zhang3)
- ☕ Support (Global): [Ko-fi (ko-fi.com/simonzhangfilm)](https://ko-fi.com/simonzhangfilm)
- ❤️ Support (CN): [爱发电 (ifdian.net/a/simonzhangfilm)](https://ifdian.net/a/simonzhangfilm)
- 🐛 Bug reports: Open an issue in [Footage Rescue](https://github.com/simonzhang-film/footage-rescue/issues) or [CutPilot](https://github.com/simonzhang-film/CutPilot/issues) with your camera model, file extension, and (if shareable) a short sample clip. · 反馈问题时请附上相机型号、文件后缀，如方便也请提供样本片段。
