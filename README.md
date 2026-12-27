**English** · [Türkçe](README.tr.md) 　/　 [Download](#download) · [Features](#features) · [Benchmark](#benchmark) · [Setup guide](GUIDE.md)

![Paper Reader — A PDF reader for Windows and Linux](media/cover.svg)

**Paper Reader** is a desktop **PDF reader** for Windows and Linux. Annotate a paper, translate a passage into Turkish and follow an answer back to the page it came from. Reading, searching and taking notes work without an account.

## Download

<p align="center">
<a href="https://github.com/OrkunElcin/Paper-Reader/releases/download/v2.2.0/PaperReader-2.2.0-Windows-Setup.exe"><img src="media/windows.svg" width="32%" alt="Download Windows setup"></a>
<a href="https://github.com/OrkunElcin/Paper-Reader/releases/download/v2.1.4/PaperReader-2.1.4-Linux.deb"><img src="media/debian.svg" width="32%" alt="Download Linux DEB"></a>
<a href="https://github.com/OrkunElcin/Paper-Reader/releases/download/v2.1.4/PaperReader-2.1.4-Linux.tar.gz"><img src="media/archive.svg" width="32%" alt="Download Linux archive"></a>
</p>

**Windows 2.2.0** · Windows 10 (1809+) and 11 x64 · **Linux 2.1.4** · x86-64 · [Requirements and SHA-256](GUIDE.md#downloads) · [Release notes](https://github.com/OrkunElcin/Paper-Reader/releases/tag/v2.2.0)

**New in Windows 2.2.0** · Find text faster and use less memory while scrolling through large PDFs. Chat, translation, OCR and Word export now run without a bundled Python runtime.

The packages have no verified publisher signature. If you installed from the previous GitHub account, install this build once to switch update checks to this repository. No macOS package is available for this release.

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

We opened the same 11-page article three times each in **Paper Reader 2.1.4** and **one paid PDF editor** on a Windows 11 PC. Paper Reader was already running in the system tray. The editor started a new process each time.

[![RAM over the first 25 seconds. The editor’s updater briefly used about 2 GiB. Both apps used about 92 MiB at 25 seconds.](media/installed.svg)](benchmarks/README.md)

Median time to the first window was **0.77 seconds** for Paper Reader and **6.36 seconds** for the editor. The editor’s updater briefly used about 2 GiB. **At 25 seconds both apps used about 92 MiB** including their helpers.

[Method and results](benchmarks/README.md) · [All six launches](benchmarks/installed-trials.csv) · [Separate test with 4- and 80-page samples](benchmarks/synthetic.md)

## Try it with a paper

1. Select **Start the guided tour** at the end of setup, or open **Help → Guided tour** later.
2. Drop a PDF into the reader. Select a paragraph to ask about it, or choose **Summarize** in the chat panel. Summaries require a model.
3. Select a passage in your browser and press the shortcut. Choose **Summarize page** to review the text the browser made available. Add any missing sections before you confirm.

**Privacy.** Online translation can send text to Google. Cloud models may receive your question and relevant excerpts. For confidential material, choose offline translation and a local model. Verify important claims against the linked source pages.

[Installation, updates and removal](GUIDE.md) · [Report an issue](https://github.com/OrkunElcin/Paper-Reader/issues)
