[← Installed apps](README.md) · [Türkçe](synthetic.tr.md) · [Raw measurements](windows-2.1.4.csv)

# Launching two sample PDFs

**Windows 11 · 26 December 2026**

This separate test compared Paper Reader 2.1.4 with another PDF reader. Both started as new processes. The other reader and the paid editor in the [installed apps test](README.md) are different products. The four-page report contains vector plots. The 80-page atlas embeds a different JPEG on every page.

Paper Reader displayed the first page sooner for both files. The other reader opened its window sooner and used less RAM at 10 seconds. This test excluded update services and did not measure peak memory.

![Median launch time, memory and CPU](../media/comparison.svg)

## Results

Each cell is the median of eight launches. The first window can appear before any part of the PDF is visible.

| PDF | Reader | Window | Page one | RAM | CPU |
|---|---|---:|---:|---:|---:|
| 4 pages | Paper Reader | 0.54 s | 1.29 s | 86.7 MiB | 1.30 s |
| 4 pages | Other reader | 0.44 s | 1.77 s | 67.9 MiB | 1.44 s |
| 80 pages | Paper Reader | 0.59 s | 1.60 s | 127.0 MiB | 1.56 s |
| 80 pages | Other reader | 0.42 s | 1.76 s | 73.6 MiB | 1.66 s |

![All first page measurements](../media/spread.svg)

The dots show individual launches. Only horizontal position encodes time. We sampled at roughly 50 ms intervals, so small differences may be measurement noise. The results are specific to this PC.

## How we tested

- **System.** Windows 11 Pro 10.0.26300, Intel Core Ultra 7 155H, 16 GB RAM. Paper Reader 2.1.4 x64 and the other PDF reader x64 ran from separate folders extracted from their respective release packages. This excludes installers, file association handling and update services.
- **Sequence.** We warmed up each reader and file pair once, then measured eight launches per pair, alternating reader order. Each launch started a new process with the PDF path as an argument. Windows file caches stayed warm. Round 0 in the CSV is the excluded warm-up.
- **Window.** Timing began just before process creation. We recorded the first visible, titled window at least 600 × 400 pixels in size.
- **Page one.** We sampled each window on a separate Windows desktop until all three colored bars near the top of page one appeared in order. This measures the first visible page content. It does not measure full document indexing or time to interaction.
- **RAM.** At 10 seconds we summed unique resident memory (USS in MiB) for the app and its live child processes, including the Paper Reader shortcut helper. The CSV also reports working set, which can double-count shared pages, and private committed memory.
- **CPU.** Cumulative user and kernel CPU seconds for the process tree over the first 10 seconds. This is time spent on the processor, distinct from elapsed time.
- **Scope.** Each reader used its own opening layout and zoom. Window sizes were 2640 × 1624 for Paper Reader and 2160 × 1241 for the other reader. Different drawing areas and background helpers can affect the numbers. Model preloading and the initial glossary download were off in Paper Reader. We did not run AI tasks, OCR, translation, scrolling or battery tests. These results should not be generalized to other hardware or operating systems.

## Try the same files

[Open the CSV](windows-2.1.4.csv). Window and page times are in milliseconds, CPU time in seconds and memory in MiB. The column `sample_s` records the elapsed time of the resource sample.

- [brief.pdf](https://raw.githubusercontent.com/OrkunElcin/Paper-Reader/main/benchmarks/brief.pdf) · 39 KB<br>
  SHA-256 `1bd27d9a1b76421f5d73581939fc524bb400876bd8af2126558231cb1db64822`
- [atlas.pdf](https://raw.githubusercontent.com/OrkunElcin/Paper-Reader/main/benchmarks/atlas.pdf) · 20.16 MB<br>
  SHA-256 `fcca4d86ce8d66111e2206ff8acd1445df9ee2b01567fd1c23e15a19caffb6ae`

[Paper Reader 2.1.4](https://github.com/OrkunElcin/Paper-Reader/releases/tag/v2.1.4)
