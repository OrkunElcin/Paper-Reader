[Paper Reader](../README.md) · [Türkçe](windows-rust-067.tr.md)

# Windows PDF benchmark

**Windows 11** · Paper Reader Rust 0.6.7, SumatraPDF 3.6.1 and a paid PDF editor opened the same documents. The ten-PDF test stops at the first page of the last tab. Each chart row has its own scale.

Rust used the least private memory in these four tests. The gap on one PDF was just 0.38 MiB. SumatraPDF restored the minimized window 4.36 ms sooner. The paid editor opened in a smaller window. These measurements cover page display and exclude AI inference. Small timing differences can fall within measurement noise.

## Time to page display in ms

| Task | Paid PDF editor | SumatraPDF 3.6.1 | Paper Reader Rust 0.6.7 |
|:--|--:|--:|--:|
| Open one PDF | 5311.97 | 367.08 | 142.61 |
| Open ten PDFs | 6956.97 | 2415.94 | 137.32 |
| Switch tabs | 210.70 | 55.69 | 34.42 |
| Restore window | 210.97 | 49.67 | 54.03 |

![Time to visible page](../media/rust-067/time.svg)

## Private working set in MiB

| Task | Paid PDF editor | SumatraPDF 3.6.1 | Paper Reader Rust 0.6.7 |
|:--|--:|--:|--:|
| Open one PDF | 64.34 | 11.39 | 11.01 |
| Open ten PDFs | 82.48 | 95.52 | 13.91 |
| Switch tabs | 502.89 | 96.99 | 20.22 |
| Restore window | 448.96 | 96.43 | 16.53 |

![Private working set](../media/rust-067/memory.svg)

[Medians](windows-rust-067.csv) · [Runs](windows-rust-067-runs.csv) · [Samples](windows-rust-067-samples.csv) · [Edits](windows-rust-067-edited.csv)

## How we tested

- We tested on one Intel Core Ultra 7 155H PC with 16 GB RAM, Intel Arc graphics and Windows 11 Pro at 2880 × 1800 and 200% scaling. Rust and SumatraPDF used 2640 × 1624 client areas. The paid editor (build 2025.3.0.35737) opened at 1438 × 1006. For navigation we maximized it to 2880 × 1704 and fit each document to the page during warm-up so all markers could be detected. Application settings and page sizes on screen differed.

- We used the same marked copies in the same order, with file hashes checked. One PDF had 11 pages. The ten PDFs totalled 501 pages and 48,479,866 bytes. We timed process launch to detection of the expected color strip in the application window. The recorder also sampled a detected background window. One invalid paid-editor batch attempt with no page or memory samples was repeated. Background loading of other tabs may continue. No PDFs, screenshots or file paths are in the sample data.

- Each launch number is the median of five fresh processes. Rust and SumatraPDF alternated, with isolated profiles. The paid editor ran separately. We left the OS file cache intact. The first single-PDF launch took 378.55 ms for Rust. Ten-PDF and one-PDF trials ran separately. A shorter median for ten files does not imply that loading more files speeds up the reader.

- After a warm-up pass we measured ten consecutive switches, including keyboard delivery and page detection. The paid editor has an extra Start tab. We excluded the step into Start and timed the first switch from Start to document one. Rust and SumatraPDF switched from document ten to one. Preliminary passes without detectable markers are excluded. The harness targeted each test window with Ctrl+Tab or [Ctrl+PageDown in SumatraPDF](https://www.sumatrapdfreader.org/docs/Keyboard-shortcuts). We restored the unedited window five times, about three seconds after each minimize. We report medians. Polling and display refresh limit timing precision.

- Private working set covers physical memory private to the main process and children. We sampled about every 250 ms, taking the median from two to four seconds after the page appeared for launches and restores, and across the full switch pass. This excludes shared pages, GPU allocations and an independent updater. We ran no AI inference. These trials measure short interactions, not peak memory or prolonged editing.

## Separate Rust editing test

With one unsaved 480 × 264 bitmap in each tab, switching took 38.76 ms and restoring took 47.82 ms. Private memory reached 28.77 and 29.44 MiB respectively. The previous 0.6.6 test measured 37.86 and 53.04 ms, with 20.44 and 22.12 MiB. The newer session retained more memory after editing. With one editing pass per build we cannot attribute the difference to a particular change. Window restore used to take 92.25 ms on 0.6.5. A completed page can now stay cached for up to 15 seconds after minimize when page images total at most 16 MiB and more than 768 MiB of RAM is available.

[Previous Windows results and test details](windows-rust-066.md)

## Rechecking single-file launch

In the earlier test, 0.6.6 took 95.28 ms. In the three-way test, 0.6.7 took 142.61 ms. To check session effects, we alternated 0.6.6 and 0.6.7 on the same file seven times each and measured **136.23 ms** and **127.76 ms**, respectively. The new measurements are separate from the comparison charts. [Seven paired trials](windows-rust-067-launch.csv)

## Linux x64 installation check

Separate Ubuntu 24.04 hosted machines ran installed builds under Xvfb at 1280 × 800 with software rendering. Each sample PDF, DjVu and EPUB opened in its own process. We checked window visibility and image contrast and took eight readings at 250 ms intervals starting four seconds after launch. The table reports median private clean and dirty pages combined from `/proc/PID/smaps_rollup`. The software graphics stack is included. For all three documents, the complete 1280 × 800 RGB screenshots matched pixel for pixel across 0.6.6 and 0.6.7. These short single-page tests showed no reduction in idle memory. These samples cannot predict native GPU performance or establish a Windows or macOS comparison. [Samples and RSS](windows-rust-067-linux.csv)

| Document | 0.6.6 MiB | 0.6.7 MiB |
|:--|--:|--:|
| Creep-study.pdf | 125.08 | 125.52 |
| mini.djvu | 117.66 | 117.99 |
| mini.epub | 138.99 | 139.25 |

### First page on Linux

After checking all three documents on Ubuntu, we launched the installed 0.6.7 reader five times with Creep-study.pdf. The table appeared in **98.16 ms** at the median. We sampled three colors at nine positions on the virtual screen every 5 ms. Median private memory was **120.82 MiB** from two to four seconds after display. The file had already been opened for the installation check. This small synthetic page differs from the Windows workload. [Five launches](windows-rust-067-linux-launch.csv)
