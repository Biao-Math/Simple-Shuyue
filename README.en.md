# Simple Shuyue · 术曰

[简体中文](README.md) · [Downloads](#downloads) · [First steps](#first-steps) · [AI skill, source, and checksums](#ai-skill-source-and-checksums) · [User guide](manual/mac-guide.en.md) · [Getting started](manual/mac-tutorial.en.md)

Simple Shuyue is a visual editor for mathematics lectures and research talks. Write a proof in Markdown and LaTeX, place an interactive graph beside it, and advance both one step at a time. The editor runs locally on Mac and Windows. Your audience can open the exported slides in a browser.

## Why write slides in plain text?

A mathematical argument often starts in lecture notes and changes as you teach it. You might want to pause before a difficult step, try a different example, or reuse a proof in a later course. Simple Shuyue keeps the text, formulas, and presentation steps together in a Quarto Markdown (`.qmd`) file.

- **Write mathematics.** Write formulas in LaTeX, set out definitions and proofs, and refer to theorems by their automatically assigned numbers.
- **Separate content from layout.** Edit the same file visually or in a text editor. Stylesheets and templates control how the finished slides look.
- **Set the pace.** Reveal a derivation line by line, replace an expression in place, or animate the transition between slides.
- **Make figures interactive.** Embed reusable HTML components for geometry, function plots, or numerical experiments. A figure can respond both to a slider and to the next step in the presentation.
- **Teach across devices.** Present locally, share an offline HTML package, or publish the slides on a course website so students can explore the figures themselves.

## An example — from a secant to a tangent

Let $f(x)=x^2$ and fix $P=(1,1)$ on its graph. Choose a second point $Q=(1+h,(1+h)^2)$ with $h\ne 0$. The slope of the secant through $P$ and $Q$ is

$$
m(h)=\frac{(1+h)^2-1}{h}.
$$

Place a graph and a slider for $h$ on the same slide. Try $h=1$ and $h=-1$. The slopes are $3$ and $1$. As you move $Q$ toward $P$ from either side, what value does the slope approach?

Advance the slide to reveal the calculation, changing the graph at each step if you wish.

$$
\begin{aligned}
m(h)
&=\frac{(1+h)^2-1}{h}\\
&=\frac{2h+h^2}{h}\\
&=2+h.
\end{aligned}
$$

At $h=0$ the points coincide. The limit of the secant slopes gives the slope of the tangent at $P$.

$$
f'(1)=\lim_{h\to 0}m(h)=2.
$$

During a discussion, you can go back a step, zoom in, or annotate the graph by hand without leaving the presentation.

## How it works

The visual editor and the source editor work on the same QMD file. The built-in compiler handles common Quarto slide syntax and produces an HTML presentation. For everyday use, you do not need to install Quarto or a full TeX distribution.

```mermaid
flowchart TD
    A[Visual editor] --> C[QMD source]
    B[Text editor or AI tool] --> C
    C --> D[Simple Shuyue compiler]
    D --> E[Document structure and math typesetting]
    D --> F[Figures and interactive components]
    E --> G[HTML presentation]
    F --> G
    G --> H[Local preview and presentation]
    G --> I[Offline package or course website]
```

### Engines and components

| Project | Role |
| --- | --- |
| [Quarto](https://quarto.org/) | Source format, authoring conventions, and compatibility reference |
| [Pandoc](https://pandoc.org/) | Document parsing, structure, and conversion |
| [MathJax](https://www.mathjax.org/) | Typesetting LaTeX mathematics |
| [TikZJax](https://github.com/maker-jr/tikzjax) | Rendering TikZ diagrams as SVG |
| [Reveal.js](https://revealjs.com/) | Slides, incremental reveals, and transitions |
| [Vizzy](https://github.com/Khlick/Vizzy) | Synchronizing interactive figures with presentation steps |
| [Reveal Ink](https://github.com/AndreWeiner/reveal-ink) | Handwritten annotations during a presentation |
| [Small Reveal](https://github.com/samplereality/small-reveal) | Foundation of the visual editor |
| [WebAssembly](https://webassembly.org/) | Running Pandoc and TeX components locally |

The Mac app uses AppKit and WebKit. The Windows app uses .NET and WebView2. Both use Deno for the local service and share the QMD format and compiler.

## Working with AI

The **`shuyue-qmd`** skill includes syntax, layout guidance, interactive component interfaces, and working examples. Export it from Settings or download the matching ZIP below. Extract it and import the `shuyue-qmd` folder into an AI tool that supports skills.

For example, you could ask the tool to turn lecture notes into slides, check theorem references, split a derivation into steps, or build an HTML figure with a slider. The result is an ordinary QMD file and its supporting assets. Open the file in Simple Shuyue to review the mathematics, adjust the layout, and rehearse the talk.

## Saving and sharing

| Format | When to use it |
| --- | --- |
| Editable QMD project | Revise the deck, collaborate, or reuse it in another course. Keep images, CSS, and HTML components at their original relative paths. |
| HTML presentation | Present, share with students, or publish on a website. The package includes the presentation scripts, math renderer, styles, and local assets. |

Check speaker notes and annotations before sharing. Recipients only need a modern browser to view the HTML presentation. Online videos and other remote resources still need a connection.

## Downloads

**Simple Shuyue 0.4.4 is a prerelease.** Back up the app and your decks before trying Mac build 190 or Windows Beta 20.

| Computer | Installer | Corresponding source | Release notes |
| --- | --- | --- | --- |
| Apple Silicon Mac, macOS 15 or later | [**Mac disk image** · 22.49 MiB](https://github.com/Biao-Math/Simple-Shuyue/releases/download/mac-v0.4.4-rc.190/Simple-Shuyue-0.4.4-build190-Apple-Silicon.dmg) | [Source and build scripts](https://github.com/Biao-Math/Simple-Shuyue/releases/download/mac-v0.4.4-rc.190/Shuyue-Mac-0.4.4-build190-source.zip) | [Build 190](https://github.com/Biao-Math/Simple-Shuyue/releases/tag/mac-v0.4.4-rc.190) |
| Windows 10 or 11, x64 | [**Light installer** · 15.31 MiB](https://github.com/Biao-Math/Simple-Shuyue/releases/download/windows-v0.4.4-beta.20/Simple-Shuyue-0.4.4-Windows-x64-Light-Setup.exe) | [Source and build scripts](https://github.com/Biao-Math/Simple-Shuyue/releases/download/windows-v0.4.4-beta.20/Shuyue-Windows-0.4.4-beta.20-source.zip) | [Beta 20](https://github.com/Biao-Math/Simple-Shuyue/releases/tag/windows-v0.4.4-beta.20) |

**Updating Shuyue**　In Mac build 177 or later and Windows light Beta 8 or later, open **Settings → Software updates** and choose **Check for updates**, then **Update now** or **Save and update**. Keep the Windows light edition in its original folder. Install manually on older versions or portable copies.

**New in Mac 190 and Windows Beta 20.** Paste screenshots with ⌘V or Ctrl+V in **Help → Send Feedback**. Save up to nine pictures with your draft. In Explorer, press Space to preview text, PDFs and static HTML decks. The visual editor follows table widths and pictures in columns more closely. Windows shows which components are loading and keeps recognized text when you stop dictation. See the platform notes above for testing limits.

### What’s new in 0.4.4

1. The selected Agent can search for pictures. Preview an image and choose Use this image to add a request to your draft. Approve an edit to import supported direct images from Wikimedia Commons and other supported sites. Save for offline use. In existing lessons, choose Import image into lesson.
2. On Windows, dictate a message using a microphone and an installed speech recognizer. Review and edit the transcript before sending.
3. The visual editor now displays more inline styles and colors. Check the final layout in presentation mode.
4. Mac 190 and Windows Beta 20 support up to 9 images per response in Send Feedback. Paste screenshots or select several with Choose File. Click a thumbnail to enlarge it or × to remove it. Save keeps text and images together on this device. Choose Submit, confirm the upload and review the form before submitting. Snipping Tool and delivery on physical Windows 10/11 devices still need verification.
5. Check for a new version in Software updates. When offered, click Update now or Save and update once to download, verify, install and reopen Shuyue. If saving fails, the update stops and your draft stays open.
6. Windows Beta 7 fixes a skipped command when opening a menu with ↓. Focus View and press ↓ to select Assistant, or press ↑ to start at the last available command.
7. On Windows, Paragraph is disabled in Source and Split views. Select a paragraph in Visual to use it. Page Settings works in all three views.
8. Shuyue Assistant no longer limits image sizes individually or per turn. Client and model limits may still apply. Attach PDFs, Word files, presentations and spreadsheets. Send scanned pages to models that accept images without running OCR. Click a filename to preview the content or select pages.
9. Pair with WorkBuddy or Kimi Work on this computer. Retrieve a task in the client, then review the reply, approve edits or undo them in Shuyue.
10. Windows can find local Codex and OpenCode programs or let you choose their paths.
11. Windows Setup now displays Chinese correctly. Browse or enter an installation folder and reuse it for upgrades.
12. Show a title in the outline and slide menu without taking up space on the slide.
13. Create a separate folder for a new document and its media.
14. Double-click a local HTML file in Explorer to preview it without running scripts.
15. With autosave on, named documents save after ten seconds of inactivity or before you start a render or presentation.
16. When you close or switch documents, Shuyue checks for unsaved changes and keeps edits made during a save.
17. Crop an image to a circle, flip it, rotate it or adjust its colors without changing the original.
18. Relink a moved or renamed video without losing its playback settings.
19. Fit a video to the remaining slide height while keeping its aspect ratio.
20. Export only selected video clips or keep the full videos included by default.
21. Fixed several other known issues.


Playback ranges do not remove the full video. To share only the selected ranges, see [Export clips only](manual/mac-guide.en.md#part-5).

Mac and Windows can connect to separately installed Codex and OpenCode command-line programs. On Windows, choose **View → Assistant → Agent settings** to detect a program or select its executable. Local OpenAI-compatible and ACP WebSocket services are still supported. Check the selected provider before sending course material, as it may use a remote model.

The assistant keeps readable text and sends scanned pages as images automatically. Click a filename to check page ranges. On Windows, use the paperclip to choose files. Keep the current model unless it explicitly rejects images.

[Pairing with WorkBuddy or Kimi Work](manual/mac-guide.en.md#part-6-7) is experimental. Sign in to a Work chat on this computer. Copy the pairing instructions once, then send the retrieval instructions to that same chat for **each turn**. Review edits in Shuyue before applying them. Both signed-in clients were tested on Mac. On Windows, a controlled client tested the local connection, images and edit review. Sign-in with the Windows products remains unverified.

## First steps

**Mac.** Open the DMG, drag Simple Shuyue to Applications, eject the disk image, and launch the app. A fresh installation downloads about 64 MB of components. Upgrades reuse verified components. This build is ad hoc signed and has not been notarized by Apple. macOS may block it.

**Windows.** Close the app and run the unsigned light installer. Enter a folder or click Browse. Upgrades reuse the saved location. If you installed Beta 3 in a custom folder, select it manually the first time. It downloads missing .NET 8 Desktop x64, WebView2 and Deno components. First launch may download another 23 MB for Pandoc and TikZJax. Check the installer against the SHA-256 list before running it.

**Switch to English.** If the Mac app opens in Chinese, press **⌘,** (Command and comma) to open Settings. Under **界面语言** (Interface Language), choose **English** and click **保存设置** (Save Settings). This leaves the language of the deck unchanged.

**Try the example.** On Mac, choose **Help → Getting Started → The Alexander Horned Sphere**. On Windows, choose **Help → The Alexander Horned Sphere**. Step through the construction on slide 4 and drag the red loop on slide 13. The 3D model requires WebGL 2. The app compiles the QMD, styles, figures and interactive components locally. The manual and quick start are available offline in English and Chinese.

Both apps verify components downloaded from npm. Once setup finishes, you can edit, compile, and present local decks offline. Use **Check for updates** in Settings to find newer builds for your platform. Existing QMD files, relative paths, slide IDs and annotations remain compatible. You can still present previously exported HTML.

## AI skill, source, and checksums

- **Mac build 190** · [Source and build scripts](https://github.com/Biao-Math/Simple-Shuyue/releases/download/mac-v0.4.4-rc.190/Shuyue-Mac-0.4.4-build190-source.zip) · [AI skill and examples](https://github.com/Biao-Math/Simple-Shuyue/releases/download/mac-v0.4.4-rc.190/shuyue-qmd-Mac-0.4.4-build190.zip) · [SHA-256](https://github.com/Biao-Math/Simple-Shuyue/releases/download/mac-v0.4.4-rc.190/SHA256SUMS)
- **Windows Beta 20** · [Source and build scripts](https://github.com/Biao-Math/Simple-Shuyue/releases/download/windows-v0.4.4-beta.20/Shuyue-Windows-0.4.4-beta.20-source.zip) · [Export the included AI skill and examples from Settings](manual/mac-guide.en.md#part-6) · [SHA-256](https://github.com/Biao-Math/Simple-Shuyue/releases/download/windows-v0.4.4-beta.20/SHA256SUMS)

This is the official download repository. GitHub’s automatic **Source code** archives for this repository contain the download pages, help, release records and license notices. For the application source, use the archives listed above. Original work is licensed under GPL-3.0-or-later.

[All releases](https://github.com/Biao-Math/Simple-Shuyue/releases) · [Third-party components and licenses](THIRD_PARTY_NOTICES.md)
