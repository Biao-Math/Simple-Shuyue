# Shuyue Help

[简体中文](mac-guide.md) · [Downloads](../README.en.md#downloads) · [Getting Started](mac-tutorial.en.md)

<a name="part-1"></a>

1. [Installation and updates](#install)
2. [Files and projects](#files)
3. [Views and preferences](#workspace)
4. [Editing slides](#part-2)
5. [Equations, definitions and theorems](#part-3)
6. [QMD and Split view](#source)
7. [Themes and styles](#part-4)
8. [Images, video and Vizzy](#part-5)
9. [Fragments and slide order](#steps)
10. [Presenting and checking layout](#present)
11. [Working with the assistant](#part-6)
12. [Troubleshooting](#faq)
13. [Keyboard shortcuts](#part-7)

<a name="install"></a>

## Installation and updates

On Mac, choose **Help → Getting Started** and click **The Alexander Horned Sphere**. On Windows, choose the example directly from **Help**. Select slide 13, open **Preview** and drag the red loop to either fork. On slide 14 choose **Move a** to follow the smaller loop. For a first writing exercise, open **Getting Started** at the top of this guide.

<a name="install-mac"></a>

### Mac

Use a Mac with Apple silicon and macOS 15 or later. Check **Apple menu → About This Mac** for your chip and system version. Allow extra space for the first download.

<a name="install-1"></a>

#### Install the app

1. In the [Simple Shuyue download center](https://github.com/Biao-Math/Simple-Shuyue), open the Mac release. Download the file ending in `Apple-Silicon.dmg`. Installation does not require the source archive.
2. Open the disk image. Drag **Simple Shuyue** onto **Applications** in the same window.
3. Wait for copying to finish, eject the disk image in Finder, then open Simple Shuyue from Applications.

<a name="install-2"></a>

#### First launch

If asked to install offline components, choose **Download and Install**. A full first download takes about 64 MB. The app verifies the components and reuses any valid copies. You can then edit, preview and export local lessons offline. You do not need to install Quarto or Node.js separately. Online resources and some assistant connections still need a network.

<a name="install-3"></a>

#### Check for updates

1. Press **⌘,** and open **Software updates**. Check the installed version and build.
2. Click **Check for updates**. If a newer Mac build is available, review its version, release status and notes before downloading.
3. Click **Update now** once. Shuyue downloads the full update, checks its signature, replaces the app and reopens it. You can cancel during the download. If you have unsaved changes, click **Save and update**. A failed save stops the update and keeps your draft open.
4. After Shuyue reopens, check the version in **Software updates**. Follow any prompts to prepare missing runtime components.

**If you only see Download**　Older apps and releases without signed update information require a manual installation. Back up the course and its resources, save and quit. Open the new disk image, drag Simple Shuyue to Applications and confirm replacement. Eject the image and open Shuyue from Applications.

When Shuyue detects a previous installation after an upgrade, it shows a numbered list of changes once. Expand **What’s new** in **Software updates** to read the list again offline. On either platform, **Check for updates** requests the latest information from GitHub. You can read the changes before choosing whether to download and install the new version.

<a name="install-4"></a>

#### Verify the installation

A fresh installation opens the English demonstration **The Alexander Horned Sphere**. An upgrade can reopen the file you were using. Use **Help → Getting Started → The Alexander Horned Sphere** to visit the example without replacing your work. Try the three steps on slide 4. The interactive 3D figures need WebGL 2. Close Preview to return to editing.

![The first split on the horned sphere, with three construction steps on the right](help-images/alexander-construction.png)

*On slide 4, choose 1, 2 and 3 under the model to reveal the lesson text on the right.*

Slide 3 shows the red loop. Follow the link below the diagram to read Alexander’s 1924 paper online.

The shorter slope exercise remains available as `index.qmd` in `Courses`. Open its second slide and move the slider to change the slope of the line.

<a name="install-5"></a>

#### Installation problems

- **Installation failed.** Check available space and access to `registry.npmjs.org`. Choose **Retry** or reopen the app. Verified components can be reused.
- **macOS cannot verify the developer.** This preview build has a local signature and has not been notarized by Apple. Check the release source and SHA-256 checksum, then consult [Apple’s instructions for opening Mac apps safely](https://support.apple.com/en-us/102445). Stop if macOS reports that an app is damaged or harmful.
- **Cannot check for updates.** Check the connection or browse the releases directly. A failed check leaves the installed copy in place.

<a name="install-windows"></a>

### Windows

These steps apply to x64 PCs running Windows 10 or 11. Download the installer ending in `Light-Setup.exe` from the [official download page](https://github.com/Biao-Math/Simple-Shuyue). The installer is unsigned. Check its source and SHA-256 checksum before running it.

#### Install the app

1. Open the [Windows releases](https://github.com/Biao-Math/Simple-Shuyue/releases) and choose the file ending in `Windows-x64-Light-Setup.exe`. Verify the checksum against `SHA256SUMS`.
2. Save and close the editor before upgrading. Run the installer for your user account. Enter a path or click Browse to select a writable empty folder or the existing installation. Setup reuses the last recorded path. If you chose a custom folder in Beta 3, select it again when upgrading. Changing the path does not remove the previous folder. It checks for the .NET 8 Desktop Runtime, WebView2 and Deno and downloads missing components.
3. Open **Simple Shuyue** from Start. Keep the network available until offline setup finishes.

#### First launch and offline work

On first use the app may need about 23 MB for Pandoc and TikZJax. Preview a local lesson, then try it again offline. A webpage or streaming video in a lesson still uses its original service. For a local demonstration, open **Help → The Alexander Horned Sphere**.

Starting with Windows Beta 12, the app starts WebView2 while it verifies local components. The window shows which step is pending. After startup, open `%LOCALAPPDATA%\Simple Shuyue\startup.log` to check cumulative milliseconds for the most recent run. `local-service` and `WebView2` overlap. Read `editor-ready` for the total up to editor initialization.

#### Check for updates

1. Press **Ctrl+,**, select **Software updates** and click **Check for updates**. Review the version and release notes.
2. For the light edition in its original installation folder, click **Update now** or **Save and update** when offered. Shuyue verifies the update, installs it in place and reopens. If saving fails, your draft stays open. Check the original before retrying. Native Windows installation and restart are still being tested.
3. For portable copies, older apps or releases without signed update information, use the download link. Back up the course and its resources, save and quit. Run the light installer in the original installation folder.
4. Reopen Shuyue and verify the version and a local preview.

#### Installation problems

Close any other Shuyue windows if the installer reports a running instance. For a component failure, check network access and permissions, then retry. The installer records details in `%TEMP%\SimpleShuyue-install-error.log`. If the update check cannot reach GitHub, use the releases link above.

<a name="files"></a>

## Files and projects

A `.qmd` file holds the words, equations and slide structure. Images, stylesheets and interactive components usually sit beside it in subfolders. Use **File** to work with one document or open a whole course.

| Action | Course folder | One document |
| --- | --- | --- |
| Create | New Project | New File |
| Open | Open Project | Open File |
| Return | Recent Projects | Recent Files |

**New Project** creates a named folder with an editable first slide in `lesson.qmd`. Use `assets/` for pictures and `components/` for interactive figures. Opening an existing folder leaves its lesson files in place.

<a name="files-1"></a>

### Create a presentation or a math document

Choose **File → New File**. Enter a filename and title. Choose a presentation for slides or **Math Document (QMD)** for continuous text. Check the folder and click **Create**. The current project folder is the starting location when a project is open.

Both types create just a QMD by default. To keep your media beside the document, select **Create a separate folder for this document** before clicking **Create**. For example, a document named `Limits` gets a folder with `Limits.qmd`, `assets/` and `components/`. If the folder already exists, choose another name or cancel. To set up a course workspace, use **File → New Project**.

<a name="files-2"></a>

### Open a file or project

Choose **File → Open File** to select one QMD. In **Recent Files**, check the parent folder to tell two files named `Lecture 1.qmd` apart. **Recent Projects** restores a folder, its expanded directories and its previous document. If that document is missing or the folder is empty, the current draft stays open. Check the active filename before saving.

If a recent item has moved, locate it again or remove its entry. For a disconnected drive, cancel and reconnect the drive. Clearing either list leaves files and folders on disk.

#### Switch documents in Explorer

1. Expand **Explorer** below **Outline**. Opening a file normally shows the nearest enclosing workspace with a `.shuyue.json` file, or the document folder if there is none.
2. To see related lessons together, use **File → Open Project** and select their common folder. The workspace records its view in `.shuyue.json`.
3. Click a disclosure arrow to expand a folder. Click once to select a file. Double-click a QMD or press Enter to open it. The editor and outline switch together.

When prompted, choose **Save and Continue** to save the current document before switching, **Don’t Save** to discard unsaved changes, or **Cancel** to keep editing in place. If saving fails or you edit during a save, the current document stays open. Review the draft and save again before switching.

![Explorer with two lessons and a shared figures folder](help-images/en-explorer.png)

*Double-click the second QMD to switch lessons. A single click selects it.*

On Mac, **File → Show Current File in Finder** selects the QMD being edited, even when Explorer shows another project.

To locate a different item, right-click the file in Explorer and choose **Show in Finder**. Choose **Open in Finder** on a folder to browse it or on a blank area to browse the workspace root. These actions leave unsaved changes and the active document in place.

#### Preview files in Explorer

Select a file in Explorer and press Space, or right-click it and choose **Preview**. Press Space or Esc to return to the tree. Your open document and unsaved changes stay in place. Double-click or press Enter to preview other files or open a QMD for editing. Press Space on the current QMD to read the unsaved draft.

- **Slides and web pages**　Open an `.html` or `.htm` file up to 32 MB. Use the left and right arrows to page through Shuyue and Reveal.js slides with all steps visible. Choose **View source** to inspect the original. Keep the presentation folder together so preview can find images and CSS in the same folder or its subfolders.
- **Text**　Read the source of TXT, Markdown, QMD, CSV, LaTeX, CSS, JSON, YAML and similar files up to 8 MB on disk. Supported encodings include UTF-8, UTF-16 with a byte order mark and common GBK Chinese text. Scroll to read longer files. Use the bottom arrows when the preview is split into sections.
- **PDF and office documents**　Files can be up to 32 MB. Turn PDF pages and click a page to zoom in or out. Word, PowerPoint, Excel and OpenDocument previews show up to 120 KiB of extracted text. Images, complex layouts and some tables may be missing.
- **Pictures**　Preview PNG, JPEG, GIF, WebP and SVG images up to 16 MB. Previewing a file does not insert it into a slide or send it to the assistant.

Static HTML preview typesets common equations locally and disables lesson scripts and external requests. If the page has no static content, you can read its source. Open the original QMD and rehearse to check all equations, animation and interactions. Drag trusted local HTML to an [insertion line](#part-5) to insert a widget.

#### Manage files and their references

Select a folder or a file in it, click the file icon with a plus, type `Lecture 2` or `Lecture 2.qmd` and press Enter. Use another name if it is taken. Press Esc to cancel. You can also right-click a folder or empty space. **Add Slide** in Outline adds a page to the open file.

To keep the original, use **Copy** and **Paste** in the destination folder. Dragging between folders moves the original. Resolve name conflicts before proceeding.

When moving or renaming a resource, inspect the list of documents that refer to it. Keep relative path updates enabled and continue. Use Undo immediately afterward to revert the move and reference changes together. Move any files loaded by a component at runtime with it.

![Explorer lists two documents that use a renamed SVG](help-images/en-explorer-references.png)

*Review both documents before renaming the shared image.*

Review the references before deleting anything. To recover a deleted file, check Trash or the Recycle Bin. Version history belongs to the old path and does not follow a renamed or moved QMD automatically.

<a name="recovery-1"></a>
<a name="recovery"></a>

### Save or make a copy

Choose **File → Save** or press **⌘S** on Mac or **Ctrl+S** on Windows. **File → Save As** saves the current draft under the name and folder you choose. Keep the `.qmd` extension. Subsequent saves go to the new file. Cancelling leaves the original active. Make a copy before editing if you want to preserve the original exactly.

Copies in one folder can share assets. When saving elsewhere, Shuyue copies recognized dependencies. If a name conflicts or a resource cannot be copied safely, use an empty folder or correct the reference first. Check links to other documents and files loaded dynamically. To hand over the editable lesson, see [Export editable source](#exchange-4).

<a name="recovery-2"></a>

### Change autosave settings

Autosave is on by default. For a named document, Shuyue writes changes to the file ten seconds after your last edit. Each edit restarts the timer. If you start a manual render or presentation sooner, Shuyue saves first. Background layout checks never trigger a save.

Edits made during a save stay in the draft. If the file on disk has also changed, review both versions. Use **File → Save As** to keep both.

Open **File → Version History** to turn autosave on or off. With autosave off, save manually. Shuyue still keeps a local recovery draft for named files.

<a name="recovery-3"></a>
<a name="recover-quick"></a>

### Recover an earlier version

In the visual editor, format one word as inline code and add a link to another word. Undo once to remove the link. Undo again to remove the code formatting.

For a recent edit, use **Edit → Undo**. To go further back, choose **File → Version History**, select a disk backup or unsaved draft and inspect the text. Restore it to the editor. Autosave pauses while you check the result. Save As keeps both versions. Save replaces the active file.

<a name="recovery-4"></a>

### Restore an unsaved draft

If an unsaved draft appears at startup, read the preview before restoring it. Save manually after checking it. Cancel opens the disk version and leaves the draft available in Version History.

<a name="exchange-1"></a>
<a name="exchange"></a>

### Import Beamer slides

Save first. Choose **File → Import Beamer** and select a UTF-8 `.tex` source. Select the referenced pictures together, each up to 16 MB. If two folders contain images with identical names, rename them and update the TeX references first. Review the slide count, matched pictures and conversion warnings, then choose the new QMD filename and folder. After import, check custom commands, overlays, mathematical environments, notes and diagrams against the original.

<a name="exchange-2"></a>

### Bring in lessons and resources

Use **File → Presentation Resources** to import a local image, CSS or HTML file. Clear the immediate insertion option to keep the file for later. Shuyue copies the file into `assets` or `components` and chooses a new name on conflict. Open the same dialog to reuse it.

#### Assemble lessons in order

Open the main document. Drag another QMD from Explorer to the upper or lower half of an Outline row. The line marks the position before or after the **whole slide**. To insert a lesson between slides 2 and 3, release when the line appears below slide 2. Undo removes the reference and leaves the child file alone.

In Visual, use the top or bottom half of the canvas. In QMD or Split, follow the source insertion line. If there is no line, cancel the drag. Dropping a file on another folder in Explorer moves it there.

To write the reference yourself, put this line between blank lines, without code fences. Start the next main slide with a new slide heading.

```qmd
{{< include "Week 2/Parallel lines.qmd" >}}
```

Keep child files beside the main file or in subfolders. Use a unique ID for each slide. Avoid cycles and self-references. Save the child before rendering the main document.

In **Split**, click **Render**. Expand the child in Outline to inspect its slides. Three pages inserted after page 2 form a vertical group on pages 3–5. Press Next through the group to return to the parent on page 6. Previous returns to page 5.

Click **Sources** at the bottom to check the order and line numbers. **Main L21** locates a reference on line 21. Choose **Open source** to edit a child. Save it, return to the parent and choose **Sources → Recompile**.

![Sources with the origin of each page, line links and a title conflict](help-images/en-include-sources.png)

*Select a line to find the reference in the main document.*

A child can set its own theme, language and sizes. Missing values inherit individually. For example, with a parent font size of 30 px and line height of 1.4, a child specifying just 29 px keeps the 1.4 line height. Returning to the parent restores 30 px. The main document controls the overall title, canvas, slide level and navigation. Check **Sources** for conflicts. Relative paths start at the document that declares them.

#### Footnotes and endnotes

Place the caret after the word you want to annotate. Choose **Insert → Note (Footnote or Endnote)**, enter the text and select the position. With a selection, the marker follows the selected text. One undo restores both text and position.

![Insert Note with a text field and two placement choices](help-images/en-insert-note.png)

*The placement applies to every note in this presentation.*

In **File → Document Settings → Page**, choose the note position next to the footer. Footnotes appear below the slide text and above the footer. Endnotes share a final slide in Outline and are the default for older decks. Long notes can scroll. The main file controls placement throughout an assembled deck. A child opened alone uses its own choice.

For an inline note, write `Take two points.^[Their horizontal coordinates differ.]`. You can also define the note separately.

```qmd
Take two points.[^step]

[^step]: Their horizontal coordinates differ.
```

Edit definitions in QMD. In the presentation, click a number to read the note and its return arrow to go back. Moving notes preserves the footer, speaker notes and bibliography.

For a private drafting reminder, **Insert → Source Comment** adds a separate HTML comment that you can edit in QMD. Comments can survive in exported HTML source. Keep sensitive information out of them.

#### Cite a BibTeX entry

1. Place the caret in the body and choose **Insert → Citation**. A linked library opens automatically. For a new link, select a local `.bib` file or choose **Other Path** and enter a relative path such as `books/refs.bib`. You can also cite an existing CSL JSON file.
2. Search by title, author, year, DOI or key. Select an entry and press Return or choose **Insert Citation**. The first citation links the library. In a child lesson, select **Use parent library** to enter a verified key from the parent.
3. Select **Add a final references slide** to generate a list. An existing `#refs` section is reused. You can also add a list later with **Insert → Bibliography**. Render the document to see the citation and the list of works you cited.

![Search, entry details and citation example](help-images/en-insert-citation.png)

*Choose an entry on the left and check the title on the right. Render the lesson to check the final formatting.*

**Quick citation.** Type `[@` in the body in QMD or Split view. Narrow the list by author, title, year or citation key. Use ↑ and ↓ and press Return, or click an entry. The editor completes `[@example2025]` and reuses an existing closing bracket. Escape dismisses the list and leaves your typing intact. Type `@` alone for a cross-reference to a theorem, definition or labeled display equation in this draft. If the folder contains a single `.bib` file and no library is linked, choosing an entry links that file. Quick citations leave the slide count unchanged. Use **Insert → Bibliography** for a final slide.

**Switch libraries.** Use the upper-left menu to choose another `.bib` file or enter a subfolder. Paths are relative to the document, so you can distinguish files with the same name. Browsing leaves the document unchanged. Citing an entry from another library keeps earlier links and checks for duplicate keys. Choose **All linked libraries** to search across them. Select a specific library before adding an entry.

**Add references.** Choose **New Entry** to enter the title, authors and year. Use **More fields** for pages or volume. In the same view, choose **Paste References** or **Choose File…** to import one or more entries. The app detects RIS, BibTeX and CSL JSON from the content. Review the fields and any duplicate warnings, then select the entries to add. Confirming the first addition creates `references.bib` beside the document by default. The original RIS file stays unchanged. The document uses the saved `.bib` for rendering. Existing CSL JSON libraries support lookup and citation.

For editable entries, choose **Edit** to switch between **Fields** and **BibTeX source**. Existing keys stay unchanged.

**Add to Library** and **Save Changes** write to the bibliography. Return to the list to insert a citation. One undo removes the new mark, link and optional references slide together. It leaves saved entries in the library. You can manage records without a text caret and reopen the library at a valid insertion point later. If the file changes in another program, reload it before choosing an entry.

For source editing, add `bibliography: refs.bib` to the YAML header. Cite an actual key, for example `[@example2025]`. Add this empty block where the list should appear.

```qmd
## References {#works-cited}

::: {#refs}
:::
```

**Choose a citation style.** In **File → Document Settings → References**, select **Author and year (default)**, **Numbers (IEEE)** or **GB/T 7714–2015 (numeric)**. Compare the in-text citation and reference entry for the same work. The sheet identifies a sample if there is no usable record. Apply, save and recompile. Your keys and library records stay intact.

**Use a journal style.** Choose **Import Style…** and select a local `.csl` file. If Shuyue asks for a companion file, select the missing file or select both together. Cancel to leave the lesson unchanged. Apply saves the style with the document using relative paths. Keep those files with the editable source. BibTeX, RIS and CSL JSON supply bibliographic records. EndNote `.ens` styles cannot be imported directly.

Preview the citations and reference list. Use **Sources** to locate a missing key, fix it and render again. A child may use a separate library. If it inherits the parent library and has no reference block, its citations join the parent list.

<a name="exchange-3"></a>

### Export a presentation

Choose **File → Export → Presentation for students**. Speaker notes and referenced lesson ink are off by default. Select them only when needed. Export browser annotations separately. Click **Export ZIP**, extract the entire archive and open `index.html`. Keep the adjacent resource folders with it.

The package includes full videos by default. To share only the selected ranges, check **Export clips only, exclude originals** before exporting. See [Images, video and Vizzy](#part-5) for the limits.

Export includes current unsaved changes and reads the saved versions of child files. It keeps formatted references and omits the original bibliography. List local pages used only as links in the YAML, for example `resources: [home.html]`. Check that their dependencies are present. Re-export older presentations to apply the slide color scheme in Safari. Custom CSS that follows the system appearance still takes effect.

To withhold a solution slide, use its **Visibility → Excluded** option or add `visibility="excluded"` inside the heading attributes. At least one page must remain. Shuyue removes excluded slides and their exclusive resources before presentation export. Hidden slides still have content in the HTML. Uncounted slides still play. Other renderers may ignore Shuyue’s exclusion option.

Before sending an archive, inspect visible references, shared files, comments and document-wide assets. If the exporter cannot safely remove raw HTML notes, check the warning and the source. After exclusions, only ink associated with explicit, retained slide IDs can be kept.

<a name="exchange-4"></a>

### Export editable source

Choose **File → Export → Source files for editing**, then **Export ZIP**. The archive includes QMD, all slides and speaker notes, included documents, bibliographies, referenced resources and render settings. Extract it fully. Choose **File → Open File** and open the main QMD with its folders in their original relative positions.

To leave full videos out of the editable archive, check **Export clips only, exclude originals** before exporting. Review the [clip limits](#part-5) and check the extracted video files before sharing.

<a name="exchange-5"></a>

### Test offline playback

Extract the presentation to a new folder. Disconnect from the network and try the equations, pictures and interactive figures. Mapped libraries are local to each computer. Configure them on the target machine. Check any assets loaded by scripts, as well as links and videos.

<a name="workspace"></a>

## Views and preferences

<a name="workspace-1"></a>

### Switch editing views

Use **View** or the toolbar. **Visual** lets you edit titles, text, equations, tables and columns directly. **QMD** shows the entire source, including YAML, labels and macros. **Split** puts the source beside a compiled view. All three use the same draft.

<a name="workspace-2"></a>

### Resize panels and zoom the canvas

Open or hide the sidebar, notes and assistant from **View**. When a fine line appears between panels, drag to resize. Double-click a divider to restore its default. The line disappears when you move away. You can resize the editor and preview, notes and toolbar groups this way.

Click either Outline or Explorer to collapse it. With both expanded, drag the top edge of Explorer. Double-click to split the space evenly. Tab to the divider, use Up or Down for small adjustments and press Enter to reset.

Use **Zoom In**, **Zoom Out** or **Fit to Window** to change the editing view. For the dimensions of the presentation, choose **Format → Canvas Size**.

<a name="workspace-3"></a>

### Set the interface and document languages

On Mac, press **⌘,** to open **Shuyue → Settings…**. Expand **Toolbar** under **General** to change the buttons. Under **Offline Resource Mapping**, open **Manage local folders**. Cancel discards unsaved preferences. To configure the assistant, choose **Assistant & Agents → Open Agent Settings**.

In **Shuyue → Settings… → General** on Mac or **Edit → Preferences → General** on Windows, choose English or Chinese. The interface language sets the default for new documents. The guide opens in that language. Use the language link at the top to read the current chapter in the other language.

**Format → Presentation Language** sets generated theorem names and cross-references in the open lesson. The words you wrote stay as they are. Choose the theme for new decks in General and the current theme in **Presentation Theme**. Light and dark appearance settings affect the workspace.

<a name="part-2"></a>

## Editing slides

<a name="part-2-1"></a>

### Add, copy, move and delete slides

Select a slide in the outline and click the plus in its header or choose **Insert → New Slide**. Type over the selected title. The plus above the canvas inserts content into the current slide. The plus in Explorer creates a file.

**Show a title only in the outline.** You can give a full-slide diagram a name for navigation.

1. Select the slide and choose **Format → Page Settings → General**. Check **Show title only in outline**.
2. Keep the existing title or enter *Experimental setup* in **Outline name**, then click **Apply**. The outline and slide menu show the name. The slide reserves no space for the title.
3. Return to the same field to rename the slide. To display the title again, clear the checkbox and click **Apply**. If a slide already has a separate menu name, decide which wording to keep before combining the two.

![Outline name in Page Settings](help-images/en-outline-title.png)

*Keep visibility set to Show. Experimental setup appears in the outline and the slide menu.*

The QMD heading is `## {#fig data-menu-title="Experimental setup"}`. Keep the original heading level and slide ID. The slide still appears in the presentation.

Right-click a title or use the three dots next to it. Choose **Insert Slide Above** or **Insert Slide Below** for a particular position. **Duplicate Slide** selects the copy. **Move Up** and **Move Down** move a slide one place. **Delete Slide** is unavailable on the last remaining slide.

![Outline menu with page actions and visibility options](help-images/en-slide-menu.png)

*The first slide can move down. It is already at the top.*

To change another slide while staying on this one, set its visibility from the outline. For the current slide, use **Format → Page Settings → General**. Both controls change the same QMD heading attribute. Undo reverses the change.

| Visibility | Effect in a presentation | Outline |
| --- | --- | --- |
| Show | Present and count the slide. This clears the override. | No mark |
| Hide | Skip the slide during playback. Its contents remain in HTML. | Crossed-out eye |
| Exclude | Omit the slide from preview and the presentation package. Keep it in the editable source. | Crossed-out page |
| Uncounted | Show the slide without counting it. | No mark |

![Visibility control in Page Settings](help-images/en-page-visibility.png)

*Choose Exclude for an answer slide that must stay out of the presentation HTML.*

When `slide-level: 1` is set, only a level-one heading starts a new slide. Set visibility on that heading.

<a name="part-2-2"></a>

### Write, style and replace text

Click the title or a paragraph to type. To style a phrase, select it within one paragraph and click **Aa** or choose **Format → Text Style…**.

![The Aa button beside the bold and italic controls](help-images/en-font-toolbar.png)

*Select text before opening Text Properties.*

**Inherited** follows the enclosing style. A local value applies to the selection. **Mixed** means values differ across it. Change only the properties you need, then click **Apply**. A unitless size such as `24` means `24px`. Each reset arrow restores inheritance for one property. **Cancel** discards the changes.

![Text Style showing inherited font family, size and color](help-images/en-text-properties.png)

*You can set the color while leaving the font family and size inherited.*

In **Edit → Find and Replace**, choose both text and math, text only or math only. Check matches with the arrows. **Replace** changes the current match. **Replace All** changes every match within the chosen scope. Use Undo to reverse the replacement.

#### Find a variable in QMD or Split view

Press ⌘F on Mac or Ctrl+F on Windows. A search for `a` initially covers the whole source, including folded text, identifiers and notes. Click **Math only**. The results now include inline and display formulas and supported math environments. They skip prose, code examples and slide identifiers. Inside a theorem only the math is searched.

![Source find widget replacing a with b and Math only selected](help-images/en-source-math.png)

*The same scope applies to finding and replacing.*

Press Enter or Shift+Enter to review occurrences. Expand the replacement field, type `b` and replace one or all. On Mac, ⌘Enter in the replacement field replaces all matches. Control+Enter in the search field inserts a line break. Esc returns to the text. The next search starts with the whole source.

<a name="part-2-3"></a>

### Edit a table

Use **Insert → Table**. Fill the header and the rows below it. Tab goes to the next cell and Enter moves down a row. Click a cell to add a row below or a column to its right. You can delete the current data row or column while leaving at least one of each. The header stays in place. Alignment affects the whole column, including its header. Click **Done** when finished.

Once the page has rendered, regular pipe tables use the rendered column widths, alignment, row fills and borders. A selected cell shows an editing outline. Finish editing to check wrapping. Compare merged cells, HTML tables and complex CSS in the presentation.

<a name="part-2-4"></a>

### Work in two columns

Select the edges of one or more blocks, then choose **Insert → Columns**. The blocks move into the left column. Drag material to the right one or use the plus there to add text.

With a text cursor instead, **Columns** opens a dialog for new content. Replace both examples with QMD and enter the left width. A value of `40` gives the right column 60%. Click **Insert** and edit either side on the canvas.

For a picture beside text, keep the nested blocks and the linked stylesheet together. A picture such as `![Map](assets/map.jpg){height=132px}` keeps its height when you edit only the caption. Check the caption below the picture and the text beside it after rendering. Step numbers and resize handles appear only in the editor.

<a name="part-2-5"></a>

### Write speaker notes

Open **View → Speaker Notes** and type under the slide. Notes belong to that slide. By default the presentation export omits them. The editable source includes them. Check the export options before sharing.

<a name="part-2-6"></a>

### Select, move and group blocks

Click an edge to select the entire block. Shift-click the last edge in a range. To add or remove individual blocks, hold ⌘ on Mac or Ctrl on Windows while clicking. Selecting a group selects its contents as a unit. To delete one item inside it, select only that item's edge and press Backspace or Delete.

![A paragraph and its equation selected on the canvas](help-images/en-block-selection.png)

*Drag either selected edge to move both blocks in source order.*

Drag any selected edge until the insertion line shows the destination. You can move blocks into an empty column, across columns or back into the main text. To change slides, hold over a title in the outline until the canvas changes. Move to the destination and release. Esc cancels a drag. Undo restores both slides.

Choose **Group** from the shortcut menu or **Edit → Group Content Blocks**. The group starts at the first selected item. Its contents stay editable. Select its outer edge and choose **Ungroup** to remove that level.

**Arrange consecutive blocks**

Select adjacent blocks at the same level or the outer edge of a group. Choose **Arrange…**. Use a row to put items side by side or a column to arrange them vertically. Align a row at its top, center or bottom. Align a column at its left, center or right. This leaves paragraph alignment alone.

![Arrange Blocks dialog showing column alignment and spacing](help-images/en-block-arrangement.png)

*A column needs spare height to display gaps. Adjust its height or leave it blank to fit the content.*

**Even gaps, flush ends** distributes all spare space between items. **Even gaps, space at ends** leaves half a gap at either end. Click **Apply**. Select the outer edge later to revise the settings or use **Remove Arrangement** to keep the content and its fragments in source order.

**Style a block with the quick toolbar**

Click the edge of a paragraph, display equation or theorem to show the toolbar at the top right. Click inside the text or equation to edit it directly. A single click on an image selects it. To change its description, click the first icon and choose **More Settings…**, or right-click the picture and choose **Image Options…**.

Click a text box edge to format the whole block, or drag across the words you want to change. Click − or + repeatedly to adjust the size. Click **B**, **I** or **U** to toggle bold, italic or underline. Click the **A** with a colored bar to choose a text color. **Default Color** restores the inherited color. For alignment and line spacing, select the paragraph edge and choose **More Settings…** under the first icon.

![Text toolbar showing the size controls, bold, italic, underline and text color](help-images/quick-type.png)

*One click on + changes 100% to 105%. Sizes in px or pt change by 1 unit per click. Sizes in em or rem change by 0.05 units.*

The first icon opens **Borders and Shading…** for all blocks. For display equations, **Small**, **Medium** and **Large** set the size to 85%, 100% and 115%. For images and Vizzy components, choose 50%, 75% or 100% width. Images, videos and Vizzy components that support cropping show **Crop** beside the first icon.

![The Vizzy toolbar with Crop, width, Borders and Shading, Reset Demo and More Settings controls](help-images/en-quick-tools.png)

*Resizing preserves the current step. Reset Demo reloads the component and is available only for Vizzy.*

Use the three dots to duplicate the block or save it as a template. The trash button removes the block. Press ⌘Z on Mac or Ctrl+Z on Windows to restore it. Select several blocks to group or arrange them. Right-click for automatic layout and custom equation sizes where available.

**Borders and shading**

The green editing outline disappears in presentation mode. For a visible border, select an edge and choose **Borders and Shading…**. Try **Thin frame** around a definition or **Shading only** under a key sentence. The same window offers a Reveal frame, a left accent and a rounded tint.

![Borders and Shading with the Rounded tint preset and preview](help-images/en-block-appearance.png)

*An empty field follows the preset. Check the preview, then click Apply.*

With several blocks selected each gets its own frame. For one shared frame, group the blocks first and style the group. To remove the effect choose **Clear borders and shading** and apply.

**Fit content**

Use **Fit Text** for a short heading. **Stretch to Fit** fills the remaining height with one standalone image, keeping its proportions. Use the handles for cropped images, images in columns and those with a specific height or horizontal position. **Restore Text Size** or **Restore Image Size** removes automatic fitting. For a display equation use **Equation Size… → Fit to width**. Check the result with captions and all fragments visible.

**Copy to another slide or file**

Copy the selection. Open the destination in this window, select the preceding block and paste. You can also right-click an empty slide or column. The pasted copy is selected. Conflicting IDs get new suffixes and internal references follow them. The destination keeps its theme. Images and local Vizzy resources are copied as needed without overwriting namesakes. If an asset is missing, restore it in the original project and retry. Undo removes the inserted blocks and leaves any copied resources available.

| Right-click here | Useful actions |
| --- | --- |
| Selected text | Cut, copy, paste, change font or color |
| A block | Copy, duplicate, style, save a template or delete |
| An equation | Edit, resize, copy LaTeX or convert between inline and display when available |
| An image | Replace, crop, restore or locate the file |
| An empty area | Paste or insert text, an equation, an image or Vizzy |

<a name="part-2-7"></a>

### Reuse a content template

Select a block or group and choose **Save as Template**. Give it a name and choose any accompanying stylesheets. The template and its local resources stay on this computer.

In the destination, click the block that should precede the copy and choose **Insert → Content Template**. Select the template and click **Insert**. Rules that cannot be restricted to the inserted content are skipped by default. Loading them as written can change the entire lesson. Edit the new copy independently. Undo removes the insertion and keeps any imported asset files.

<a name="part-3"></a>

## Equations, definitions and theorems

<a name="part-3-1"></a>

### Insert math in a sentence

Click inside the paragraph or select text to turn into math. Choose **Insert → Inline Math**, type LaTeX and press Enter. Click the equation to edit it.

<a name="part-3-2"></a>

### Display an equation on its own line

Click the preceding paragraph and insert display math from the Insert menu. On Mac you can also press Control+Shift+M. Type the formula without dollar signs. Enter accepts it and Esc cancels. Undo also cancels a new empty field. After leaving the field, Undo can step back through pauses of about a second, pasted text and terms separated by operators such as `+` and `=`.

In **File → Document Settings → Fonts & text**, change the display equation size for the whole lesson. The default is 100% of the surrounding size. Enter `26` for 26 pixels or `110%` for a ten percent increase. Clear the value to inherit again. Explicit sizes on individual equations stay in effect.

Right-click one equation and choose **Equation Size…**. Presets include `tiny` (50%), `small` (85%), `normalsize` (100%) and `large` (120%). Their percentages refer to the surrounding text.

![Display Equation Size with small selected](help-images/en-equation-size.png)

*With 28 px text, small gives this equation a size of 23.8 px.*

If the document sets display math to 26 px and the paragraph uses 28 px, inheriting gives 26 px. Selecting `normalsize` gives 28 px. Set a custom size such as `24px` or `90%` or restore inheritance with the reset arrow. **Fit to width** remembers the previous size when switched off. Inline math follows its surroundings unless you set a separate size.

In QMD, use the inline or display math dialog, omit the outer dollar signs, review the preview and apply.

<a name="part-3-3"></a>

### Use the math toolbar

With the cursor inside math, open **Fractions and roots**. For a superscript, select `^{}` after `a` and fill in `2`. For a fraction, fill the numerator and denominator, as in `\frac{1}{2}`. To insert a matrix, choose a bracket style and the number of rows and columns in the grid.

![Superscript template in the math palette](help-images/en-math-superscript.png)

*Hover over a template to see its LaTeX.*

<a name="part-3-4"></a>

### Insert a definition or theorem

Click the preceding paragraph. Open the plus above the canvas, then choose **Insert Math Environment → Definition** or **Theorem**. Type the statement. Use the gear at the upper right of the block to set the title or style.

<a name="part-3-5"></a>

### Refer to a definition, theorem or display equation

Place the cursor in ordinary text outside a formula, link or code sample. Choose **Insert → Cross-reference**, select a target and insert it. Compile to check the name and number. Numbers update on recompilation after reordering. If the target is missing, check that it has a unique ID.

In QMD or Split view, type `@` in the body. Search by title, environment name or ID. Use ↑ or ↓ and press Return, or click a result. Escape closes the list and keeps your input. Use `[@` to search the bibliography.

![Choosing the Pythagorean theorem after typing @ in QMD](help-images/en-quick-crossref.png)

*Type part of a title to narrow the list. Each result shows the environment and ID.*

For example, choosing `@thm-pythagoras` inserts its ID. The editor adds brackets next to Chinese text, as in `由[@thm-pythagoras]可知`. After compilation, click the numbered reference to jump to the theorem slide. The list uses the current draft, including unsaved changes. Images, tables and inline equations are outside its scope.

**Label a display equation.** Right-click it on the canvas and choose **Set Cross-reference ID…**. Accept the suggested ID or enter a unique ID such as `eq-energy`. Insert `@eq-energy` in the text. Compile and click the reference to jump to the equation. In QMD, write `$$E=mc^2$$ {#eq-energy}` with the label on the closing line. Unlabeled equations keep their original appearance. Use either a manual `\tag` or an automatic number.

**Rename theorem labels.** Choose **File → Document Settings → Math environments → Theorem** and edit **Display name**. **Reference name** follows it until you enter a separate name, such as an abbreviation. In the QMD header set `crossref.thm-title` and `crossref.thm-prefix` separately. Give both the same value for identical wording. The theorem ID and counter stay the same.

<a name="part-3-6"></a>

### Draw with TikZ

Choose **Insert → TikZ…**. Edit the QMD drawing block with its `.tikz` fences intact. Compile the figure, check the labels and arrows, then click **Apply**.

<a name="source"></a>

## QMD and Split view

<a name="source-1"></a>

### Find a slide in the source

The first pair of `---` lines encloses document settings. At the usual slide level, the next `##` heading starts a new slide. In this example the identifier `area` stays with the first slide even if its title changes.

```qmd
---
pagetitle: "Area and side length"
lang: en
format:
  revealjs:
    center: false
---

## Area of a square {#area}

A square of side length $a$ has area

$$
S=a^2
$$

::: {.notes}
Area uses square units.
:::

## Double the side length {#double}

If the side length is $2a$, what is the area?
```

<a name="source-2"></a>

### Compile and check an edit

Open **Split**. Change the source, then click **Render** in the gray header of the right pane. Verify the updated slide. Switch to **Visual** to return to the canvas.

With **Sync preview with source** on, place the caret inside `{{< include child.qmd >}}` to preview the child. You can select text on this line and turn pages within the same include without losing the selection. Click a paragraph in the preview to locate its source. If you save and keep typing, Undo stops at the saved text before undoing earlier edits.

![Area example in Split view with the source and a compiled equation](help-images/en-area-split.png)

*Click the triangle next to Render to see messages. The count here is zero.*

Warnings let you continue. A failure may leave the previous preview visible. Check its status before using the result. Click a file and line link when available to go to the source. Close the message list to keep reading the preview where you left it.

<a name="source-3"></a>

### Fold long HTML

Use **Fold HTML** to collapse multiline HTML, SVG and style blocks to their first line. Use **Unfold HTML** or the arrows by the line numbers to reopen them. Single-line elements stay visible.

<a name="part-4"></a>

## Themes and styles

<a name="part-4-1"></a>

### Choose a presentation theme

Open **Format → Presentation Theme**. Click a swatch to preview it on the canvas. Apply it to the lesson or cancel to keep the current theme. A background set in Page Settings takes priority over the theme background.

<a name="part-4-2"></a>

### Choose what should change

| Scope | Where to edit |
| --- | --- |
| Selected words | **Aa** or **Format → Text Style** |
| One paragraph | **Format → Paragraph Layout** for alignment, type, color, line height and spacing |
| One definition or theorem | The block's settings, under **Block typography** |
| Every environment of the same kind | **File → Document Settings → Math environments** |
| One slide | **Format → Page Settings → General** |
| The whole lesson | **File → Document Settings → Fonts & text** or **Format → Canvas Size** |

Each property inherits independently. Suppose the slide uses 32 px text, the paragraph changes only the line height and one word is red. Resetting the line height keeps the 32 px size and the red word. The most local selection, paragraph or block value wins, followed by the relevant math environment, slide, document and theme.

**Fonts and heading sizes**

Choose the regular, bold, italic and math families in **Fonts & text**. If a theorem title uses the bold family, changing that family also updates the title. Leave the math font empty to keep MathJax graphics. With a custom family, supported formulas use the browser's math layout. A playback device without that installed font uses a fallback.

Set each of the six heading sizes separately. Set **Heading 2 size** to `44` to give `##` headings a size of 44 px. Body text and theorem labels keep their own sizes. Clear a field or click its reset arrow to inherit that level from the parent lesson or theme.

**Slide master and logo**

In **File → Document Settings → Slide master**, select a lesson image as the background. Set **Running subtitle** to custom and enter the course name. Apply once to update all inheriting slides. Separate cover overrides preserve its title and subtitle. A slide with an existing color, image, gradient, video or web background keeps it.

Click the running subtitle on the canvas or open **Page Settings → General** to override it. Change *Calculus I* to *Practice* on one slide. Later changes to the course name leave *Practice* alone. Inherit again to see the latest course name or hide it to reclaim the space.

Choose the logo file under **Document Settings → Page**. Select **Slide master → Logo placement → Header · beside title**. Long titles wrap beside it. Removing the image frees the space. Existing lessons default to the footer. Replace the logo independently of the background.

**Backgrounds and transitions**

Use **Page Settings → Background** to inherit the master or theme, hide the master background or supply another one. Solid and gradient fills remember their own colors. Choose a gradient preset or edit both endpoints and the direction.

- Select a lesson image. Choose opacity (0% is transparent) and horizontal, vertical or two-axis tiling. Fill, Fit inside and position presets remain available. For a faint strip near the bottom, choose Horizontal, set Custom size to `10% auto`, Exact position to `50% 95%` and Opacity to 12%.
- For MP4 or WebM, select a lesson resource or click **Choose File…**. Apply copies an external file to the lesson’s `assets` folder. Choose a frame time for the canvas. Play the muted background and scrub to check text contrast. Set playback, mute and looping for the presentation.
- For a web page, enter a local HTML path or an embeddable HTTPS address. Preview it, enable interaction and return to the text when finished. Remote sites may require a network connection or block embedding.

In the transition settings, choose a slide entrance. To make a slide enter with a slide effect and fade out, unlink the exit effect from the entrance and set the exit to fade. Start one slide earlier and advance twice.

<a name="part-4-3"></a>

### Load a stylesheet

Open **File → Document Settings**, choose a CSS file and apply it. Use **Present → Present from Current Slide** to check the result. This links the sheet to this lesson only. The built-in theme list stays the same.

<a name="part-4-4"></a>

### Reuse question and conclusion blocks

Add the teaching module in Document Settings. To use only two of its blocks, turn off automatic use of blocks from stylesheets, select the question and conclusion blocks and apply. Open the plus above the canvas and choose a block from the lesson styles. Each click creates a new one. Only stylesheets declaring Simple Shuyue modules supply menu entries. Unchecking an entry keeps blocks that are already on the slides.

<a name="part-5"></a>

## Images, video and Vizzy

**Adjust an image.** Right-click a standalone image and choose **Image Options…**. Expand **Crop, rotation & color** to crop to a circle, flip either axis, rotate or adjust brightness, contrast and saturation. Click **Apply**. You can undo the change. **Reset adjustments** preserves a rectangular crop. The original file stays intact. Use **Borders and Shading** for line width, corner radius, padding and vertical spacing.

![Image adjustments](help-images/en-image-adjustments.png)

*Adjust the picture on this slide. The original image stays intact.*

**Open a larger image during a show.** Right-click a standalone image and choose **Image Options…**. Under **Click image in presentation**, choose the original or another local HD image from lesson resources. Choose Shrink only, Fit inside or Fill. Fill may crop the edges. Click to select in Visual. During a show click to open and click again or press Esc to close. Option-click still zooms the slide. Lightboxes are off by default. The exported presentation includes the selected HD file.

**From Explorer**

Drag a project JPG, PNG or SVG onto the Visual canvas. Wait for an insertion line before releasing at the top, between paragraphs, inside a column or at the end. Releasing without a line cancels the insertion. Undo removes the reference and keeps the image. Dropping it on another folder in the tree moves the file.

In Explorer, click a project `.html` or `.htm` file once to select it. Drag a trusted file to the Visual canvas. Release when the insertion line appears between the paragraphs you want or inside a column. Shuyue inserts one relative Vizzy reference. If there is no line, nothing is inserted. Press ⌘Z to undo. The original file stays in place. You can also choose **Insert → Vizzy Component…**. Save and reopen the presentation to check the controls.

**From the clipboard**

Click in the text or select a block and paste a picture with ⌘V or Ctrl+V. In Visual it becomes a separate block. In QMD the reference goes at the cursor. Paste on a blank line between paragraphs for a standalone figure.

Paste one image at a time, up to 16 MB each. The app saves it in `assets/` beside the QMD and reuses identical images. Undo removes the insertion while leaving the image in the resources.

| Material | How to insert it |
| --- | --- |
| PNG, JPEG, WebP or GIF | Choose **Insert → Image**, select a file and set the width. |
| An embeddable web page | Open Vizzy from Insert and enter its address. |
| Local MP4 or WebM | Choose **Insert → Vizzy Component… → Local video**. Select a lesson resource or click **Choose File…**, preview it, set its size and insert it on the slide. |
| Bilibili or YouTube | In Vizzy choose online video and paste the full link or iframe code. |
| Local HTML from another folder | Import it through lesson resources with the option to insert after importing. |
| A built-in slider | Choose the slope example from Vizzy. Drag the slider to change the line. |

**Local video.** A lesson resource is referenced in place. Confirming an external file copies it into `assets`. A different file of the same name gets a new name. Use the player to preview the clip on the canvas and the handles to resize it. Choose autoplay, mute and loop for presentation. Browsers may restrict autoplay with sound. Leaving the slide pauses the player. Start it manually in Split view. Undo keeps the media file. Share the full exported folder and check playback on the destination computer.

**Play part of a local video**

Some WebM recordings omit the duration. Shuyue checks the end of the file without changing it. If the duration remains unavailable, insert the full video or use a file with duration metadata.

1. Once the duration appears, drag the two handles or enter times in seconds or minutes and seconds. For example, `0:00.65` to `0:02.15` plays for 1.5 seconds. Click **Play selection** to check it or **Full video** to clear the range.
2. **Insert on Slide** saves the playback range. Reopen **More Settings…** to change it. **The default export includes the entire video.** Anyone receiving the package can watch the rest.
3. To share just the selection, choose **Save Clip & Insert** or **Save Clip & Replace**. This encodes the main video and primary audio track in a new file. The original stays intact. Check the exported folder before sharing, especially if another slide uses the original. If the device cannot encode the clip, you can still insert the range.

**Find a missing video.** If you move or rename a local video, choose **Relink…** in place of the video’s settings button. Select the file and preview it before applying. Shuyue keeps the playback settings and range. If the new video ends too early, choose a longer file or adjust the range.

**Fit the video.** Select **Fit remaining height** to use the space left by the title and other content while preserving the aspect ratio. Use automatic sizing for one image or video per slide. Drag a size handle to return to manual sizing.

**Export only the clips.** Start and end times control playback. To keep full videos out of the archive, choose **File → Export**, select **Presentation for students** or **Source files for editing**, check **Export clips only, exclude originals**, then click **Export ZIP**. Shuyue re-encodes the clips for the archive. Your document and media files stay intact.

![Export just the selected clips](help-images/en-video-export.png)

*Check this option to exclude the original video from the ZIP.*

You can export one to four ranges from local videos inserted in the body of a single document. Export stops if the document includes another QMD or references a full video, if the files cannot be read or if the device cannot encode the clips. Check the references and permissions or save separate clips first. Before sharing, extract the archive, inspect the files and check picture and sound offline.

![Local video selection with two handles, Start, End and Play selection](help-images/en-vizzy-clip.png)

*Insert to keep the full source, or save the clip to create a new file.*

On the canvas, select the edge of the video and choose **Rewind to Start** from the quick menu to pause at the start of the selection. Page backgrounds and online videos have separate playback settings.

**Online video.** A start time in the video link is filled in for you. Enter `90` or `1:30` to start at 90 seconds. Leave it blank to start from the beginning. Set autoplay, sound and Bilibili comments as needed. Expand short `b23.tv` links first. Online video is exported as a link and needs network access. Leaving the slide stops playback. Returning reloads the player. Browser policies can restrict autoplay.

**Move, align and resize**

Click the edge of a Vizzy component and use the paragraph alignment controls. Inside a column the alignment is relative to the column. Drag the edge to move the block. Drag the green marks at the right or bottom to resize it. Shift keeps the proportions. The lower-right handle always scales proportionally. The top-left corner stays in place. Esc cancels. Controls inside the component remain interactive.

**Crop a view**

Wait for the image, video or component to load. Click the image or the edge of the video or component, then click **Crop** at the top right. You can also start from the left edge. Drag a rectangle, adjust its corners or move it from inside. Leave room for any slider or button. Click **Apply crop** or **Cancel**. Reopen the control and choose **Remove crop** to restore the full frame. Cropping changes neither the original file nor the video start time.

Present the slide and try every control. A site that opens in its own window can still block use in a frame. To see an offline example, choose **The Alexander Horned Sphere** in **Help → Getting Started** on Mac or in **Help** on Windows. Try rotating the model on slide 4, then trace the loop on slide 13.

<a name="steps"></a>

## Fragments and slide order

<a name="steps-1"></a>

### Reveal a paragraph at a time

Click a paragraph and choose **Format → Animation → Fragments** on Mac or open the fragment settings in **Animations** on Windows. Choose an effect. For a definition or theorem, apply it to the paragraph alone or include the whole environment with its title and frame. Leave the step index empty to play in sequence. Assign the same index to items that should appear together.

Click a step badge to revise the effect or choose **Remove Fragment and Keep Content**.

**Use a button in a figure to reveal slide text**

Preview slide 4 of the updated horned sphere example. Choose **2** under the model to reveal Interlock, **3** to add Repeat, and **1** to return to the start. Play animates the model on its own. Close Preview to edit all three paragraphs in the right column. Previously opened copies keep their original content.

**Reveal a paragraph and an equation together**

1. Add a paragraph and a display equation to the slide. Click the edge of a local Vizzy, open the first toolbar icon and choose **More Settings… → Sync Slide Content**. The same section is available when inserting a widget.
2. Choose the same state beside both items, such as **Square · F0**. Click **Apply**. Existing animations keep their effects. The selected items now share step 0 with any other items at that step on this slide.
3. Click the matching button in Split or Preview. Both items appear together. Return to the initial state to hide them. All text stays editable on the canvas. Choose **Always visible** to remove an item's animation.

![Sync Slide Content with the paragraph and equation assigned to F0](help-images/en-vizzy-binding.png)

*F0 is the first step on the slide. The question appears at F1.*

If no states appear, ask the assistant to add numbered buttons to the local widget. In HTML, put `data-shuyue-step="0"`, `data-shuyue-step="1"` and `data-shuyue-step="2"` on buttons to reset, show F0 and show through F1. To update the model from the arrow keys, provide `window._fragments` callbacks as well. In Split or Preview, click a step button in the local component and use the left and right arrow keys to move between steps. Follow a reference from another slide to an equation in a fragment and check that the model shows the same step. Ordinary sliders and video playback positions do not automatically define steps. Embed a self-contained widget to present directly from a local HTML file.

<a name="steps-2"></a>

### Replace one step with the next

Choose **Format → Animation → Replacement Block** on Mac or **Animations → Insert Replacement Block** on Windows. Enter text or math at each step. For math, type LaTeX without dollar signs. Add a step, preview the order and insert. The last step remains visible.

Hover over the stack. Click a layer number at the upper left or an exposed edge to bring a layer forward for editing. The upper-right controls let you preview the sequence. Choosing an editing layer leaves the presentation order unchanged.

<a name="steps-3"></a>

### Create a vertical group

Right-click a main slide in the outline and choose **Insert Vertical Slide**. Use Up and Down within a group and Left and Right between main slides. To change a slide's level, open **Format → Page Settings → General** and choose a main or vertical slide.

<a name="steps-4"></a>

### Animate across slides

Select the second of two neighboring slides. In Page Settings, open transitions and enable Auto-Animate for both slides. Text and images common to the two slides can now move continuously as you advance.

<a name="present"></a>

## Presenting and checking layout

<a name="present-1"></a>

### Start here or at the beginning

Choose **Present → Present from Current Slide** or **Present from Start**. Step forward to reveal fragments and advance, or go back to review. On Mac, click the play button again or press ⌘Enter to close the preview. Choose **Open in New Window** to inspect the result separately.

If the selected slide is hidden or excluded, playback starts on the next available slide, or the preceding one if there is no next slide. A skipped slide earlier in the lesson leaves the target unchanged.

**Diagnose a compilation**

Open Split view. The triangle next to **Render** in the preview pane shows the combined number of warnings and errors. Even a zero opens the result. Warnings start folded. On failure, the list opens and labels a retained earlier preview. Click the triangle again, use the close button or press Esc to close the list. Closing it preserves the draft, selection and slide. A failure in full preview is explained there directly.

Click a message with a location arrow to jump to the source. When a problem is in an included file, the message can show both its line and the parent include. Clicking goes to the include in the parent. **Copy Messages** copies filtered diagnostics. The report stays local and clears when you change documents.

A stray `:::` directly after an image can be read as part of the same paragraph. Check enclosing blocks before removing that line. Compile again to check alignment. To align a standalone figure at the right, put `![](graph.svg){width=20% data-sy-left="80"}` in its own paragraph. The offset and width add up to 100%.

To suspend an include temporarily, place `<!-- {{< include lesson2.qmd >}} -->` on its own line. Visual skips the comment. Remove the comment delimiters and keep blank lines around the include to restore it. HTML can retain comments. Keep confidential material out of them.

<a name="present-2"></a>

### Find a slide while presenting

Under **Present → Slide Menu**, enable the menu and apply. Press M or click the lower-left menu button during playback. Search for a title and choose it to jump. This setting travels with the lesson.

<a name="present-3"></a>

### Check for overflow

Hover over a yellow exclamation mark in the outline to see how far content extends below the canvas. Click to visit the lower edge of the slide. The current slide also shows the issue at the bottom. If a content block is unclosed on the same slide, the mark takes you to that source issue first.

Refresh layout and numbering for the whole lesson below the canvas. If measurement fails, check the Split preview messages, correct the issue and retry. Shrink a picture, move an explanation to speaker notes or split a long proof across two slides. The measurement includes unrevealed fragments. Play through the last step and check the right edge of wide equations as well.

<a name="part-6"></a>

## Working with the assistant

Open the assistant from **View**. It can help draft slides, edit math, check layout and build interactive examples. When you attach the lesson it can read the current QMD, including unsaved edits, speaker notes, comments and hidden slides. A short document can accompany the message. Longer ones can be read in parts. An agent running on this computer may still send content to a remote model. For an attachments-only request, leave the document out. Earlier messages remain in an existing conversation.

The Windows 0.4.4 Beta 19 prerelease lists Codex and OpenCode under **View → Assistant → Agent settings**. Install the CLI separately. If detection fails, use **Choose path…** to select a trusted `codex.exe` or `opencode.exe`, or scan again.

Choose **Test** and verify the executable path. The program runs as your Windows user. Yes shares the local sign-in file, No starts with a fresh profile and Cancel stops the launch. Reuse requires an `auth.json` on the same volume. OpenCode may store several providers in this file. If needed, run `codex login` or `opencode auth login` first. Testing sends no lesson. A green dot confirms a local session only. Check the model and send `hello` by itself to verify a response.

Beta 3 only supports running local services. **Add local service…** still accepts an endpoint such as `http://127.0.0.1:1234/v1` or a local ACP WebSocket. Use a trusted service with file and terminal tools disabled. Review each Windows edit before applying it.

<details>
<summary>Connect a local agent on Mac</summary>

1. Open the assistant and agent settings. Choose Codex or OpenCode and connect. The two built-in ACP adapters are hidden unless you enable them in advanced settings. If your previous default is hidden, select a visible program. A green dot means the local session is ready. Testing the connection sends no lesson and does not test the remote model.
2. Check the program path. A verified native program can use its existing sign-in with read-only access to its own default credentials file. OpenCode may store several providers in that file. Remembering permission to launch alone keeps sign-in isolated. Project access is a separate choice.
3. Select a model from the connected program. For DeepSeek, configure the provider in OpenCode first. If there is a choice on first use or the previous model is gone, select one and send your question. The previous message is never resent for you.
4. Review permission choices to disconnect while retaining the app-specific sign-in. Revoking a grant also removes that program's dedicated sign-in in Simple Shuyue. Other apps stay signed in. Updating a program may require a new grant. Renew expired credentials in the original program. Keychain-only, environment-only and custom sign-in locations may be unavailable.

For a different standalone Codex, choose the executable using its path selector. A manual path survives a new scan and a restart. If it moves, select it again or restore automatic detection. **Codex (ChatGPT)** and running sessions keep their own settings. If standalone Codex is your default, new conversations use the new path after separate approval.

The optional dedicated ChatGPT sign-in uses a device code. In OpenCode it is under other sign-in options. Enter the code only on the indicated page. Other providers work independently.

A simple greeting without attachments skips lesson preparation, layout checks and edits. The status distinguishes layout checks, waiting, retries and streamed text.

After five minutes with no new output or substantive progress, the Mac app asks whether to keep waiting. Continue to allow another five minutes on the same request, or stop and keep the partial reply and your draft. New progress dismisses the prompt. Connection keepalives and repeated retry notices do not restart the timer. For example, a new paragraph after four minutes moves the prompt to minute nine if nothing else arrives.

</details>

<a name="part-6-1"></a>

### Specify the change and its scope

Name a slide, quote the passage or place the cursor in QMD. You can use a selection in the source. For example, ask *On the second slide, split the proof into two steps. Preserve its equation labels.* To investigate a style, ask *Why is this theorem title green? Explain without editing.*

The assistant can inspect the theme, linked stylesheets, relevant source and measured type sizes and colors. Visual view also supplies current canvas readings. If compilation fails or several blocks match, check the indicated location. Judge the complete result in preview.

Directly referenced local files can be read as needed. Built-in material is read-only. Check the proposed folder before granting project access. Linked files outside it require separate approval each time they are read, changed or restored.

<a name="part-6-2"></a>

### Attach material or dictate a request

On Mac, use ⌘V to paste a file or screenshot. On Windows, use Ctrl+V to paste a screenshot. Check the attachments before sending. Pasted plain text goes into the message. On Mac, click the microphone and grant access when prompted. Click again to finish a recording of up to 55 seconds. Review the locally transcribed symbols and names before sending.

On Windows 0.4.4 Beta 19, click the microphone beside Send to dictate locally. The input box shows when it detects audio and how many phrases it recognizes. Click again or wait for the 60-second limit to insert the text into the draft. You can dictate the next message during a reply. Review it before sending manually. Click × beside the dictation status or switch chats to cancel and keep your original draft.

If no audio is detected, check the default Windows input device, volume and microphone access for desktop apps. If audio is detected without text, check the interface language and speech pack. The Chinese interface uses a Chinese recognizer and the English interface uses an English one. When online, you can also click in the message box and press Win+H for Windows voice typing.

Use the paperclip to choose a file. On Mac you can also drag files into the conversation. On Windows, use the file picker. Shuyue checks content regardless of the filename extension. It reads PDF, Word, PowerPoint, Excel, OpenDocument and plain text. Click the filename to review the outgoing material, especially tables, equations, hidden slides and legacy Office documents. Extracted text may lose reading order or layout. Unlock encrypted documents first.

Attach a scanned PDF directly. No OCR is required. Auto keeps extractable text and sends pages without a text layer and detected scans as images. For diagrams or an unreliable text layer, choose Page images. Text only can omit pages. To choose pages, enter 3 or 2-4. The preview updates automatically. Check the page numbers and content before sending. An attachment-only message leaves out the open draft. Both the client and the model need image support. Accuracy on handwriting, equations and small print depends on the model. Shuyue keeps the current model. If it explicitly excludes images, choose one that accepts them in the model menu below the message.

Attach up to five files per turn, with up to 32 images including rendered PDF pages. Shuyue Assistant sets no file size limit on individual images or on all images in a turn combined. The selected client or model may compress images or limit the size it accepts. If needed, send a smaller copy or split the images across messages.

PDFs and other non-image documents are limited to 32 MiB each. The assistant extracts up to 120 KiB of text per file and flags any truncation. It reads up to 300 pages at a time. Select a smaller page range if a scan contains too many page images.

<a name="part-6-3"></a>

### Discuss a plan before editing

Ask for an outline and specify that you want to review it first. Once satisfied, ask the assistant to apply it in the same conversation. For changes across several slides, the reply lists titles, summaries and layout messages. Click a title to visit the slide.

<a name="part-6-4"></a>

### Choose a model and switch conversations

On Mac, the controls below the message select the model, reasoning effort and approval mode. Choices depend on the connection. Switch programs at the connection indicator. Standalone Codex and the copy in ChatGPT have separate permissions.

While a reply is arriving you can write the next message, change attachments or adjust its settings. These edits leave the current task running. Messages with attachments or changed settings can queue and be withdrawn before work starts. Supported agents can take a short text follow-up during the current task.

The shield menu lets you keep direct draft editing, request approval before each change or approve work within the checked project. Project approval covers already read, unchanged project text and lesson styles for that connection. It expires on disconnect or a change of document. Components, executable content and external files receive separate checks. The Mac assistant does not offer unrestricted shell commands.

**Look up information and preview images**

From Mac 180 and Windows Beta 11, the selected Agent uses its own tools to find pictures and sources. Some connections return links only. Review each one-time request. The canvas recognizes inline classes and selected lesson colors. Check the final layout in rehearsal.

On Mac 190 and Windows Beta 19, try “Find two photos of the Fish Mouth Levee in Dujiangyan. Show me the images and sources before editing.” When the selected Agent returns supported direct image links, check the host. **Preview image** fetches one picture. **Use this image** appends a request to your draft. Review it before sending. If you only get a web page, ask the Agent to verify a direct link.

When a direct OpenCode connection on Mac requests permission, check the tool and destination before choosing **Allow once** or **Deny**. After a refusal, you can continue in the same chat.

Ask the assistant to place a direct image link in a separate paragraph. After you approve the edit, Shuyue imports supported images into the lesson’s assets folder. Save the lesson for offline viewing. In existing drafts, click “Import image into lesson” on the canvas. Use direct HTTPS images up to 16 MiB from supported hosts such as Wikimedia Commons that allow cross-origin downloads. For web pages, redirects or failed imports, insert a local file.

For the legacy Mac search service, check the query and service. On approval the app sends the displayed words to Exa. The model receives titles, URLs and excerpts from up to five results. Click a source to open it. Declining sends no query. Each search requires its own approval. The service can rate-limit requests. Ask separately to apply a finding to the draft.

If you explicitly request the legacy Mac image catalog, Openverse excludes Wikimedia Commons. With a Chinese query you can pick the Chinese wording, an English alternative or Pexels in Chinese. Enter a Pexels API key only in the dedicated secure input. A request uses only the displayed query and source. For a direct image, use an eligible public HTTPS URL without credentials.

East China Normal University logos have a dedicated university source. Check the site before approving a lookup. For other institutions use the logo webpage search. Web search returns sources and excerpts without downloading a logo.

Click a thumbnail to inspect one of up to three results. Click the large preview to toggle original size. Check attribution, permissions and the destination before saving the selection. **Save Image** writes the selected image to `assets/`. Only static PNG or JPEG files up to 8 MiB and 32 megapixels are accepted. The saved image is re-encoded with a longest edge of at most 2,560 pixels. Redirects are not followed. Ask separately to insert the saved file or to set it as the document logo. Undoing the draft change keeps the file.

Use the new conversation icon for a separate task. Check the active tab before sending a follow-up or stopping a task. Closing the sidebar leaves running tasks active.

<a name="part-6-5"></a>

### Review or undo changes

Follow a location link in the reply and inspect the differences. Expand the activity details to review intermediate steps. Quoting the reply uses the final answer. Approve an edit after checking the proposed changes.

Use the undo action in the reply to restore the draft, including multiple slides changed together. If you have since edited it, use **Edit → Undo** in sequence. For a direct file change, check its name carefully. Other lessons may share the file. Undo it from the original reply in the same connection. If another program changed the file, read it again before proceeding.

<a name="part-6-6"></a>

### Build a Vizzy component

Request a specific control and result. Try *Insert a square with a side-length slider. Update the area while I drag.* Review the HTML and JavaScript and try the component. End the trial and approve the edit to save a file in `components/` and insert a reference. Undo restores the lesson and keeps the component file.

For a 3D example, request a Menger sponge with rotation, zoom and iterations 0 through 4. Check that iteration 1 has 20 cubes and iteration 4 has 160,000. The bundled Three.js r180 runtime is shared by components in one presentation. The device needs WebGL 2. Keep `components/` with the editable lesson. For offline playback, extract the presentation and keep `shuyue-runtime` beside `index.html`.

<a name="part-6-7"></a>

### Receiving tasks in WorkBuddy or Kimi Work

Pairing is experimental. Both signed-in clients were tested on Mac. Windows tests covered local exchanges and edit review with a test client. Signed-in Windows sessions remain unverified.

On the same computer, sign in to WorkBuddy or Kimi Work and open a work chat. In Shuyue for Mac 190 or Windows Beta 19, choose the client in Assistant → Agent settings. Click Pair and confirm. Within five minutes, copy the pairing prompt into the work chat and send it. This first call shares no draft. Return to your lesson when Shuyue shows Connected.

Send a question or attachments in Shuyue. After each send, click Task prompt, copy it to the same work chat and send it there. The client retrieves this material with shuyue_receive and returns one answer with shuyue_reply. Read the answer in Shuyue. Review changes before approving them. You can undo them afterwards.

The prompt includes a temporary pairing code for this chat. Share it only with a trusted local client. The client may send material to a remote model. It can use a configured MCP connector or its own local tools without installing a plugin. If asked to run a command, check that its 127.0.0.1 address, port and path match the URL in Shuyue. The client only needs to exchange this turn and view its images. Do not grant access to the lesson folder. Clients without local tools need a Streamable HTTP connector that can reach the local URL.

Copy a fresh prompt after reopening Shuyue or pairing again. The address or code may change. Decline requests to search or delete existing files or to expand access. Each task can be retrieved once. If the client loses the reply ticket, stop waiting in Shuyue. If this chat has no new draft, files or queued messages, Shuyue puts the question and attachments back in the composer for review. Pair again and resend manually. A task expires after ten minutes. Pair again after stopping, disconnecting or 30 minutes of inactivity. Material already retrieved cannot be recalled. Shuyue provides no file, search or additional reading tools on this connection. Both clients read text and images, returned replies and proposed edits on Mac. Approval and undo were also tested. The Windows interface has been tested locally. Signed-in Windows clients still need verification.

<a name="faq"></a>

## Troubleshooting

<a name="faq-1"></a>

### Why is a slide missing even though the lesson compiled?

An unclosed block can absorb the next heading. Click the yellow warning in the outline. Check for a missing colon in `:: {.proof}` or an extra `:::` below an image. Count the openings and closings of nested columns before editing. Recompile after correcting the source. Warnings do not edit the QMD. Check that live checks and possible-issue hints are enabled in the source settings.

<a name="faq-2"></a>

### Why does the preview still show my previous draft?

Compile again in Split. If the app retained a previous preview, click the triangle beside **Render** for the failed attempt. Check the reference path and source location. Old line links are disabled after the source changes. A successful compilation replaces the report.

<a name="faq-3"></a>

### Why does overflow remain when I zoom out?

Zoom changes your view. To fit the slide, change the text size, resize a picture or revise the columns. Refresh layout and numbering again.

<a name="faq-4"></a>

### How do I recover a missing image or component?

Open the lesson resources under **File**. Compare each missing path with the files beside your QMD. If only the QMD was copied, export the editable source from the original project and extract the whole package.

<a name="faq-5"></a>

### Another program changed my file. How do I keep both versions?

Save the draft under a new name. Reopen the original on disk and compare the two before combining edits.

<a name="faq-6"></a>

### Where did my previous conversation go?

Conversations are local to a document's folder and filename. Open the original and check the clock icon in the assistant. A renamed, moved or separately saved copy has its own history. Exported packages omit chats.

<a name="faq-7"></a>

### How do I send feedback to the Shuyue team?

On Mac or Windows, choose **Help → Send Feedback**. Describe your problem or suggestion. No sign-in is required. Leave contact details only if you would like a reply. The note at the top reads “Please avoid sharing private or sensitive information.” Redact personal details in pictures first. Shuyue does not automatically include lessons, paths, logs or assistant conversations.

**Attach and preview images.** Starting with Mac build 190 and Windows Beta 19, you can add up to 9 images per response, up to 16 MB each. Choose **Paste Screenshot** or press **⌘V** on Mac or **Ctrl+V** on Windows. Paste again to add more. Use **Choose File** to select several PNG or JPEG files together. Click a thumbnail inside the problem box to enlarge it. Use the previous and next buttons to move between images and press Esc to close. Click × on a thumbnail to remove the image. The original file stays in place.

**Save on this device.** Choose **Save** next to **Submit**. “Saved on this device” confirms that your text, contact details and image copies were saved together. Reopen the window to continue offline. Save again to keep later changes. Confirming **Clear Draft** removes the saved copy and the current contents. Text drafts from Mac build 189 and Windows Beta 18 still open.

**Submit.** Choose **Submit**. If you included images, choose **Upload to Form** on Mac or confirm the upload on Windows. Check the text and image count on the online form. Choose **Back to Edit** to make changes. When ready, choose **Submit** on the form and wait for confirmation from Feishu. Saved drafts remain on this device. Pasting, selecting, previewing and saving images keep them local.

If the connection is unreliable, save first. If the screenshot field is unavailable, the images stay on this device. Retry later or remove the images to send only text. **Open in Browser** opens a separate blank form. In the older **Local Draft** dialog, **Copy feedback and return** copies only the problem. Copy contact details separately.

Starting with Mac build 185 and Windows Beta 15, the form and **Open in Browser** follow the interface language in Shuyue settings. Each language has its own draft. Switch back to continue in the previous language. The native Windows Beta 19 window and delivery still need verification on Windows.

<a name="part-7"></a>

## Keyboard shortcuts

In the Windows menu bar, focus View and press ↓ to select Assistant, then press Enter to open it. Press ↑ to start at the last available command or Esc to return to the menu bar. To format a paragraph, switch to Visual and select a paragraph. Page Settings also works in Source and Split views.

| Action | Mac | Windows |
| --- | --- | --- |
| New file / open file | ⌘N / ⌘O | Ctrl+N / Ctrl+O |
| Open a selected lesson in Explorer | Return | Enter |
| Preview a selected file | Space | Space |
| Turn a page in an HTML deck or PDF | ← or → | ← or → |
| Close file preview | Space or Esc | Space or Esc |
| Delete a selected block | Backspace or Delete | Backspace or Delete |
| Save / Save As | ⌘S / ⇧⌘S | Ctrl+S / Ctrl+Shift+S |
| Export | ⌘E | Ctrl+E |
| Undo / redo | ⌘Z / ⇧⌘Z | Ctrl+Z / Ctrl+Y |
| Find | ⌘F | Ctrl+F |
| Next / previous match | ⌘G / ⇧⌘G | F3 / Shift+F3 |
| Find and replace | ⌥⌘F | Ctrl+H |
| Group / ungroup | ⌥⌘G / ⇧⌥⌘G | Ctrl+G / Ctrl+Shift+G |
| Insert inline / display math | ⌃M / ⌃⇧M | Use Insert |
| Present current slide | ⌘Enter | Ctrl+Enter |
| Compile Split from source | ⇧⌘Enter | Ctrl+Shift+Enter |
| Zoom canvas in / out | ⌘= / ⌘− | Ctrl+= / Ctrl+− |
| Reset zoom | ⌘0 | Ctrl+0 |
| Duplicate / delete line in QMD | ⇧⌘D / ⇧⌘K | Ctrl+Shift+D / Ctrl+Shift+K |
| Move line up / down in QMD | ⌥⌘↑ / ⌥⌘↓ | Alt+↑ / Alt+↓ |
| Toggle QMD comment | ⌘/ | Ctrl+/ |

On Mac, ⌃ is Control, ⇧ is Shift, ⌘ is Command and ⌥ is Option. Use Control to insert equations. Command+M minimizes the window.
