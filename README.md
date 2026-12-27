**English** · [Türkçe](README.tr.md) 　/　 [Download](#download) · [Features](#features) · [Benchmark](#benchmark) · [Setup guide](GUIDE.md)

![Paper Reader — A PDF reader for Windows and Linux](media/cover.svg)

**Paper Reader** is a desktop **PDF reader** for Windows and Linux. Annotate a paper, translate a passage into Turkish and follow an answer back to the page it came from. Reading, searching and taking notes work without an account.

## Download

<p align="center">
<a href="https://github.com/OrkunElcin/Paper-Reader/releases/download/v2.2.3/PaperReader-2.2.3-Windows-Setup.exe"><img src="media/windows.svg" width="32%" alt="Download Windows setup"></a>
<a href="https://github.com/OrkunElcin/Paper-Reader/releases/download/v2.2.1/PaperReader-2.2.1-Linux.deb"><img src="media/debian.svg" width="32%" alt="Download Linux DEB"></a>
<a href="https://github.com/OrkunElcin/Paper-Reader/releases/download/v2.2.1/PaperReader-2.2.1-Linux.tar.gz"><img src="media/archive.svg" width="32%" alt="Download Linux archive"></a>
</p>

**Windows 2.2.3** · Windows 10 (1809+) and 11 x64 · **Linux 2.2.1** · x86-64 · [Requirements and SHA-256](GUIDE.md#downloads) · [Release notes](https://github.com/OrkunElcin/Paper-Reader/releases/tag/v2.2.3)

**Windows update** · Windows 2.2.3 shares both Qwen timers with Review Research Studio 3.0.4. Open **Settings** to change them. By default, Qwen sleeps after 45 seconds of inactivity if memory is low and closes after 300 seconds of inactivity.

The packages have no verified publisher signature. If you installed from the previous GitHub account, install this build once to switch update checks to this repository. No macOS package is available for this release. The planned Mac build requires macOS 15 or later with Apple Silicon (M1 or newer). Intel Macs are unsupported.

[![Paper Reader PDF viewer showing the outline, document and chat side by side](media/reader.png)](media/reader.png)

## Features

| Annotate a PDF | Check the source |
| :--- | :--- |
| [![A table outlined in blue with a note beside it](media/annotation.png)](media/annotation.png) | [![The guided tour returns a passage from page one](media/source.png)](media/source.png) |
| Highlight a sentence, mark a table or write a note directly on the page. | Ask a question, then follow the page link. This example uses **Source excerpts only**, without an AI model. |

| Translate a selection | Look up technical terms |
| :--- | :--- |
| [![The offline translator preserves 80 °C and 65 °C](media/translate.png)](media/translate.png) | [![English and Turkish entries for creep and creep resistance](media/glossary.png)](media/glossary.png) |
| Select text in another app and use **Ctrl + right-click** on Windows or Linux X11. The offline translator is included. | Compare technical meanings in English and Turkish. Search 5,033 built-in terms offline. [Dictionary sources](GUIDE.md#technical-glossary) |

| Read a scan in night mode | Choose how to ask |
| :--- | :--- |
| [![OCR settings for Turkish and English in dark mode](media/night.png)](media/night.png) | [![Model picker with local and optional cloud providers](media/models.png)](media/models.png) |
| Use optical character recognition (OCR) to make scanned pages searchable. Choose the whole file or a page range. | Use Qwen with llama.cpp, or connect a supported cloud account. Model downloads and account limits depend on your choice. |

Click any screenshot to enlarge it. The examples use fictional practice documents. On Wayland, use the shortcut approved by your desktop.

## Benchmark

We tested a **local Paper Reader preview** and one paid PDF editor on the same Windows PC with ten PDFs totaling 501 pages. These measurements are from the earlier preview build.

[![Time to show the page in seconds for launch and milliseconds for tab switching and window restore](media/time-10-tabs.svg)](benchmarks/preview-windows.md)

With all ten PDFs edited, the median tab switch took **100 ms** in Paper Reader and **333 ms** in the editor. We timed ten switches per reader. Opening the files and restoring the window were each measured once per workload.

[![Private RAM including child processes in MiB for five reading tasks](media/memory-10-tabs.svg)](benchmarks/preview-windows.md)

Paper Reader and its helpers used **72 MiB** of private RAM with one PDF and **112 MiB** at the ten-file launch. The editor used **92 MiB** and **106 MiB**, respectively. While switching between edited tabs the readings were **75 MiB** and **357 MiB**. The charts exclude a separate updater. Window sizes and zoom levels differed.

[Method and results](benchmarks/preview-windows.md) · [Measurements (CSV)](benchmarks/windows-10-tabs.csv) · [Earlier 2.1.4 test](benchmarks/README.md)

## Try it with a paper

1. Select **Start the guided tour** at the end of setup, or open **Help → Guided tour** later.
2. Drop a PDF into the reader. Select a paragraph to ask about it, or choose **Summarize** in the chat panel. Summaries require a model.
3. Select a passage in your browser and press the shortcut. Choose **Summarize page** to review the text the browser made available. Add any missing sections before you confirm.

**Privacy.** Online translation can send text to Google. Cloud models may receive your question and relevant excerpts. For confidential material, choose offline translation and a local model. Verify important claims against the linked source pages.

[Installation, updates and removal](GUIDE.md) · [Report an issue](https://github.com/OrkunElcin/Paper-Reader/issues)
