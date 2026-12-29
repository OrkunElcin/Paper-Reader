**English** · [Türkçe](README.tr.md) 　/　 [Download](#download) · [Features](#features) · [Screenshots](GALLERY.md) · [Benchmark](#benchmark) · [Setup guide](GUIDE.md)

![Paper Reader — A PDF reader for Windows and Linux](media/cover.svg)

**Paper Reader** is a desktop **PDF reader** for Windows and Linux. Annotate a paper, translate a passage into Turkish and follow an answer back to the page it came from. Reading, searching and taking notes work without an account.

## Download

<p align="center">
<a href="https://github.com/OrkunElcin/Paper-Reader/releases/download/v2.2.6/PaperReader-2.2.6-Windows-Setup.exe"><img src="media/windows.svg" width="32%" alt="Download Windows setup"></a>
<a href="https://github.com/OrkunElcin/Paper-Reader/releases/download/v2.2.1/PaperReader-2.2.1-Linux.deb"><img src="media/debian.svg" width="32%" alt="Download Linux DEB"></a>
<a href="https://github.com/OrkunElcin/Paper-Reader/releases/download/v2.2.1/PaperReader-2.2.1-Linux.tar.gz"><img src="media/archive.svg" width="32%" alt="Download Linux archive"></a>
</p>

**Windows 2.2.6** · Windows 10 (1809+) and 11 x64 · **Linux 2.2.1** · x86-64 · [Requirements and SHA-256](GUIDE.md#downloads) · [Release notes](https://github.com/OrkunElcin/Paper-Reader/releases/tag/v2.2.6)

**New in Windows 2.2.6** · Open DjVu and DJV files offline with the built-in Rust reader. It loads when you open a DjVu book. Text search now skips the compressed images. [Book formats and limitations](GUIDE.md#epub-and-djvu-on-windows)

**Figures, tables and equations** · Jump straight to a chart, table or numbered equation. Right-click to copy it at high resolution or save a PNG. [Explore the screenshots](GALLERY.md)

The packages have no verified publisher signature. If you installed from the previous GitHub account, install this build once to switch update checks to this repository. No macOS package is available for this release. The planned Mac build requires macOS 15 or later with Apple Silicon (M1 or newer). Intel Macs are unsupported.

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

After three seconds minimized, the edited page returned in **53.04 ms** in Rust 0.6.6 and **92.25 ms** in 0.6.5. That is **42.5% less waiting** across the two medians. The five individual times ranged from 45.95 to 59.49 ms and from 83.35 to 107.73 ms respectively.

Both Rust versions ran on the same Windows PC. The older 2.2.4 preview figures are historical. The main change targets window restore. Small launch or tab differences may vary from run to run.

![Time to page display](media/rust-066/time.svg)

![Private working set](media/rust-066/memory.svg)

[Full report](benchmarks/windows-rust-066.md) · [Measurements](benchmarks/windows-rust-066.csv) · [Five runs](benchmarks/windows-rust-066-runs.csv) · [Tab switches](benchmarks/windows-rust-066-switches.csv) · [Raw samples](benchmarks/windows-rust-066-samples.csv) · [Paid editor comparison](benchmarks/windows-rust-066.md#historical-paid-editor-comparison)

## Try it with a paper

1. Select **Start the guided tour** at the end of setup, or open **Help → Guided tour** later.
2. Drop a PDF into the reader. Select a paragraph to ask about it, or choose **Summarize** in the chat panel. Summaries require a model.
3. Select a passage in your browser and press the shortcut. Choose **Summarize page** to review the text the browser made available. Add any missing sections before you confirm.

**Privacy.** Online translation can send text to Google. Cloud models may receive your question and relevant excerpts. For confidential material, choose offline translation and a local model. Verify important claims against the linked source pages.

[Installation, updates and removal](GUIDE.md) · [Report an issue](https://github.com/OrkunElcin/Paper-Reader/issues)
