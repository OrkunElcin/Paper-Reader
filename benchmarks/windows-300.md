[Paper Reader](../README.md) · [Türkçe](windows-300.tr.md)

# Windows PDF benchmark

**Windows 11** · Paper Reader 3.0.0, SumatraPDF 3.6.1 and a paid PDF editor opened the same documents. The ten-PDF test stops at the first page of the last tab. Each chart row has its own scale.

We retested Paper Reader 3.0.0 on the same PC. The figures for the other two applications come from the earlier session with the same files. The paid editor opened in a smaller window. No AI inference ran.

## Time to page display in ms

| Task | Paid PDF editor | SumatraPDF 3.6.1 | Paper Reader 3.0.0 |
|:--|--:|--:|--:|
| Open one PDF | 5311.97 | 367.08 | 102.41 |
| Open ten PDFs | 6956.97 | 2415.94 | 100.26 |
| Switch tabs | 210.70 | 55.69 | 42.59 |
| Restore window | 210.97 | 49.67 | 50.91 |

![Time to visible page](../media/reader-300/time.svg)

## Private working set in MiB

| Task | Paid PDF editor | SumatraPDF 3.6.1 | Paper Reader 3.0.0 |
|:--|--:|--:|--:|
| Open one PDF | 64.34 | 11.39 | 10.66 |
| Open ten PDFs | 82.48 | 95.52 | 13.77 |
| Switch tabs | 502.89 | 96.99 | 16.39 |
| Restore window | 448.96 | 96.43 | 19.69 |

![Private working set](../media/reader-300/memory.svg)

[Medians](windows-300.csv) · [Runs](windows-300-runs.csv) · [Samples](windows-300-samples.csv)

## How we tested

- We tested on one Intel Core Ultra 7 155H PC with 16 GB RAM, Intel Arc graphics and Windows 11 Pro at 2880 × 1800 and 200% scaling. Paper Reader and SumatraPDF used 2640 × 1624 client areas. The paid editor (build 2025.3.0.35737) opened at 1438 × 1006. For navigation we maximized it to 2880 × 1704 and fit each document to the page during warm-up so all markers could be detected. Application settings and page sizes on screen differed.

- We used the same marked copies in the same order, with file hashes checked. One PDF had 11 pages. The ten PDFs totalled 501 pages and 48,479,866 bytes. We timed process launch to detection of the expected color strip in the application window. The recorder also sampled a detected background window. One invalid paid-editor batch attempt with no page or memory samples was repeated. Background loading of other tabs may continue. No PDFs, screenshots or file paths are in the sample data.

- Each launch number is the median of five fresh processes. Each trial used an isolated Paper Reader or SumatraPDF profile. We used the installed paid editor with its existing settings. We left the OS file cache intact. The programs ran in separate sessions. Each scenario has its own startup variability.

- After a warm-up pass we measured ten consecutive switches, including keyboard delivery and page detection. The paid editor has an extra Start tab. We excluded the step into Start and timed the first switch from Start to document one. Paper Reader and SumatraPDF switched from document ten to one. Preliminary passes without detectable markers are excluded. The harness targeted each test window with Ctrl+Tab or [Ctrl+PageDown in SumatraPDF](https://www.sumatrapdfreader.org/docs/Keyboard-shortcuts). We restored the unedited window five times, about three seconds after each minimize. We report medians. Polling and display refresh limit timing precision.

- Private working set covers physical memory private to the main process and children. We sampled about every 250 ms, taking the median from two to four seconds after the page appeared for launches and restores, and across the full switch pass. This excludes shared pages, GPU allocations and an independent updater. We ran no AI inference. These trials measure short interactions, not peak memory or prolonged editing.

[Earlier measurements and editing trials](windows-067.md)
