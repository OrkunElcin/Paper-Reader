**English** · [Türkçe](README.tr.md) 　/　 [Download](#download) · [Features](#features) · [Benchmark](#benchmark) · [Setup guide](GUIDE.md)

![Paper Reader — A PDF reader for Windows and Linux](media/cover.svg)

**Paper Reader** is a desktop **PDF reader** for Windows and Linux. Annotate a paper, translate a passage into Turkish and follow an answer back to the page it came from. Reading, searching and taking notes work without an account.

## Download

<p align="center">
<a href="https://github.com/OrkunElcin/Paper-Reader/releases/download/v2.1.4/PaperReader-2.1.4-Windows-Setup.exe"><img src="media/windows.svg" width="32%" alt="Download Windows setup"></a>
<a href="https://github.com/OrkunElcin/Paper-Reader/releases/download/v2.1.4/PaperReader-2.1.4-Linux.deb"><img src="media/debian.svg" width="32%" alt="Download Linux DEB"></a>
<a href="https://github.com/OrkunElcin/Paper-Reader/releases/download/v2.1.4/PaperReader-2.1.4-Linux.tar.gz"><img src="media/archive.svg" width="32%" alt="Download Linux archive"></a>
</p>

**2.1.4** · Windows 10 (1809+) and 11 x64 · Linux x86-64 · [Requirements and SHA-256](GUIDE.md#paper-reader-214) · [Release notes](https://github.com/OrkunElcin/Paper-Reader/releases/tag/v2.1.4)

These packages have no verified publisher signature. If you installed from the previous GitHub account, install this build once to switch update checks to this repository. A macOS package for this release is pending.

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
| Use optical character recognition (OCR) to make scanned pages searchable. Choose the whole file or a page range. | Use Qwen through Ollama or connect a supported cloud account. Model downloads and account limits depend on your choice. |

Click any screenshot to enlarge it. The examples use fictional practice documents. On Wayland, use the shortcut approved by your desktop.

## Benchmark

We compared **Paper Reader 2.1.4 and Foxit PDF Reader 2026.2.2** on the same Windows 11 PC. Paper Reader showed the first page sooner in both tests. Foxit opened its window sooner and used less RAM.

[![First page, RAM, first window and CPU time for four-page and 80-page PDFs](media/comparison.svg)](benchmarks/README.md)

Each value is the median of eight launches. The two apps used different window sizes. No AI model was loaded for the benchmark. [See every run and how we measured it](benchmarks/README.md) · [Raw CSV](benchmarks/windows-2.1.4.csv)

## Try it with a paper

1. Select **Start the guided tour** at the end of setup, or open **Help → Guided tour** later.
2. Drop a PDF into the reader. Select a paragraph to ask about it, or choose **Summarize** in the chat panel. Summaries require a model.
3. Select a passage in your browser and press the shortcut. Choose **Summarize page** to review the text the browser made available. Add any missing sections before you confirm.

**Privacy.** Online translation can send text to Google. Cloud models may receive your question and relevant excerpts. For confidential material, choose offline translation and a local model. Verify important claims against the linked source pages.

[Installation, updates and removal](GUIDE.md) · [Report an issue](https://github.com/OrkunElcin/Paper-Reader/issues)
