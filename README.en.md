# Simple Shuyue · 术曰

[简体中文](README.md) · [Downloads](#downloads) · [First steps](#first-steps) · [AI skill, source, and checksums](#ai-skill-source-and-checksums)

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

**Simple Shuyue 0.3.1 is a prerelease.** Back up your current app and decks before trying it. Mac and Windows builds are released independently.

| System | Download | Release notes |
| --- | --- | --- |
| Apple Silicon Mac, macOS 15 or later | [**Mac disk image** · 10.3 MiB](https://github.com/Biao-Math/Simple-Shuyue/releases/download/mac-v0.3.1-rc.82/Simple-Shuyue-0.3.1-build82-Apple-Silicon.dmg) | [Build 82](https://github.com/Biao-Math/Simple-Shuyue/releases/tag/mac-v0.3.1-rc.82) |
| Windows 10 or 11, x64 | [**Installer** · 115.2 MiB](https://github.com/Biao-Math/Simple-Shuyue/releases/download/windows-v0.3.1-beta.1/Simple-Shuyue-0.3.1-Windows-x64-Setup.exe) | [Beta 1](https://github.com/Biao-Math/Simple-Shuyue/releases/tag/windows-v0.3.1-beta.1) |
| Windows 10 or 11, x64 | [**Portable ZIP** · 115.8 MiB](https://github.com/Biao-Math/Simple-Shuyue/releases/download/windows-v0.3.1-beta.1/Simple-Shuyue-0.3.1-Windows-x64-Preview.zip) | [Beta 1](https://github.com/Biao-Math/Simple-Shuyue/releases/tag/windows-v0.3.1-beta.1) |

### Mac build 82

The visual editor, source editor, and split view share a text outline with slide numbers, titles, and indented vertical slides. Use **⌘F** to find text or formulas and **⌥⌘F** to replace them. Edit table cells in place, add a picture with **Insert → Image**, or choose your buttons in **Settings → Toolbar**.

Choose **Settings → Preferences → Appearance** to follow macOS or select a light or dark interface. The editing page stays light. Split preview and presentation use the deck’s own colors and backgrounds.

## First steps

**Mac.** Open the DMG, drag Simple Shuyue to Applications, eject the disk image, and launch the app. A fresh installation downloads about 64 MB of components. Upgrades reuse verified components. This build is ad hoc signed and has not been notarized by Apple. macOS may block it.

**Windows.** Run the installer, or extract the entire portable ZIP into a new folder and open `Windows-x64\SimpleShuyue.exe`. Both packages require [WebView2 Runtime](https://developer.microsoft.com/microsoft-edge/webview2/). The first launch downloads about 23 MB of components. The app is unsigned and Windows may show a warning.

**Switch to English.** If the Mac app opens in Chinese, press **⌘,** (Command and comma) to open Settings. Under **界面语言** (Interface Language), choose **English** and click **保存设置** (Save Settings). This leaves the language of the deck unchanged.

**Try the included example.** The sample deck is in Chinese. Open `index.qmd` and save a copy. Preview slide two, drag the slider to change the slope of a line, and use the arrow keys to step forward and back. The graph and text change together.

Both apps verify components downloaded from npm. Once setup finishes, you can edit, compile, and present local decks offline. Use **Check for updates** in Settings to find newer builds for your platform. If you use 0.3.0, download the new build from this page.

## AI skill, source, and checksums

- **Mac build 82** · [AI skill and examples](https://github.com/Biao-Math/Simple-Shuyue/releases/download/mac-v0.3.1-rc.82/shuyue-qmd-Mac-0.3.1.zip) · [SHA-256 checksums](https://github.com/Biao-Math/Simple-Shuyue/releases/download/mac-v0.3.1-rc.82/SHA256SUMS). The DMG includes the matching source and build scripts in `Shuyue-0.3.1-build82-source.zip`.
- **Windows Beta 1** · [AI skill and examples](https://github.com/Biao-Math/Simple-Shuyue/releases/download/mac-v0.3.1-rc.63/shuyue-qmd-Mac-0.3.1.zip) · [Source and build scripts](https://github.com/Biao-Math/Simple-Shuyue/releases/download/windows-v0.3.1-beta.1/Shuyue-0.3.1-build63-source.zip) · [SHA-256 checksums](https://github.com/Biao-Math/Simple-Shuyue/releases/download/windows-v0.3.1-beta.1/SHA256SUMS). The skill is shared with Mac build 63. It retains its original filename and has a [separate checksum](https://github.com/Biao-Math/Simple-Shuyue/releases/download/mac-v0.3.1-rc.63/SHA256SUMS).

This is the official download repository. GitHub’s automatic **Source code** archives for this repository contain the download pages, release records, and license notices. For the application source, use the archives listed above. Original work is licensed under GPL-3.0-or-later.

[All releases](https://github.com/Biao-Math/Simple-Shuyue/releases) · [Third-party components and licenses](THIRD_PARTY_NOTICES.md)
