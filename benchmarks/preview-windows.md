# Ten PDF tabs on Windows

This is a single-PC comparison of a local Paper Reader preview and one installed paid PDF editor (2025.3). The public Windows 2.2.0 installer predates these changes. The comparison illustrates one workload. It cannot predict performance on other PCs or rank paid readers as a group.

![Timing by task](../media/time-10-tabs.svg)

![Private working set by task](../media/memory-10-tabs.svg)

## Recorded results

| Task | Reader | Time | Main process | With helpers |
|---|---|---:|---:|---:|
| Open one PDF | Paper Reader | 0.70 s | 62.8 MiB | 71.9 MiB |
|  | Paid PDF editor | 7.36 s | 91.8 MiB | 91.8 MiB |
| Open ten PDFs | Paper Reader | 0.91 s | 102.7 MiB | 111.8 MiB |
|  | Paid PDF editor | 8.65 s | 106.1 MiB | 106.1 MiB |
| Switch tabs | Paper Reader | 100 ms | 72.5 MiB | 81.6 MiB |
|  | Paid PDF editor | 316 ms | 351.7 MiB | 351.7 MiB |
| Switch after edits | Paper Reader | 100 ms | 65.7 MiB | 74.7 MiB |
|  | Paid PDF editor | 333 ms | 356.5 MiB | 356.5 MiB |
| Restore window | Paper Reader | 167 ms | 57.0 MiB | 63.9 MiB |
|  | Paid PDF editor | 534 ms | 348.1 MiB | 348.1 MiB |

[CSV with all timed tab switches](windows-10-tabs.csv)

## How the test worked

- **Computer** — Windows 11 Pro, Intel Core Ultra 7 155H, 16 GB RAM, Intel Arc Graphics, 2880 × 1800 display at 200% scaling. The readers used their respective layouts. Client areas were 2640 × 1624 and 2880 × 1704 pixels.
- **Documents** — The same 10 PDF copies in the same order, 501 pages and 48,479,866 bytes altogether. The single-document test used the first 11-page article. Each copy had a unique color marker on its first page. We checked file hashes again after the run.
- **Launch** — We started a fresh process for each workload and timed it until the marker on the requested page appeared in the foreground. For ten files this was the last tab. We visited the other nine tabs to verify that all ten were available. Background tasks can continue after the page appears. Paper Reader ran first. An existing background instance used a separate profile and did not open the timed files.
- **Switching** — After one warm-up pass, we timed ten Ctrl+Tab switches in each state, starting immediately before sending the key and ending at the target marker. We inserted the same 480 × 264 image on the first page of each file, using each viewer’s native paste behavior. We verified that all ten edits were pending before the edited pass. The time spent placing the images is excluded. The editor took longer to prepare for this pass and used its own stamp format.
- **Restore** — We minimized each application for about three seconds with the tenth edited file selected. We measured from window activation to the return of the same marker.
- **Memory** — The bars show the median Windows private working set in MiB. This counts RAM private to the main process and its child processes, including Paper Reader’s tray helper. Shared libraries and mapped file pages can consume additional physical memory. We sampled about four times a second, using the interval from two to four seconds after the page appeared for launch and restore, and the full timed pass for switching. The main process is also listed separately in the table. The editor’s independent updater briefly reached 2,072 MiB of total working set. That separate measurement is excluded from the bars.

## Page size and memory

In a separate check we opened the same 11-page paper three times in each view with a 1320 × 812 window at 200% display scaling. These are medians from an instrumented Paper Reader build. The timer starts inside the application and covers the first page render. It excludes process startup.

| View | First page | Main private working set | Rendered page buffer |
|---|---:|---:|---:|
| Fit width | 299 ms | 79.3 MiB | 19.90 MiB |
| Fit page | 248 ms | 63.8 MiB | 5.48 MiB |

The new default fits the entire page. Ctrl+1 switches to page width and Ctrl+0 returns to the whole page. One of the three whole-page renders took 373 ms, so fitting the page was not faster in every trial.

## Limits

Opening and restoring each have a single observation per application and workload. Both readers could benefit from cached files. We did not reboot or clear the filesystem cache. Each reader used its own window layout and zoom, which affects rendering and memory. Both input dispatch and screen sampling add latency. The paid editor lost focus for about 0.9 seconds during the single-file launch and 2.3 seconds during the ten-file launch. Both intervals count toward elapsed time. We measured Paper Reader with automatic OCR off. No AI or translation request was running in either viewer. Memory can change as the system reclaims pages, so a lower value later in the session does not show that editing saves RAM.

Earlier results using a different workload are in the [2.1.4 benchmark](README.md).
