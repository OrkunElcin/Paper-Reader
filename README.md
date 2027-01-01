**English** · [Türkçe](README.tr.md) 　/　 [Download](#download) · [Features](#features) · [Screenshots](GALLERY.md) · [Benchmark](#benchmark) · [Setup guide](GUIDE.md)

![Paper Reader — Desktop PDF reader](media/cover.svg)

**Paper Reader** is a desktop **PDF reader**. Annotate a paper, translate a passage into Turkish and follow an answer back to the page it came from. Reading, searching and taking notes work without an account.

## Download

<p align="center">
<a href="https://github.com/OrkunElcin/Paper-Reader/releases/download/v3.0.33/PaperReader-3.0.33-Windows-x64-Setup.exe"><img src="media/reader-windows.svg" width="32%" alt="Windows x64 setup"></a>
<a href="https://github.com/OrkunElcin/Paper-Reader/releases/download/v3.0.24/PaperReader-3.0.24-Linux-x64.tar.gz"><img src="media/reader-archive.svg" width="32%" alt="Linux x64 installer"></a>
</p>

**Paper Reader** · [Windows 3.0.33 · Vision](https://github.com/OrkunElcin/Paper-Reader/releases/download/v3.0.33/PaperReader-3.0.33-Windows-x64-Setup.exe) · [Linux 3.0.24](https://github.com/OrkunElcin/Paper-Reader/releases/tag/v3.0.24) · [Install and verify](GUIDE.md#downloads)

Windows setup (78.0 MB) downloads the Vision adapter (672 MB) only if needed for local Qwen 3.5 4B.

**Windows · PDF forms and signatures** · Fill in supported fields and press **Ctrl+Shift+D** to [sign a separate copy](GUIDE.md#forms-and-digital-signatures-on-windows).

**Windows · File → Print** opens a live preview. Choose **Custom** to print a page range or [save selected pages as a PDF](GUIDE.md#printing-and-saving-selected-pages-on-windows).

**Linux x64** · Extract the archive and run `bash install.sh` or `bash install.sh --model` to include local Qwen. Vision requires Qwen 3.5 4B and the automatic local engine.

**Cloud chat on Windows and Linux** · Click a green reference in a summary or answer to open the source page. Paper Reader temporarily highlights the matching sentence in yellow. Your PDF stays unchanged. [Using ChatGPT on Linux](GUIDE.md#linux-x64)

**Windows** · Local Qwen receives a short set of passages picked by Paper Reader and answers most questions in one request. Numbers, units and the direction of a change are compared with the source.

**File → Info** shows the current page size, page count and available document properties. **Open file location** opens the folder containing a saved PDF.

**Open by ID** opens accessible PDFs in a temporary tab. **Ctrl+S** saves the first copy to Downloads. Use **Ctrl+Shift+S** to choose another folder. [University sign-in on Windows and Linux](GUIDE.md#opening-a-paper-by-id)

Drag a blue handle to extend a highlight, underline or strikethrough across a page break. Use **Ctrl+Z** to undo the whole gesture. Text selection now follows the columns of a research paper more closely.

For local files, **Ctrl+S** saves to the open PDF. To keep the original, use **Save As** (**Ctrl+Shift+S**) before your first save or choose **Save to new PDF** when closing.

On Windows and Linux, documents opened from your file manager share one tabbed window. On Windows, scanned PDFs use less memory on opening. Choose **OCR → Recognize text** for faster recognition, or leave automatic recognition on to use less memory in the background.

On Linux x64, use **Help → Update → Download and install** in versions 3.0.7, 3.0.10, 3.0.11 and 3.0.13, then close and reopen Paper Reader. For a first installation, extract the Linux archive and run `bash install.sh` in the package folder.

The Windows installer adds **Paper Reader** to Installed apps. Close Paper Reader before updating. You can keep 2.2.6 installed. Local Qwen weights are a separate download.

These packages are unsigned. Check the SHA-256 value before installation. The screenshots below show earlier versions. Controls and available features vary by platform.

Earlier releases · [Windows 2.2.6](https://github.com/OrkunElcin/Paper-Reader/releases/tag/v2.2.6) · [Linux 2.2.1](https://github.com/OrkunElcin/Paper-Reader/releases/tag/v2.2.1)

[![Paper Reader showing the document outline, a chart and an answer from local Qwen](media/v224/interval.png)](media/v224/interval.png)

[All 29 screenshots](GALLERY.md) · [Download the practice PDF](cooling-study.pdf?raw=1)

## Features

### Find the right page

Open **Figures, tables and equations** beside the search box. Filter the list on the left, then select an entry to go to its location in the PDF.

[![Selecting Table 2 highlights the caption on page 3](media/v224/navigate.png)](media/v224/navigate.png)

### Copy a figure, table or equation

Right-click a detected item and choose **Copy at high resolution** or **Save as…**. Tables and equations are exported as images. For a scan or a missed region, use the camera button.

| Copy a chart | Save a table as PNG |
| :--- | :--- |
| [![Copy a chart](media/v224/figure.png)](media/v224/figure.png) | [![Save a table as PNG](media/v224/table.png)](media/v224/table.png) |

| Copy a numbered equation | Capture a custom region |
| :--- | :--- |
| [![Copy a numbered equation](media/v224/equation.png)](media/v224/equation.png) | [![Capture a custom region](media/v224/snapshot.png)](media/v224/snapshot.png) |

### Ask a question and check the paper

The example below uses **Qwen3.5 4B** on the computer. Ask how often the sensor took a reading, then open the citation to check “five-minute intervals” in the original paragraph.

| Follow the page reference | Summarize the paper |
| :--- | :--- |
| [![Follow the page reference](media/v224/evidence.png)](media/v224/evidence.png) | [![Summarize the paper](media/v224/summary.png)](media/v224/summary.png) |

| Ask to see Figure 1 | Choose a local or cloud model |
| :--- | :--- |
| [![Ask to see Figure 1](media/v224/visual.png)](media/v224/visual.png) | [![Choose a local or cloud model](media/v224/models.png)](media/v224/models.png) |

### Read, edit and translate

| Highlight text and add notes | Paste an image onto a page |
| :--- | :--- |
| [![Highlight text and add notes](media/v224/annotate.png)](media/v224/annotate.png) | [![Paste an image onto a page](media/v224/paste.png)](media/v224/paste.png) |

| Translate a selection offline | Check the text before summarizing |
| :--- | :--- |
| [![Translate a selection offline](media/v224/translate.png)](media/v224/translate.png) | [![Check the text before summarizing](media/v224/preview.png)](media/v224/preview.png) |

On Windows, use **Ctrl + right-click** to work with text from another app. The [full gallery](GALLERY.md) also covers OCR, Word export, two-page view, night mode, the technical glossary, favorites, Qwen settings and the guided tour.

## Benchmark

**Windows 11** · Paper Reader 3.0.0, SumatraPDF 3.6.1 and a paid PDF editor opened the same documents. The ten-PDF test stops at the first page of the last tab. Each chart row has its own scale.

We retested Paper Reader 3.0.0 on the same PC. The figures for the other two applications come from the earlier session with the same files. The paid editor opened in a smaller window. No AI inference ran.

![Time to visible page](media/reader-300/time.svg)

![Private working set](media/reader-300/memory.svg)

[Method and results](benchmarks/windows-300.md) · [Medians](benchmarks/windows-300.csv) · [Runs](benchmarks/windows-300-runs.csv) · [Samples](benchmarks/windows-300-samples.csv)

## Try it with a paper

1. Open **Help → Guided tour** to try a sample paper.
2. Drop a PDF into the reader. Select a paragraph to ask about it, or choose **Summarize** in the chat panel. Summaries require a model.
3. Select a passage in your browser and press the shortcut. Choose **Summarize page** to review the text the browser made available. Add any missing sections before you confirm.

**Privacy.** With Google first enabled, translating a selection sends that text directly to Google. Cloud models may receive your question and relevant excerpts. For confidential material, choose offline translation and a local model. Verify important claims against the linked source pages.

[Installation, updates and removal](GUIDE.md) · [Report an issue](https://github.com/OrkunElcin/Paper-Reader/issues)
